# Interoperabilidad Financiera y Hoja de Ruta

Estado: **Borrador, sin publicar**. Investigación: 2026-10-01.
[English](../15-finance-interoperability.md) · [Contrato financiero](14-perfil-financiero.md) ·
[Alineación con ISO 20022](17-alineacion-iso20022.md).

## Dirección de Producto

La propuesta es una integración empresarial que siga el pago desde una factura
existente, pasando por evidencia bancaria, hasta el registro ERP. Una empresa pequeña
empieza con pocos datos obligatorios; una mayor añade cuentas, entidades, políticas
y conectores sin cambiar el modelo documental básico.

El sitio público de Tesote describe visibilidad bancaria consolidada, conciliación,
integración ERP bidireccional y asistencia de IA, y promociona pagos/cobros. La
navegación señala pagos y cobros como próximos, aunque otras secciones los describen
operativamente. Su disponibilidad no se considera verificada sin demostración.
Las cifras de bancos publicadas son afirmaciones del proveedor, no un inventario
comprobado. La observación procede de su [sitio público](https://www.tesote.com),
no de acceso al producto o su arquitectura interna.

Las siguientes son decisiones propuestas para FideX, no afirmaciones de carencias
de sus competidores:

| Resultado para el cliente | Contrato FideX | Trabajo adicional al esquema |
|---|---|---|
| Ver saldos y movimientos juntos | Cuentas, reportes, posición de caja | Flujos confiables, alta/consentimiento, control de integridad y antigüedad |
| Pagar proveedores desde el ERP | Instrucción/estado y aviso | Ejecución autorizada, aprobaciones, límites, prevención de duplicados |
| Cobrar facturas identificadas | Solicitud de cobro y estado | Página/enlace del proveedor, autorización del pagador, evidencia de ingreso |
| Cerrar contabilidad más rápido | Conciliación vinculada a facturas/retenciones | Motor de cruce, excepciones, asientos idempotentes |
| Operar varias entidades legales | Titular y claves del tenant | Delegación, aislamiento y administración empresarial |
| Automatizar tareas financieras | Hechos estructurados y observaciones inmutables | Recomendaciones auditables y acciones expresamente autorizadas |

Contratos abiertos, mapeos documentados y trazabilidad desde suministro hasta pago
son la base competitiva propuesta. Cobertura y confiabilidad se deben lograr banco
por banco; AS5 por sí solo no da acceso a bancos ni redes.

## Papel de los Estándares

ISO 20022 es la referencia semántica principal para pagos corporativos y reportes.
El catálogo distingue iniciación de clientes (`pain`), gestión de efectivo (`camt`)
y compensación/liquidación interbancaria (`pacs`). Este perfil modela la frontera
corporativa; su instrucción no es un `pacs.008` interbancario. Se seleccionan versiones
del [catálogo oficial](https://www.iso20022.org/iso-20022-message-definitions) y de
la guía de implementación real del banco receptor.

SWIFT ofrece servicios, perfiles y estándares MT, no un único esquema alternativo.
Su guía corporativa aborda iniciación/estado y reportes, y distingue soporte MT
corporativo de migración interbancaria. Consultar la
[guía corporativa SWIFT](https://www.swift.com/standards/iso-20022/iso-20022-faqs/corporates)
para el servicio escogido; no suponer que todos los MT desaparecieron.

GS1 aporta identificación y conceptos de pedido-a-cobro. Facturas y retenciones
existentes mantienen el vínculo comercial. La
[guía EANCOM REMADV](https://www.gs1.org/sites/default/files/docs/eancom/s4/remadv.pdf)
sirve como referencia de aviso; GLN no sustituye cuenta bancaria ni BIC.

UN/EDIFACT aporta semántica financiera corporativa:
[PAYMUL](https://service.unece.org/trade/untdid/d96a/trmd/paymul_d.htm) para pagos
múltiples, [FINSTA](https://service.unece.org/trade/untdid/d95a/trmd/finsta_d.htm)
para estados, [BANSTA](https://service.unece.org/trade/untdid/d17a/trmd/bansta_c.htm)
para estado bancario y [REMADV](https://service.unece.org/trade/untdid/d20a/trmd/remadv_c.htm)
para aplicaciones a documentos comerciales. Las versiones enlazadas establecen
significado, no un directorio obligatorio universal. Algunas descargas UNECE/GS1
no fueron accesibles; se consultaron extractos oficiales indexados. Revisar el
directorio/MIG completo sigue siendo requisito de aceptación del conector.

## Correspondencia Semántica

Este es un mapeo conceptual, no un traductor ejecutable ni equivalencia garantizada.
Para instrucciones de pago, estados de pago y reportes de cuenta, la correspondencia
elemento por elemento con versiones fijadas de `pain.001`, `pain.002` y
`camt.052/053/054` está en la [alineación con ISO 20022](17-alineacion-iso20022.md);
las filas siguientes siguen siendo la referencia para las demás familias y para
SWIFT MT y EDIFACT.
Aceptación, agrupación, páginas y requisitos bancarios necesitan más que renombrar campos.

| Familia FideX | Referencia ISO 20022 | SWIFT MT / EDIFACT | Límites |
|---|---|---|---|
| Cuentas | Conceptos de gestión de cuentas | Registro/API bancario | Datos maestros, no implementación de procesos `acmt` |
| Reporte STATEMENT | `camt.053` | MT940 / FINSTA | Conservar cuenta, secuencia, saldos, movimientos y referencias |
| Reporte INTRADAY | `camt.052` | MT942 / FINSTA según perfil | Preservar pendiente/contabilizado y cobertura |
| Reporte NOTIFICATION | `camt.054` | Avisos bancarios de débito/crédito | No es un estado completo |
| Instrucción | `pain.001` | MT101 / PAYMUL | Una cuenta/fecha FideX; dividir grupos conservando referencias |
| Estado | `pain.002` y evidencia de liquidación | BANSTA; MT según servicio | Aceptación no equivale automáticamente a SETTLED |
| Solicitud de cobro | Conceptos `pain.013` | Solicitud/enlace del proveedor | No es débito directo `pain.008`; autorización separada |
| Aviso de pago | Conceptos `remt.001` | REMADV / GS1 EANCOM REMADV | Explicar aplicaciones no prueba liquidación |
| Conciliación | Resultado de aplicación con evidencia bancaria | Específico del ERP | No se afirma un equivalente universal |
| Posición de caja | Derivada de reportes | Específica de tesorería | Moneda nativa, no operación FX ni pronóstico |

### Mapeo Ilustrativo de Campos

Las rutas son ejemplos semánticos. Repeticiones y disponibilidad cambian con el XSD,
directorio y guía exactos; el adaptador debe fijar y probar sus versiones.

| Campo FideX | Concepto origen/destino habitual | Tratamiento |
|---|---|---|
| `document_info.document_number` | `GrpHdr/MsgId`, identificador BGM | Conservar original aparte al dividir un mensaje |
| `requested_execution_date` | `PmtInf/ReqdExctnDt` | Respetar fecha/fecha-hora de la versión y corte bancario |
| `debtor_account_id` | `PmtInf/DbtrAcct` | Resolver registro autorizado; no enviar ID interno como número de cuenta |
| `payments[].end_to_end_id` | `CdtTrfTxInf/PmtId/EndToEndId` | Preservar donde se soporte; no inventar referencia del banco |
| `payments[].amount` | `CdtTrfTxInf/Amt/InstdAmt` y moneda | Decimal exacto, sin coma flotante |
| Acreedor/destino | `Cdtr`, `CdtrAcct`, `CdtrAgt` | Resolver nombres, direcciones, códigos y esquema de cuenta necesarios |
| `events[].native_status` | `TxSts`, motivos, estado propietario | Conservar valor original e interpretar según servicio |
| `entries[].bank_reference` | `Ntry/AcctSvcrRef` o referencia de detalle | Preservar referencia; asignar `entry_id` estable cuando sea necesario |
| Monto/dirección/estado | `Ntry/Amt`, `CdtDbtInd`, `Sts` | Explicitar granularidad de movimiento y detalle |
| Fechas contable/valor | `BookgDt`, `ValDt` | Mantener significado; no sustituir por hora de importación |
| `balances[]` | `Bal/Tp`, monto, dirección, fecha | Normalizar solo tipos conocidos; conservar evidencia origen |
| `allocations[].document` | Remesa estructurada / referencias REMADV | Identificar emisor y conservar facturas, notas y retenciones |

`ACCP`, `ACTC` o `ACSP` nunca son prueba universal de liquidación al acreedor. Incluso
un código parecido a liquidación depende de su significado documentado y granularidad.
Aceptar un grupo no liquida todos los items. Códigos desconocidos producen `UNKNOWN`
con procedencia e investigación.

## Contrato del Conector

Endpoint empresarial -> intercambio AS5 protegido -> adaptador autorizado -> canal
API, archivo/host-to-host o red contratado con el banco. El hub solo lee enrutamiento.
Solo un endpoint expresamente autorizado a descifrar puede transformar el payload.
El banco no necesita hablar AS5 cuando lo hace su adaptador autorizado.

Antes de habilitar un conector, publicar y acordar:

1. Banco, país, productos de cuenta, ambiente y canales contratados; operaciones,
   monedas y destinos soportados. Transporte y formato de datos son conceptos separados.
2. API/XSD/versión MT/directorio EDIFACT y guía exactos; versión del mapeo, del perfil
   financiero y dirección soportada. `source.format_version` registra versiones importadas.
3. Campos bancarios adicionales y origen autorizado: payload, maestro controlado o
   política documentada. Falta de datos obligatorios produce rechazo; nunca inventar
   direcciones, propósito, comisiones, fechas o identidad para pasar validación.
4. Normalización de estados, decimales, fechas/zonas, cuentas, identidad de movimientos,
   agrupación y páginas. No contar filas agregadas y sus detalles como montos distintos.
5. Registro de pérdidas de campos: ruta origen, ubicación retenida, regla y motivo.
   Conservar originales en almacén de evidencia con referencia por mensaje. Rechazar
   operaciones de salida cuya semántica obligatoria no pueda representarse.
6. Consentimiento, autenticación y secretos fuera del payload; titularidad, beneficiarios,
   aprobaciones, límites y controles apropiados al servicio bancario.
7. Alcance/conservación de idempotencia, recuperación, resultados inciertos, lotes
   parciales, webhooks duplicados y consultas. No prometer ejecución única sin evidencia.
8. Integridad de reportes, metas de antigüedad/latencia, cortes, recuperación, soporte y
   auditoría. No promocionar consultas periódicas o archivos como tiempo real.

Algunos perfiles transfronterizos requieren direcciones estructuradas o híbridas.
La [guía SWIFT de direcciones](https://www.swift.com/standards/iso-20022/removal-unstructured-address)
ilustra la necesidad de enriquecer un payload mínimo desde datos maestros verificados.
El borrador no afirma poder emitir directamente todos los campos bancarios. Se deben
resolver autoritativamente o requerir una extensión de perfil versionada.

Para ERP, seguir las [guías existentes](09-integracion-erp/00-indice.md). Vincular
`party_id` al participante ERP, `account_id` a su diario/cuenta, documentos a cuentas
por cobrar/pagar y `erp_posting_reference` al asiento/pago creado. Leer saldos antes
de aplicar; conservar identificadores y errores del ERP. Una guía no es un conector ejecutable.

## Perfiles de Adopción

Son paquetes operativos propuestos, no esquemas diferentes ni funcionalidades ya
instaladas. Cada cliente habilita únicamente capacidades soportadas.

| Tamaño | Alcance inicial | Controles adicionales |
|---|---|---|
| Pequeña | Reportes, saldos, cruce de facturas, pago individual aprobado | Alta guiada, aprobación bancaria, excepciones visibles |
| Mediana | Varios bancos, lotes, cobros y registro ERP | Preparador/aprobador cuando corresponda, cola de excepciones, monitoreo |
| Grande | Varias entidades, volumen, posiciones y varios ERP | Delegación, políticas, separación de funciones, recuperación y metas de servicio |

## Secuencia de Entrega

| Etapa | Entregable | Evidencia de salida |
|---|---|---|
| 0: Revisar contrato | Ocho familias y guía bilingüe | Suite aprobada; revisión de reglas por responsables bancarios/ERP |
| 1: Visibilidad | Un banco contratado y un ERP | Estados completos, saldos correctos, IDs durables y recuperación |
| 2: Conciliación | Facturas/retenciones y registro ERP | Resolver pagos parciales/excepciones; reintentos sin asientos duplicados |
| 3: Pagos | Un canal autorizado, luego lotes | Aprobación vinculada, investigación de timeouts y lotes parciales probados |
| 4: Cobros | Un proveedor de solicitud de pago | Autorización, correlación y cobros tardíos/duplicados verificados |
| 5: Escala empresarial | Más bancos/países/entidades y caja | Certificación por conector, aislamiento, carga, recuperación y antigüedad |

Priorizar un banco con acceso documentado y contratado y un ERP usado por un cliente
piloto. Empezar por Venezuela y VES/USD nativos; añadir cada jurisdicción con su
propio perfil. No comprometer una lista de bancos ni calendario sin sustento.

Familias futuras: débito directo y mandatos (`pain.008` y ciclo de mandatos),
cancelaciones (`camt.055`/`camt.029` donde apliquen), comisiones, remesas más ricas,
taxonomía de movimientos, cotizaciones/operaciones FX, pronósticos, tesorería entre
empresas, préstamos, comercio exterior y valores. Cada una requiere semántica,
requisitos y pruebas propios. Nómina puede usar lotes genéricos solo si se satisfacen
propósito, privacidad y requisitos bancarios; este borrador no es un estándar de nómina.

## Evidencia de Compatibilidad

Validar artefactos reales de salida contra esquema/MIG y reglas fijadas del banco;
probar casos aceptados/rechazados en su ambiente acordado. Probar ida y vuelta
origen-FideX-origen para el subconjunto declarado sin pérdida y documentar el resto.
Ejecutar F01-F14. Registrar banco, versión de adaptador/mapeo, fecha y evidencia.
La afirmación de compatibilidad se limita al alcance probado.

Tesote orienta resultados de producto; ISO 20022, SWIFT, GS1 y UNECE aportan referencias.
Ninguno demuestra que este borrador sea conforme, esté conectado, tenga acceso
autorizado a una red o pueda mover fondos de producción.
