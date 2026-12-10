# 16 — Comercio exterior y aduanas

Estado: **Borrador, sin publicar**. Escrito el 2026-12-10. La versión publicada del
repositorio sigue siendo v1.8.0. [English](../16-foreign-trade-customs.md).

## Propósito y límites

FideX nació para el comercio farmacéutico local. Un importador, además, tiene que
nacionalizar la mercancía antes de venderla, y hoy ese paso se hace volviendo a
teclear la factura comercial en el sistema aduanero. Este borrador permite que los
mismos documentos FideX alimenten ese paso y devuelvan su resultado al sistema
administrativo:

1. el **aviso de despacho** ahora describe varios bultos, cada uno con su SSCC;
2. el aviso de despacho y la factura aceptan una **extensión opcional de comercio exterior**;
3. un documento neutro de **datos para la declaración de aduanas** lleva lo que la
   declaración necesita y la factura comercial no trae;
4. un **aviso de desaduanamiento** devuelve los tributos efectivamente pagados y el
   costo nacionalizado por producto y lote.

Lo que este borrador no es:

- No es una declaración de aduanas. `FIDEX_CUSTOMS_DECLARATION_JSON` es la entrada
  de un traductor nacional. El agente aduanal que firma la declaración sigue siendo
  responsable de la clasificación, la valoración y la presentación.
- No es una representación del Modelo de Datos de la OMA ni declara conformidad con
  él. Los nombres de campo siguen conceptos comunes a las declaraciones de aduanas.
- No contiene lógica de ningún país. El mapeo a un sistema nacional (por ejemplo
  SIDUNEA en Venezuela) pertenece a un repositorio de traductor aparte.
- Las tasas, códigos de tributo, tipos de cambio, nombres de aduana y números de
  permiso de los ejemplos son ilustrativos. No son valores legales.

Los esquemas son normativos en cuanto a **estructura**. DEBE y NO DEBE definen
abajo requisitos adicionales que JSON Schema no puede comprobar.

## 16.1 Aviso de despacho: varios bultos

`payload.logistics.packaging` conserva `total_packages` y el `sscc` único, así que
todo documento existente sigue siendo válido. Se añadieron tres cosas:

| Campo | Significado |
|---|---|
| `packaging.packages[]` | Una entrada por bulto ([`logistic-unit`](../../schemas/_common/logistic-unit.schema.json)): `sscc` o `package_number`, `package_type`, `parent_sscc`, `gross_weight`, `net_weight`, `temperature_range`, `seal_number` |
| `packaging.total_gross_weight`, `total_net_weight` | Pesos opcionales del despacho |
| `lines[].package_allocations[]` | En qué bultos va la línea y cuánto: `sscc` o `package_number`, más `qty` |

Un bulto se identifica con su SSCC cuando lleva etiqueta GS1 y con las marcas
impresas en él (`package_number`) cuando no, algo habitual en embarques de
proveedores ajenos a la cadena farmacéutica GS1. Una caja dentro de un palé apunta
al palé con `parent_sscc`.

Reglas que un validador DEBE aplicar además del esquema:

| ID | Regla |
|---|---|
| D01 | `total_packages` es igual al número de entradas de `packages` sin `parent_sscc` |
| D02 | Cada `sscc` y cada `package_number` es único dentro del documento |
| D03 | Las cantidades de `package_allocations` de una línea suman `qty.shipped` |
| D04 | Cada asignación referencia un bulto presente en `packages` |
| D05 | Si `packaging.sscc` y `packages` están ambos presentes, ese SSCC es uno de los bultos |
| D06 | `parent_sscc` referencia un bulto presente en `packages` y nunca al propio bulto |

Ejemplos: [varios bultos, despacho local](../../examples/despatch-advice/02-asn-multi-package.json),
[embarque de importación](../../examples/despatch-advice/03-asn-import-trade-extension.json).

## 16.2 Extensión opcional de comercio exterior

Los documentos locales la omiten. Sigue el mismo enfoque de objeto extensible que
`fiscal_control`: un objeto aislado que nunca cambia el significado de los campos
base. Los tipos están en [`schemas/_common/trade.schema.json`](../../schemas/_common/trade.schema.json).

| Dónde | Objeto | Contenido |
|---|---|---|
| `payload.trade` del aviso de despacho y de la factura | `tradeTerms` | `incoterm`, `freight`, `insurance`, `other_charges`, `transport_mode`, `transport_document`, `port_of_loading`, `port_of_discharge`, `country_of_export`, `country_of_destination` |
| `lines[].trade` del aviso de despacho y de la factura | `tradeItem` | `tariff_code`, `country_of_origin`, `gross_weight`, `net_weight`, `permits` |

Convenciones:

- **Montos**: usan el tipo decimal exacto en cadena del perfil financiero
  (`{"value": "400.00", "currency": "USD"}`), porque flete y seguro suelen cobrarse en
  una moneda distinta a la de la factura. Los campos comerciales existentes de la
  factura conservan su convención numérica en USD.
- **Pesos**: números con unidad de la Recomendación 20 de UN/ECE (`KGM`, `GRM`, `LBR`, `TNE`).
- **Países**: ISO 3166-1 alfa-2; **puertos**: UN/LOCODE.
- **Código arancelario**: `hs_code` es la subpartida de seis dígitos del Sistema
  Armonizado, que es internacional. `national_code` es el código completo del arancel
  del país importador. Su longitud y significado son nacionales, así que el esquema
  solo comprueba que tenga entre 8 y 12 dígitos. Un traductor NO DEBE derivar
  `national_code` a partir de `hs_code`.
- **Incoterm**: las reglas 2020 más `DAT` de la edición 2010.

La clasificación de un producto se hace una vez y se reutiliza. El código
arancelario y el permiso sanitario dependen del producto, no del embarque, por lo
que una implementación debería guardarlos en su maestro de productos por GTIN y
copiarlos a cada documento.

## 16.3 Referencias entre documentos

Los documentos aduanales referencian a los comerciales por el **número impreso en
ellos**, nunca por un identificador de transporte. Una factura que entró por un
parser de PDF o de mensajes nunca tuvo `message_id` de AS5, pero siempre tiene un
número de factura y el número de la orden de compra o de consignación a la que
responde.

`payload.references[]` usa `documentReference`: `doc_type`, `document_number` y,
opcionalmente, `issuer_name`, `issued_at` y `message_id`. El esquema exige:

- al menos una referencia con `doc_type` `INVOICE`, y
- al menos una referencia con `doc_type` `PURCHASE_ORDER` o `CONSIGNMENT_ORDER`.

`message_id` es informativo. Un receptor DEBE cruzar por `doc_type`,
`document_number` y emisor, y NO DEBE rechazar una referencia porque falte
`message_id`.

## 16.4 `FIDEX_CUSTOMS_DECLARATION_JSON` — Datos para la declaración de aduanas

**Quién lo envía**: el importador, o el exportador en su nombre.
**Quién lo recibe**: el agente aduanal, o el traductor que le prepara la declaración.
**`doc_type`**: `CUSTOMS_DECLARATION_DATA`.
Esquema: [`fidex-customs-declaration.schema.json`](../../schemas/customs-declaration/fidex-customs-declaration.schema.json).

| Bloque | Contenido |
|---|---|
| `document_info` | `document_number`, `created_at`, `status`, `flow` (`IMPORT`/`EXPORT`), `procedure_code`, `customs_office` |
| `references` | Factura y orden, ver 16.3 |
| `parties` | `exporter`, `importer`, `declarant` — cada uno con país, y RIF o identificador fiscal extranjero |
| `trade` | `tradeTerms`; `incoterm` y `country_of_export` son obligatorios |
| `valuation` | `invoice_total`, `customs_value`, `apportionment_basis`, `exchange_rate` opcional |
| `packaging` | Número de bultos, pesos, bultos, contenedores |
| `lines[]` | Producto, descripción aduanera, `trade` (código arancelario y origen obligatorios), cantidad, lotes y el valor desglosado en factura, flete, seguro, otros y valor en aduana |

Estados:

| Estado | Significado | Exigido además por el esquema |
|---|---|---|
| `DRAFT` | Aún faltan datos; típico justo después de leer una factura | — |
| `READY_FOR_FILING` | Completo para que el agente presente | `packaging`, `trade.transport_document`, `parties.declarant`, `valuation.customs_value` |
| `FILED` | El agente presentó una declaración construida a partir de él | igual que el anterior |
| `CANCELLED` | Retirado | — |

Reglas además del esquema:

| ID | Regla |
|---|---|
| C01 | Los montos `value.invoice` de las líneas suman `valuation.invoice_total` |
| C02 | Flete, seguro y otros costos se distribuyen entre las líneas según `apportionment_basis`; lo distribuido suma exactamente los totales de `trade`, y el resto de redondeo se asigna a la última línea |
| C03 | `value.customs_value` de una línea es su valor de factura ajustado por los costos distribuidos según el Incoterm; los costos que el Incoterm ya incluye en el valor de factura no se suman otra vez |
| C04 | Los valores en aduana de las líneas suman `valuation.customs_value` |
| C05 | Las cantidades por lote de una línea suman `qty.declared` |
| C06 | Los pesos brutos de las líneas suman `packaging.total_gross_weight` |
| C07 | Un documento en `READY_FOR_FILING` lleva `national_code` en todas las líneas |

Ejemplos: [listo para presentar](../../examples/customs-declaration/01-import-ready-for-filing.json),
[borrador a partir de una factura leída por parser](../../examples/customs-declaration/02-draft-from-parsed-invoice.json).

## 16.5 `FIDEX_CUSTOMS_CLEARANCE_JSON` — Aviso de desaduanamiento

**Quién lo envía**: el agente aduanal, o el traductor que lee la salida del sistema aduanero.
**Quién lo recibe**: el sistema administrativo del importador.
**`doc_type`**: `CUSTOMS_CLEARANCE_NOTICE`.
Esquema: [`fidex-customs-clearance.schema.json`](../../schemas/customs-clearance/fidex-customs-clearance.schema.json).

| Bloque | Contenido |
|---|---|
| `document_info` | `document_number`, `created_at`, `status`, `assessed_at`, `released_at` |
| `declaration` | `registration_number`, `registration_date`, `customs_office`, `flow`, `procedure_code`, `selectivity_channel` |
| `references` | Factura y orden, ver 16.3; puede referenciar también el `CUSTOMS_DECLARATION_DATA` |
| `parties` | `importer`, `declarant`, `exporter` opcional |
| `exchange_rate` | Tasa que aplicó la aduana |
| `assessment` | `customs_value`, `duties_taxes[]`, `total_duties_taxes`, `other_costs[]`, `total_landed_cost` |
| `payment` | Referencia, instante, monto, banco |
| `lines[]` | Producto, código arancelario, cantidad, lotes, valor en aduana, tributos y `landed_cost` (`total`, `per_unit`) |
| `source_evidence` | De dónde salieron las cifras: `format`, `extraction`, `filename`, `sha256` |

Cada tributo conserva dos identificadores: `tax_type` es una categoría neutra
(`IMPORT_DUTY`, `VAT`, `CUSTOMS_FEE`, `EXCISE`, `OTHER`) y `tax_code` es el código
exactamente como lo imprime el sistema aduanero, para que nada se pierda en la
traducción.

`source_evidence` es obligatorio. Un aviso producido leyendo un PDF
(`DOCUMENT_PARSER`) o tecleado por una persona (`MANUAL_ENTRY`) no tiene la
fiabilidad de uno mapeado desde una salida estructurada (`XML_MAPPING`), y el sistema
receptor necesita saber cuál recibió antes de asentar costos.

Estados: `PAID` y `RELEASED` exigen `payment`; `RELEASED` exige además
`document_info.released_at`.

Reglas además del esquema:

| ID | Regla |
|---|---|
| L01 | `assessment.total_duties_taxes` es la suma de `assessment.duties_taxes[].amount` |
| L02 | `assessment.total_landed_cost` es valor en aduana más tributos más `other_costs` |
| L03 | Los valores en aduana de las líneas suman `assessment.customs_value` |
| L04 | Para cada `tax_code`, los montos de las líneas suman el monto a nivel de declaración |
| L05 | `landed_cost.total` de una línea es su valor en aduana más sus tributos más `other_costs_allocated` |
| L06 | Los `landed_cost.total` de las líneas suman `assessment.total_landed_cost` |
| L07 | `landed_cost.per_unit` es `landed_cost.total` dividido entre `qty.cleared` |
| L08 | Las cantidades por lote de una línea suman `qty.cleared` |
| L09 | Todos los montos de `assessment` y `lines` están en la misma moneda |

Aquí no se separan los impuestos recuperables. Que un impuesto sea costo o crédito
depende de la situación fiscal del importador, así que el sistema administrativo
decide qué valores de `tax_type` entran al costo del inventario.

Ejemplo: [importación con levante](../../examples/customs-clearance/01-import-released.json).

## 16.6 Mapeo a una declaración de SIDUNEA World

SIDUNEA es el nombre en español de ASYCUDA, el sistema aduanero de la UNCTAD.
ASYCUDA World puede guardar y cargar una declaración como archivo XML. La tabla
completa de correspondencia entre el documento neutro y los nombres de elemento
está en la [sección 16.6 de la versión en inglés](../16-foreign-trade-customs.md#166-mapping-to-an-asycuda-world-declaration);
los nombres de elemento son los mismos en ambos idiomas.

> La tabla sale de **una muestra pública**: una declaración de importación de 2016
> de otro país, hallada en un repositorio público. La estructura del XML la
> configura cada despliegue nacional. El mapeo **no** se ha verificado contra un
> archivo del SIDUNEA venezolano y DEBE confirmarse contra uno real antes de
> escribir un traductor.

Estructura observada en la muestra, de arriba abajo:

| Bloque del XML | Contenido | Bloque FideX |
|---|---|---|
| `Property` | Sentido (`Sad_flow`), número de ítems y de bultos | `document_info.flow`, `packaging` |
| `Identification` | Aduana, tipo y régimen, número de registro y de liquidación | `document_info`, `declaration` del aviso |
| `Traders`, `Declarant` | Exportador, consignatario, declarante | `parties` |
| `General_information` | Países de exportación, destino y origen | `trade` |
| `Transport` | Medio de transporte, condición de entrega (`Delivery_terms`), lugar de carga | `trade` |
| `Valuation` | Factura, flete externo e interno, seguro, otros costos, deducciones; cada uno con moneda y tasa; total CIF | `valuation`, `trade` |
| `Container` | Contenedores | `packaging.containers` |
| `Item` (repetido) | Bultos, código (`Tarification/HScode`), descripción y origen, documentos adjuntos, valoración del ítem, tributos (`Taxation/Taxation_line`) | `lines[]` |
| `Global_taxes`, `Assessment_notice`, `Financial` | Tributos globales y totales liquidados | `assessment` del aviso |

Dos hechos de la muestra que importan para un traductor:

- ASYCUDA distribuye el flete y el seguro por sí mismo con un coeficiente por ítem
  (`Alpha_coeficient_of_apportionment`). Un traductor debería entregar los totales y
  los pesos y dejar que el sistema distribuya, o reproducir su redondeo exactamente.
- La muestra no tiene elemento para lotes ni vencimientos. Solo viajan en los
  documentos FideX, y por eso el aviso de desaduanamiento los vuelve a asociar a
  cada línea.

## 16.7 Nombres de los tipos de documento

El aviso de despacho tenía dos nombres: el registro del protocolo FideX AS5
(`draft-greicodex-fidex-protocol`) lo llama `GS1_DESADV_JSON`, y este repositorio lo
llamaba `GS1_DESPATCH_ADVICE_JSON`. El registro del protocolo está publicado y no se
puede editar, así que su nombre pasa a ser el canónico aquí:

- Los emisores nuevos DEBEN usar `GS1_DESADV_JSON`.
- Los receptores DEBEN seguir aceptando `GS1_DESPATCH_ADVICE_JSON` hasta que una
  versión mayor futura lo elimine. [`04-asn-deprecated-document-type.json`](../../examples/despatch-advice/04-asn-deprecated-document-type.json)
  mantiene el alias bajo prueba.

Sigue abierto: el registro del protocolo lista `GS1_RECADV_JSON` (aviso de
recepción), para el que este repositorio no tiene esquema; y el registro del
protocolo todavía no lista los tipos `FIDEX_*_JSON` financieros y aduanales.

## 16.8 Puntos abiertos

- No se dispuso de un archivo de declaración del SIDUNEA venezolano, de un boletín
  de liquidación ni de la tabla del arancel. La sección 16.6 y la longitud de
  `national_code` están, por tanto, sin verificar para Venezuela.
- No se sabe si la liquidación llega al importador como dato estructurado o solo
  como documento impreso; de eso depende que el aviso de desaduanamiento pueda
  producirse con `XML_MAPPING` o necesite `DOCUMENT_PARSER`.
- Las declaraciones de exportación usan el mismo esquema con `flow` `EXPORT`, pero no
  se escribió ni revisó un ejemplo de exportación.
- Las reglas D01–D06, C01–C07 y L01–L09 no están implementadas en ninguna parte; su
  validador corresponde al traductor.
- Ningún agente aduanal ni importador ha revisado este borrador.
