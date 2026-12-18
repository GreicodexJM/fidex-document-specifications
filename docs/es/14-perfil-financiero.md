# Perfil Financiero FideX 1.0

Estado: **Borrador, sin publicar**. Revisado el 2026-10-01. La versión publicada del
repositorio sigue siendo v1.8.0. [English](../14-finance-profile.md) ·
[Estándares, conectores y hoja de ruta](15-interoperabilidad-financiera.md) ·
[Alineación con ISO 20022](17-alineacion-iso20022.md).

## Propósito y Alcance

Un contrato JSON FideX conecta ERP, tesorería y adaptadores bancarios, desde una
empresa pequeña con una cuenta hasta grupos empresariales con varias entidades.
El primer perfil cubre visibilidad bancaria, pagos, solicitudes de cobro, avisos
de pago, conciliación y posición de caja. Reutiliza las facturas y retenciones
existentes mediante referencias, sin crear otro formato de factura.

Los esquemas son normativos para la **estructura**. DEBE y NO DEBE en este documento
definen requisitos adicionales para las implementaciones del perfil; no afirman
capacidades de un banco ni obligaciones legales. Aprobar JSON Schema no autoriza
ejecución ni certifica estándares. Este repositorio entrega contratos y ejemplos,
no conexiones bancarias, ejecución de pagos, motor de conciliación ni autorizaciones.

El diseño toma conceptos de ISO 20022, GS1 y UN/EDIFACT. JSON FideX es una
representación propia, no JSON oficial ISO 20022 ni una codificación sin pérdida de
todos los campos SWIFT/EDIFACT. El documento de interoperabilidad identifica las
fuentes y los límites antes de construir un adaptador.

## Catálogo Documental

Los esquemas financieros están en `schemas/{domain}/fidex-{domain}.schema.json`, con
`$id` `https://schemas.fidex.io/v1/{domain}/schema`. El prefijo `FIDEX_` evita
presentarlos como mensajes certificados por GS1.

| `document_type` de enrutamiento | Dominio | Emisor -> receptor | Significado |
|---|---|---|---|
| `FIDEX_BANK_ACCOUNT_JSON` | `bank-account` | Conector -> ERP/tesorería | Actualizaciones de cuentas, titulares y operaciones soportadas |
| `FIDEX_ACCOUNT_REPORT_JSON` | `account-report` | Conector -> ERP/tesorería | Estado de cuenta, reporte intradía o notificación de movimientos |
| `FIDEX_PAYMENT_INSTRUCTION_JSON` | `payment-instruction` | Empresa autorizada -> conector | Una o varias transferencias o pagos móviles soportados |
| `FIDEX_PAYMENT_STATUS_JSON` | `payment-status` | Conector -> originador | Observaciones por pago, rechazo, liquidación o devolución |
| `FIDEX_COLLECTION_REQUEST_JSON` | `collection-request` | Acreedor -> pagador/proveedor | Solicitud de pago de documentos identificados |
| `FIDEX_REMITTANCE_ADVICE_JSON` | `remittance-advice` | Pagador -> beneficiario | Aplicación de un pago a facturas, notas y retenciones |
| `FIDEX_RECONCILIATION_JSON` | `reconciliation` | Conciliador -> ERP/tesorería | Cruce de movimientos y resultado independiente del registro ERP |
| `FIDEX_CASH_POSITION_JSON` | `cash-position` | Tesorería -> consumidor autorizado | Posiciones en moneda nativa, con fechas de los saldos origen |

Cada familia tiene ejemplos válidos y de rechazo. Comenzar con
[`01-payment-instruction.json`](../../examples/payment-instruction/01-payment-instruction.json)
y seguir `PAYRUN-001`, `PAY-001`, `BANK-PAY-001` y `ENTRY-001` en los ejemplos de
estado, reporte, aviso y conciliación. Los escenarios alternativos son ilustrativos
e independientes: referencias como `REPORT-US-001` no prometen otro archivo en la
suite. Todos los datos bancarios son sintéticos.

## Sobre e Identidad

Se mantienen exactamente `kontext_routing` y `payload`. El sobre contiene solo
`tenant_id`, `receiver_id`, `document_type` y `correlation_id`. No contiene cuentas,
credenciales, montos, preferencias de idioma ni un segundo identificador de
transporte. Identificadores de transporte y protección JWS/JWE pertenecen a AS5.

Todo payload incluye `document_info.version = "1.0"`, `document_number` y
`created_at`. La versión del perfil financiero, la del mensaje bancario, la del
paquete del repositorio y la del transporte AS5 son independientes.

| Clave | Alcance y comportamiento obligatorio |
|---|---|
| `document_number` | Único e inmutable por emisor autenticado + tipo de documento |
| `correlation_id` | Agrupa el proceso; NO DEBE usarse para deduplicar pagos |
| `idempotency_key` | Única por tenant empresarial autenticado + conector receptor + familia de operación; estable entre reintentos AS5 |
| `account_id`, `party_id`, `beneficiary_id` | Identidades del registro del tenant; no otorgan autoridad global sobre cuentas |
| `payment_id` | Único dentro de la instrucción referenciada; una solicitud de cobro tiene un item |
| `end_to_end_id` | Referencia del originador; se conserva donde el canal lo permita y se verifica según el perfil bancario |
| `entry_id` | Estable por tenant + cuenta entre reportes y páginas; la referencia bancaria puede repetirse |
| `event_id` | Único por origen autenticado + emisor original + documento original + item de pago |
| Referencia documental | `issuer_id` + `doc_type` + `document_number`, evitando colisiones entre proveedores |

El receptor DEBE vincular `tenant_id` al emisor AS5 autenticado y verificar delegación
si un conector actúa por otra entidad. Identificadores y `authorization_reference`
son referencias a registros confiables, no pruebas de permiso.

## Tipos Comunes y Localización

[`finance.schema.json`](../../schemas/_common/finance.schema.json) define `$defs`
reutilizables. Se reutilizan `party` y RIF existentes mediante URI. La referencia
financiera se separa de `related-documents` fiscal porque no exige copiar totales
originales como números JSON.

| Concepto | Representación y regla |
|---|---|
| Dinero | `{ "value": "7087.50", "currency": "VES" }`; decimal exacto sin signo, hasta 18 dígitos enteros y 8 fraccionarios |
| Signo | `CREDIT`/`DEBIT` en movimientos y saldos; nunca montos negativos |
| Pago | Monto positivo; se rechazan cero, valor numérico JSON, separadores de miles, coma decimal y exponentes |
| Moneda | Código alfabético ISO 4217; vigencia y decimales permitidos se validan en negocio |
| Fechas | `YYYY-MM-DD` bancario; instantes RFC 3339 con zona horaria; formato visual fuera del contrato |
| Participante | `party_id` estable, `details` existentes opcionales (nombre/RIF/GLN), `tax_identifiers` internacionales opcionales |
| Cuenta | ID del tenant, titular, moneda, institución y esquema `IBAN`, `VE_ACCOUNT`, `LOCAL` o `TOKEN` |
| Institución | ID registrado y país; BIC y código bancario nacional cuando apliquen |
| Procedencia | `system_id`, `message_id` original, formato, recepción y `format_version` exacta para mensajes de estándares |

Los montos DEBEN conservar la moneda de cuenta o liquidación. La base USD comercial
no obliga a convertir saldos VES o EUR a USD. Los cálculos DEBEN usar aritmética
decimal, no coma flotante binaria. El perfil del adaptador DEBE fijar decimales de
moneda y redondeo. Para conversión FX declarada, este perfil usa por defecto
redondeo half-up a la unidad mínima de la moneda destino; otra regla bancaria exige
un perfil explícito y conciliación de diferencias. Los montos informados por el
banco NO DEBEN recalcularse ni redondearse al importarlos.

Ningún identificador farmacéutico es obligatorio. RIF, cuentas locales y datos de
pago móvil aplican solo cuando corresponden. `VE_ACCOUNT` verifica sintaxis de 20
dígitos; IBAN y BIC verifican sintaxis. El adaptador DEBE verificar dígitos de control,
directorios, titularidad y reglas nacionales. `MOBILE_PAYMENT` se limita a VES y un
destino venezolano explícito. Su identificación fiscal normalizada usa RIF; el
adaptador debe confirmar y convertir el esquema que acepta el banco. No se afirma
participación de ningún banco.

Etiquetas localizadas y presentación `es-VE` pertenecen a las aplicaciones. Nombres
y enums del contrato siguen en inglés. Teléfonos usan formato internacional e
identificadores conservan ceros iniciales como cadenas. Credenciales, OTP, tokens de
acceso, claves privadas y datos de seguridad de tarjetas NO DEBEN viajar en documentos.
`TOKEN` es una referencia de cuenta, no un token de autenticación.

## Visibilidad Bancaria y Posición de Caja

`bank-account` es un flujo de altas/actualizaciones. Omitir una cuenta no la elimina;
`CLOSED` o `BLOCKED` comunica disponibilidad. Las capacidades no son permisos del
usuario. Cada compartimento de moneda tiene su propia cuenta registrada. Una
reconexión conserva la identidad estable asignada por el tenant.

`account-report` representa una cuenta/moneda con `report_id`, intervalo, página y
bandera de última página. Cada página tiene su propio número documental. Las páginas
de un estado repiten sus saldos contables de apertura y cierre. El importador DEBE
reunir todas las páginas y deduplicar movimientos antes de declarar integridad. Nunca
se suman saldos repetidos. Un estado solo contiene movimientos `BOOKED`; un reporte
intradía puede incluir `PENDING`. Un estado sin movimientos es válido. Una notificación
requiere movimientos y no implica cobertura completa de un intervalo.

Desde la perspectiva del titular, un crédito aumenta el saldo y un débito lo reduce.
Un saldo deudor es sobregiro. La dirección de un reverso ya determina su signo;
`is_reversal` NO DEBE invertirlo nuevamente. Se conserva la referencia original cuando
esté disponible. Para un estado completo:

`cierre con signo = apertura con signo + créditos contabilizados - débitos contabilizados`.

La importación DEBE conservar evidencia original y procedencia en almacenamiento
autorizado. Si no hay clave de movimiento estable, el perfil del conector define
asignación persistente y tratamiento de duplicados ambiguos; monto/fecha/descripción
no bastan. El paso pendiente-a-contabilizado conserva o correlaciona identidad en
el adaptador. Un movimiento repetido entre reportes no se contabiliza otra vez.

`cash-position` referencia reportes y conserva el `as_of` de cada saldo. Es una
instantánea seleccionada, no una garantía de todas las cuentas ni de datos en vivo.
Solo se agregan saldos del mismo tipo y moneda. Disponible y contable son alternativas,
no sumandos. Totales consolidados con conversión FX y pronósticos quedan pendientes;
el consumidor puede calcularlos aparte con fuente y fecha explícitas de tasa.

## Ciclo de Pagos y Cobros

Una instrucción tiene una cuenta deudora, fecha de ejecución y uno o varios pagos.
Cada item identifica pago, referencia de extremo a extremo, acreedor, destino, método
y monto. Antes de ejecutar, el adaptador DEBE rechazar combinaciones no soportadas.
El borrador admite transferencias en la misma moneda; una tasa en el aviso de pago
no autoriza una operación de cambio del banco.

Antes de enviar, el endpoint DEBE verificar titularidad/delegación, beneficiario,
límites, disponibilidad y política de aprobación. Una pequeña empresa puede usar
un aprobador autorizado por el banco; una corporación puede necesitar varios
independientes. La autorización debe quedar vinculada al contenido exacto de la
instrucción. Cambiar monto, destino o items invalida la aprobación anterior.
Recomendaciones automáticas o generadas por IA no conceden autoridad.

1. Persistir y validar operación y clave de idempotencia antes de enviar al banco.
2. Una clave repetida con contenido idéntico devuelve la operación y estado conocidos.
3. La misma clave con contenido diferente DEBE fallar con `IDEMPOTENCY_CONFLICT`.
4. Un timeout tras posible envío produce `UNKNOWN`: consultar evidencia bancaria,
   sin generar otra clave ni reenviar a ciegas. Persistir la correlación tras reinicios.
5. Un lote puede tener éxito parcial. Reintentar solo items cuya no ejecución esté
   comprobada según el procedimiento del conector. La entrega no vuelve atómico el lote.

El contrato del adaptador DEBE publicar comparación de contenido canónico y plazo
de conservación de deduplicación. Una clave archivada NO DEBE ejecutarse de nuevo
silenciosamente: conservar una marca o rechazar ese alcance antiguo al expirar el detalle.

| Estado | Significado y evidencia |
|---|---|
| `RECEIVED` | El endpoint aceptó la solicitud en su proceso |
| `PENDING_APPROVAL` | Falta acreditar aprobación requerida |
| `SUBMITTED` | Enviado al banco; resultado aún desconocido |
| `ACCEPTED` | Banco aceptó procesamiento; no prueba liquidación |
| `PROCESSING` | Procesamiento bancario en curso |
| `SETTLED` | Evidencia según perfil bancario; requiere referencia y monto liquidado |
| `REJECTED` | Item rechazado, con motivo |
| `CANCELLED` | Cancelación confirmada por autoridad correspondiente; no inferida de una solicitud |
| `RETURNED` | Devolución total/parcial con referencia nueva, original, monto y motivo |
| `UNKNOWN` | Resultado incierto, con motivo y prohibición de duplicar ejecución |

Son observaciones, no una obligación de emitir todos los estados intermedios.
Puede pasarse de `SUBMITTED` a `SETTLED` con evidencia suficiente. Los eventos son
inmutables. Duplicados o eventos atrasados no deben retroceder una liquidación;
evidencia contradictoria exige investigación. Las devoluciones conservan la liquidación
original y su acumulado no puede superar el monto liquidado. Un item omitido de un
reporte parcial no adquiere un estado implícito.

El J-MDN técnico confirma entrega, no aceptación bancaria, aprobación, liquidación
ni registro ERP. El ciclo de recibo fiscal existente no crea un estado ni requisito
previo para pagos financieros. Un aviso de pago tampoco demuestra movimiento de fondos.
El conector bancario es la autoridad para los resultados bancarios normalizados.

`collection-request` solicita pagar y puede incluir una URL HTTPS del proveedor.
No autoriza debitar al pagador. El proveedor autoriza y correlaciona el pago de forma
independiente y puede responder con `payment-status`, documento original y `payment_id`.
Una cadena de correlación no demuestra cobro. Los ingresos confirmados tardíos siguen
siendo hechos financieros aunque venza la solicitud. Débito directo, mandatos,
ejecución recurrente y solicitudes de cancelación son alcance futuro.

## Aviso de Pago y Conciliación

Una aplicación identifica emisor, tipo y número de documento. En el pago ordinario,
facturas/notas de débito usan `ADD`; notas de crédito y comprobantes reales de
retención usan `SUBTRACT`. Los montos son magnitudes positivas. Un reembolso es otro
pago con participantes explícitos, no un pago negativo a proveedores.

Un aviso utiliza una moneda y fecha prevista. La suma decimal ADD menos SUBTRACT
DEBE igualar `settlement_amount`. Un pago parcial aplica solo la porción pagada,
no todo el total original. Las retenciones referencian `GS1_RETENTION_JSON`; deducir
un monto no emite un comprobante ni determina una tasa fiscal.

Para aplicar una factura de otra moneda se requieren `document_amount` y
`exchange_rate`: moneda origen igual a la documental, destino igual a liquidación,
y producto redondeado según el perfil igual al monto aplicado. El ejemplo conecta
la factura existente de USD 157.50 con VES 7087.50 a una **tasa contractual ilustrativa
de 45**; no es una cotización BCV actual ni recomendación fiscal. Los importes fiscales
permanecen en sus documentos originales y no se recalculan desde datos bancarios.

La conciliación admite varios documentos por movimiento y varios movimientos por
documento. Aplicaciones netas más `unallocated_amount` deben igualar la magnitud del
movimiento en la misma moneda. `MATCHED` exige aplicaciones y residual cero;
`PARTIAL`, aplicaciones y residual positivo; `UNMATCHED`, motivo y ninguna aplicación;
`DISPUTED`, motivo de la decisión pendiente. Registro ERP y conciliación son
independientes: `POSTED` necesita referencia ERP y `FAILED` motivo. Registrar un
movimiento no conciliado en cuenta transitoria, si el perfil ERP lo permite, no lo
vuelve conciliado ni liquida una factura.

El adaptador ERP DEBE impedir pagos/asientos duplicados y aplicación acumulada mayor
al saldo de factura. Verifica existencia, titularidad, dirección y saldo pendiente,
incluidas notas, devoluciones y retenciones. Una puntuación de confianza o semejanza
de texto/monto no basta para autorizar un asiento.

## Responsabilidades de Validación

`make validate-all` verifica sintaxis y ejemplos de esquemas: campos obligatorios,
objetos cerrados, sintaxis decimal, métodos y requisitos por estado. El resultado es
**conformidad estructural**. Antes del piloto, el implementador DEBE agregar y ejecutar
estos casos de aceptación de comportamiento en sus pruebas de adaptador/ERP:

| Regla | Caso y resultado esperado |
|---|---|
| F01 Autorización | Rechazar cuentas/beneficiarios de otro tenant; texto de aprobación no ejecuta |
| F02 Dinero | Rechazar monedas no soportadas, escala excesiva, mezcla de moneda de cuenta y FX implícito |
| F03 Idempotencia | Reintento idéntico genera un solo envío; cambios entran en conflicto; reinicio conserva resultado |
| F04 Incertidumbre | Timeout tras aceptación entra en investigación; no genera otra transferencia |
| F05 Lotes | Rechazar IDs duplicados según política; un rechazo parcial no altera items exitosos |
| F06 Reportes | Páginas faltantes/duplicadas o metadatos contradictorios bloquean integridad; estado vacío válido pasa |
| F07 Saldos | 20000.00 de apertura menos 7087.50 de débito iguala 12912.50; diferencia de un centavo se detecta |
| F08 FX | USD 157.50 x 45.00 ilustrativo = VES 7087.50; monedas invertidas, ausentes o inconsistentes fallan |
| F09 Aplicaciones | 116.00 factura - 6.00 crédito - 10.00 retención = 100.00; exceso o documento inexistente falla |
| F10 Evidencia | J-MDN/aceptación no fijan SETTLED; eventos tardíos no lo revierten; devoluciones conservan evidencia |
| F11 ERP | Repetir conciliación genera un solo asiento; fallo no puede presentarse como POSTED |
| F12 Tiempo | Rechazar intervalos invertidos, observaciones futuras y ejecución de solicitud vencida; registrar cobros tardíos |
| F13 Identidad | Checksum inválido, banco desconocido o procedencia no confiable no se convierten en destino ejecutable |
| F14 Caja | Rechazar cuentas/tipos de saldo duplicados; no sumar VES/USD ni disponible/contable |

Son reglas entre registros, aritmética, autoridad o estado externo; los esquemas no
afirman verificarlas. Longitudes bancarias, propósito, direcciones, comisiones,
horarios y datos regulatorios requieren un perfil de conector con versión fijada.

## Evolución

Agregar tipos al registro conserva los payloads comerciales existentes. Receptores
antiguos necesitan actualización explícita de capacidades para los nuevos tipos.
Negociar familias y versiones financieras/bancarias en el alta. Los esquemas cerrados
rechazan campos desconocidos; no descartarlos silenciosamente. Nuevos requisitos
obligatorios o cambios monetarios requieren otro perfil, esquemas versionados,
ejemplos de migración y negociación bilateral. No llamar al borrador listo para
producción antes de aprobar los casos del adaptador aplicable.

La [alineación con ISO 20022](17-alineacion-iso20022.md) del 2026-12-16 siguió esta
regla: solo añadió campos opcionales a los tipos financieros comunes, la instrucción de
pago, el estado de pago y el reporte de cuenta, así que la versión del perfil sigue
siendo 1.0. Su único cambio a una restricción existente amplía el patrón del BIC a
ISO 9362:2014. Las reglas I01-I15 de ese capítulo se aplican además de F01-F14 cada vez
que un documento se convierte hacia o desde un mensaje ISO 20022.
