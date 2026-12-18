# 17 — Alineación con ISO 20022 para tesorería empresa-banco

Estado: **Borrador, sin publicar**. Escrito el 2026-12-16. Borrador del perfil
financiero 1.0; la versión publicada del repositorio sigue siendo v1.8.0.
[English](../17-iso20022-alignment.md) · [Contrato financiero](14-perfil-financiero.md) ·
[Estándares y conectores](15-interoperabilidad-financiera.md).

## Propósito y límites

El capítulo 15 relaciona los documentos financieros con ISO 20022 a nivel de
conceptos. Eso no le basta a un banco: su canal empresarial espera elementos,
longitudes y códigos concretos, y la primera versión de los esquemas financieros no
tenía dónde poner varios de ellos. Este capítulo cierra esa brecha para los mensajes
que una tesorería corporativa intercambia con su banco:

1. los esquemas financieros ganaron campos **opcionales** que transportan los
   elementos ISO 20022 que un canal bancario normalmente exige o devuelve;
2. cada campo se relaciona con la ruta exacta de un elemento en una **versión fijada**
   del mensaje;
3. las reglas I01–I15 dicen cuándo un documento FideX puede convertirse sin inventar
   ni perder datos.

Un banco puede usarlo de dos maneras, con la misma tabla de correspondencias:

- **Adaptador delante del canal del banco.** El banco conserva su canal ISO 20022 de
  archivos o host-to-host. Un punto de conexión FideX autorizado convierte en ambos
  sentidos.
- **Punto de conexión nativo.** El banco recibe y emite JSON FideX y lo relaciona
  internamente con los mensajes ISO 20022 de su propio motor de pagos.

Lo que este capítulo no es:

- **No es JSON de ISO 20022.** El JSON FideX es una representación aparte, con sus
  propios nombres de campo. No se genera desde el repositorio de ISO 20022 ni está
  registrado en él.
- **No es una certificación ni una declaración de conformidad.** Ningún mensaje
  producido desde estos documentos se ha validado contra un XSD, la guía de
  implementación de un banco o el canal de pruebas de un banco. La sección
  «Evidencia de Compatibilidad» del
  [capítulo 15](15-interoperabilidad-financiera.md#evidencia-de-compatibilidad) sigue
  vigente en su totalidad.
- **No es un traductor.** Este repositorio contiene esquemas, ejemplos y tablas de
  correspondencia. No contiene código que escriba o lea XML de ISO 20022.
- **No sustituye la guía de implementación de un banco.** ISO 20022 deja casi todos
  los elementos opcionales; cada banco los restringe. Si este capítulo y la guía de un
  banco discrepan, decide la guía.

Todas las adiciones son opcionales. Todo documento que era válido antes de este
capítulo lo sigue siendo, y una integración local que no necesite nada de esto puede
ignorarlo.

## 17.1 Versiones fijadas

| Documento FideX | Mensaje ISO 20022 | Versión relacionada aquí | Última del catálogo (2026-12-16) |
|---|---|---|---|
| `FIDEX_PAYMENT_INSTRUCTION_JSON` | CustomerCreditTransferInitiation | `pain.001.001.09` | `pain.001.001.13` |
| `FIDEX_PAYMENT_STATUS_JSON` | CustomerPaymentStatusReport | `pain.002.001.10` | `pain.002.001.15` |
| `FIDEX_ACCOUNT_REPORT_JSON`, `STATEMENT` | BankToCustomerStatement | `camt.053.001.08` | `camt.053.001.14` |
| `FIDEX_ACCOUNT_REPORT_JSON`, `INTRADAY` | BankToCustomerAccountReport | `camt.052.001.08` | `camt.052.001.14` |
| `FIDEX_ACCOUNT_REPORT_JSON`, `NOTIFICATION` | BankToCustomerDebitCreditNotification | `camt.054.001.08` | `camt.054.001.14` |

Por qué las versiones de 2019 y no las últimas: el grupo Common Global Implementation
Market Practice (CGI-MP), que armoniza el uso empresa-banco, mantiene sus reglas por
país sobre la «versión ISO 2019» (su centro de documentos lista una actualización de
agosto de 2026), y son las versiones que los bancos publican con más frecuencia para
canales empresariales. **No** se asume que un banco concreto las use: un conector DEBE
fijar la versión que publique su banco y volver a comprobar contra ella cada ruta de
este capítulo.

Registro de verificación de este capítulo:

| Fuente | Qué se leyó | Fecha |
|---|---|---|
| Archivo de mensajes de ISO 20022, XSD de cada versión de la columna «Versión relacionada aquí» | Nombres de elementos, orden, cardinalidad, longitudes, patrones, listas de códigos internas | 2026-12-16 |
| Catálogo de mensajes de ISO 20022 | Identificadores de las últimas versiones | 2026-12-16 |
| Juegos de códigos externos de ISO 20022, publicación «December 2026 (v1)», archivo `3Q2026_externalcodesets_v1.xsd` | Existencia de cada código externo citado en este capítulo y usado en los ejemplos; definición de los códigos de estado, saldo, propósito y nivel de servicio que describe | 2026-12-16 |
| Combinaciones de Bank Transaction Code de ISO 20022, con fecha 30 de noviembre de 2025 | Las combinaciones dominio/familia/subfamilia citadas aquí | 2026-12-16 |

No se leyeron: los Message Definition Reports (que contienen las reglas entre
elementos), ninguna guía de uso de CGI-MP ni la guía de implementación de ningún
banco. Las afirmaciones que dependen de ellos están marcadas como tales.

## 17.2 Qué cambió en los esquemas

| Esquema | Añadido (todo opcional) |
|---|---|
| [`_common/finance`](../../schemas/_common/finance.schema.json) | Tipos `max35Text`, `uetr`, `lei`, `bic`, `externalCode`, `codeOrProprietary`, `localInstrument`, `postalAddress`, `organisationIdentifier`, `agent`, `reportedParty`, `paymentType`, `chargeBearer`, `creditorReference`, `structuredRemittance`, `bankTransactionCode`, `transactionReferences`, `charge`, `statusReason`, `entryTransaction` |
| `party` | `lei`, `bic`, `postal_address`, `country_of_residence`, `other_identifiers[]` |
| `institution` | `name`, `lei`, `clearing_system_code`, `clearing_system_proprietary`, `postal_address`; `bic` sigue ahora ISO 9362:2014 |
| `accountIdentification` | `scheme_code`, `issuer` (no se permiten con `IBAN`) |
| `account` | `type`, `name` |
| `balance` | `iso_type`, `reported_date`; nuevo valor `OTHER` de `type` |
| [`payment-instruction`](../../schemas/payment-instruction/fidex-payment-instruction.schema.json) | Instrucción: `initiating_party`, `payment_information_id`, `batch_booking`, `payment_type`, `charge_bearer`, `ultimate_debtor`. Pago: `instruction_id`, `uetr`, `payment_type`, `charge_bearer`, `ultimate_creditor`, `intermediary_agent`, `purpose_code`, `remittance_structured[]` |
| [`payment-status`](../../schemas/payment-status/fidex-payment-status.schema.json) | Reporte: `original_message_name_id`, `iso_group_status`. Evento: `iso_status`, `iso_status_reasons[]`, `original_payment_information_id`, `original_instruction_id`, `original_end_to_end_id`, `original_uetr`, `accepted_at`, `clearing_system_reference`, `charges[]` |
| [`account-report`](../../schemas/account-report/fidex-account-report.schema.json) | Reporte: `sequence`. Movimiento: `entry_reference`, `booked_at`, `bank_transaction_code`, `charges[]`, `batch`, `transactions[]` |

El único cambio a una restricción existente es el patrón del BIC, que ahora también
acepta dígitos en los cuatro primeros caracteres, como hacen ISO 9362:2014 y el tipo
`BICFIDec2014Identifier`. Todo BIC que era válido lo sigue siendo.

`bank-account`, `cash-position`, `collection-request`, `remittance-advice` y
`reconciliation` no tienen cambios propios de esquema. `bank-account` aprovecha los
campos nuevos de `account`, `institution` y `party`.

## 17.3 Tipos comunes

| Tipo FideX | Tipo ISO 20022 | Restricción que comprueba el esquema |
|---|---|---|
| `max35Text` | `Max35Text` | De 1 a 35 caracteres |
| `uetr` | `UUIDv4Identifier` | UUID versión 4 en minúsculas |
| `lei` | `LEIIdentifier` | 18 alfanuméricos y 2 dígitos; no se verifican los dígitos de control |
| `bic` | `BICFIDec2014Identifier`, `AnyBICDec2014Identifier` | 8 u 11 caracteres, formato ISO 9362:2014 |
| `externalCode` | Cualquier `External…1Code` de 1 a 4 caracteres | Alfanumérico en mayúsculas, de 1 a 4 caracteres; el valor **no** se comprueba |
| `codeOrProprietary` | Elección `Cd` / `Prtry` | Exactamente uno entre `code` y `proprietary` |
| `localInstrument` | `LocalInstrument2Choice` | `code` de hasta 35 caracteres, o `proprietary` |
| `postalAddress` | `PostalAddress24` | Longitudes de los campos; máximo 7 `address_lines` de 70 caracteres |
| `organisationIdentifier` | `GenericOrganisationIdentification1` | `id` de hasta 35; un esquema como máximo |
| `agent` | `FinancialInstitutionIdentification18` | Un sistema de compensación exige `member_id` |
| `paymentType` | `PaymentTypeInformation26` | `instruction_priority` es `HIGH` o `NORM` |
| `chargeBearer` | `ChargeBearerType1Code` | `DEBT`, `CRED`, `SHAR`, `SLEV` |
| `creditorReference` | `CreditorReferenceInformation2` | Con `type_code` `SCOR` e `issuer` `ISO`, la referencia tiene el formato `RF` de ISO 11649 |
| `structuredRemittance` | `StructuredRemittanceInformation16` | Tipo de documento de `DocumentType6Code`, o propietario |
| `bankTransactionCode` | `BankTransactionCodeStructure4` | Dominio, familia y subfamilia viajan juntos |
| `transactionReferences` | `TransactionReferences6` | Cada referencia de hasta 35 caracteres |
| `charge` | `ChargesRecord3` | El monto es obligatorio |
| `statusReason` | `StatusReasonInformation12`, `PaymentReturnReason5` | `code` o `proprietary`, no ambos |
| `money` (existente) | `ActiveOrHistoricCurrencyAndAmount` | Ver la regla I03: FideX admite más decimales que ISO 20022 |

Existen dos formas de participante a propósito. `party` es un registro del maestro del
tenant y exige `party_id`. `reportedParty` y `agent` describen a una contraparte tal
como la reporta un mensaje bancario, caso en el que puede no existir registro maestro;
`party_id` solo se llena cuando el adaptador lo resolvió.

## 17.4 Instrucción de pago ↔ `pain.001.001.09`

Las rutas son relativas a `Document/CstmrCdtTrfInitn`. Una instrucción FideX produce
un mensaje con un bloque `PmtInf`, porque una instrucción FideX tiene una sola cuenta
deudora y una sola fecha de ejecución.

### Cabecera de grupo e información de pago

| Campo FideX | Elemento | Notas |
|---|---|---|
| `document_info.document_number` | `GrpHdr/MsgId` | `Max35Text`; regla I01 |
| `document_info.created_at` | `GrpHdr/CreDtTm` | |
| — (derivado) | `GrpHdr/NbOfTxs` | Número de `payments[]`; obligatorio en el XSD |
| — (derivado) | `GrpHdr/CtrlSum`, `PmtInf/CtrlSum` | Suma decimal de `payments[].amount.value`; opcional en el XSD |
| `initiating_party` | `GrpHdr/InitgPty` | Obligatorio en el XSD. Si falta, el adaptador usa el registro del tenant autenticado |
| `payment_information_id` | `PmtInf/PmtInfId` | Si falta, `document_number` |
| — (constante) | `PmtInf/PmtMtd` | `TRF`. Los cheques (`CHK`) no están cubiertos |
| `batch_booking` | `PmtInf/BtchBookg` | |
| `payment_type` | `PmtInf/PmtTpInf` | Ver más abajo |
| `requested_execution_date` | `PmtInf/ReqdExctnDt/Dt` | No se usa la rama `DtTm` |
| `debtor_account_id` → registro | `PmtInf/Dbtr`, `DbtrAcct`, `DbtrAgt` | Los tres obligatorios en el XSD; se resuelven desde el registro `bank-account`. Regla I06 |
| `ultimate_debtor` | `PmtInf/UltmtDbtr` | Pagos por cuenta de otra entidad del grupo |
| `charge_bearer` | `PmtInf/ChrgBr` | |
| `idempotency_key`, `authorization_reference` | — | Controles de FideX. Nunca salen del adaptador |

### Cada pago (`PmtInf/CdtTrfTxInf`)

| Campo FideX | Elemento | Notas |
|---|---|---|
| `instruction_id` | `PmtId/InstrId` | Si falta, `payment_id` |
| `end_to_end_id` | `PmtId/EndToEndId` | Obligatorio en el XSD y en FideX |
| `uetr` | `PmtId/UETR` | |
| `payment_type` | `PmtTpInf` | No se permite si se fijó en la instrucción; regla I05 |
| `amount` | `Amt/InstdAmt` y su atributo `Ccy` | Regla I03. `EqvtAmt` no está cubierto |
| `charge_bearer` | `ChrgBr` | No se permite si se fijó en la instrucción; regla I05 |
| `intermediary_agent` | `IntrmyAgt1/FinInstnId` | `IntrmyAgt2` e `IntrmyAgt3` no están cubiertos |
| `destination.institution` | `CdtrAgt/FinInstnId` | `bic` → `BICFI`; `clearing_system_code` o `clearing_system_proprietary` + `national_bank_code` → `ClrSysMmbId`; `name` → `Nm`; `lei` → `LEI` |
| `creditor` | `Cdtr` | `details.name` → `Nm`; `postal_address` → `PstlAdr`; `lei`, `bic`, `other_identifiers[]`, `tax_identifiers[]` → `Id/OrgId` |
| `destination.account` | `CdtrAcct/Id` | `IBAN` → `IBAN`; otros esquemas → `Othr/Id` (34 caracteres como máximo) con `scheme_code` → `Othr/SchmeNm/Cd` e `issuer` → `Othr/Issr` |
| `ultimate_creditor` | `UltmtCdtr` | |
| `purpose_code` | `Purp/Cd` | |
| `purpose` | `Purp/Prtry` | 35 caracteres como máximo en un canal ISO 20022 |
| `remittance` | `RmtInf/Ustrd` | Una ocurrencia de 140 caracteres |
| `remittance_structured[]` | `RmtInf/Strd` | Ver más abajo |
| `destination.beneficiary_id` | — | El adaptador lo resuelve a `Cdtr`, `CdtrAcct` y `CdtrAgt` desde el maestro de beneficiarios |
| `destination.mobile_payment` | — | Fuera del subconjunto convertible; regla I07 |

### Tipos anidados

| FideX | Elemento |
|---|---|
| `payment_type.instruction_priority` | `PmtTpInf/InstrPrty` |
| `payment_type.service_level` | `PmtTpInf/SvcLvl/Cd` o `Prtry` (el XSD admite varios; FideX lleva uno) |
| `payment_type.local_instrument` | `PmtTpInf/LclInstrm/Cd` o `Prtry` |
| `payment_type.category_purpose` | `PmtTpInf/CtgyPurp/Cd` o `Prtry` |
| `party.lei` | `Id/OrgId/LEI` |
| `party.bic` | `Id/OrgId/AnyBIC` |
| `party.other_identifiers[]` | `Id/OrgId/Othr` (`Id`, `SchmeNm/Cd` o `Prtry`, `Issr`) |
| `party.tax_identifiers[]` | `Id/OrgId/Othr` con `SchmeNm/Cd` `TXID`; cómo `country` y `scheme` llenan `Issr` es una regla del perfil bancario |
| `party.details.rif` | `Id/OrgId/Othr` con `SchmeNm/Cd` `TXID` |
| `party.details.gln` | `Id/OrgId/Othr` con `SchmeNm/Cd` `GS1G` |
| `party.country_of_residence` | `CtryOfRes` |
| `postal_address.*` | `PstlAdr/Dept`, `SubDept`, `StrtNm`, `BldgNb`, `BldgNm`, `Flr`, `PstBx`, `Room`, `PstCd`, `TwnNm`, `TwnLctnNm`, `DstrctNm`, `CtrySubDvsn`, `Ctry`, `AdrLine` |
| `remittance_structured[].referred_documents[]` | `Strd/RfrdDocInf`: `Tp/CdOrPrtry/Cd` o `Prtry`, `Tp/Issr`, `Nb`, `RltdDt` |
| `remittance_structured[].amounts` | `Strd/RfrdDocAmt`: `DuePyblAmt`, `CdtNoteAmt`, `RmtdAmt` |
| `remittance_structured[].creditor_reference` | `Strd/CdtrRefInf`: `Tp/CdOrPrtry/Cd`, `Tp/Issr`, `Ref` |
| `remittance_structured[].additional_information[]` | `Strd/AddtlRmtInf` (3 como máximo) |

Los tipos de documento comercial de FideX se relacionan con `DocumentType6Code` así:
`INVOICE` → `CINV`, `CREDIT_NOTE` → `CREN`, `DEBIT_NOTE` → `DEBN`. Un comprobante de
retención no tiene código en esa lista y viaja como `type_proprietary`. La asignación
completa de un pago sigue perteneciendo a `FIDEX_REMITTANCE_ADVICE_JSON`; la remesa
estructurada dentro del pago es lo que le llega al acreedor por la cadena bancaria.

Ejemplos: [lote de proveedores](../../examples/payment-instruction/05-iso20022-supplier-batch.json),
[fondeo intercompañía](../../examples/payment-instruction/06-iso20022-treasury-intercompany.json).

## 17.5 Estado de pago ↔ `pain.002.001.10`

Las rutas son relativas a `Document/CstmrPmtStsRpt`.

| Campo FideX | Elemento | Notas |
|---|---|---|
| `source.message_id` | `GrpHdr/MsgId` | |
| `source.format_version` | — | `pain.002.001.10`, la versión exacta recibida |
| `original_document_number` | `OrgnlGrpInfAndSts/OrgnlMsgId` | |
| `original_message_name_id` | `OrgnlGrpInfAndSts/OrgnlMsgNmId` | Por ejemplo `pain.001.001.09` |
| `iso_group_status` | `OrgnlGrpInfAndSts/GrpSts` | Regla I08: nunca se copia a los pagos |
| `events[].original_payment_information_id` | `OrgnlPmtInfAndSts/OrgnlPmtInfId` | |
| `events[].original_instruction_id` | `TxInfAndSts/OrgnlInstrId` | |
| `events[].original_end_to_end_id` | `TxInfAndSts/OrgnlEndToEndId` | |
| `events[].original_uetr` | `TxInfAndSts/OrgnlUETR` | |
| `events[].iso_status` | `TxInfAndSts/TxSts` | Literal |
| `events[].iso_status_reasons[]` | `TxInfAndSts/StsRsnInf`: `Rsn/Cd` o `Prtry`, `AddtlInf` | Literal |
| `events[].accepted_at` | `TxInfAndSts/AccptncDtTm` | |
| `events[].bank_reference` | `TxInfAndSts/AcctSvcrRef` | |
| `events[].clearing_system_reference` | `TxInfAndSts/ClrSysRef` | |
| `events[].charges[]` | `TxInfAndSts/ChrgsInf` | En esta versión el elemento solo lleva `Amt` y `Agt`; `direction`, `included`, `type` y `bearer` quedan vacíos |
| `events[].payment_id` | — | El adaptador lo resuelve desde los identificadores originales |
| `events[].status` | — | Lo normaliza el perfil del conector; tabla siguiente |
| `events[].reason` | — | Motivo FideX; `code` puede repetir el primer código de motivo ISO |

`PmtInfSts`, `NbOfTxsPerSts`, `OrgnlTxRef` y `TrckrData` no tienen campo en FideX.

### Interpretación por defecto de `TxSts`

`iso_status` conserva siempre el código que envió el banco. `status` es la
normalización de FideX. La tabla es un **valor por defecto**: la descripción del
servicio de cada banco decide qué prueba cada código, y el perfil del conector DEBE
confirmar o sustituir cada fila de la que dependa.

| `iso_status` | Significado en el juego de códigos | `status` FideX por defecto |
|---|---|---|
| `RCVD` | Recibido por el banco | `SUBMITTED` |
| `ACTC` | Validación técnica superada | `ACCEPTED` |
| `ACCP` | Verificación del perfil del cliente superada | `ACCEPTED` |
| `ACWC` | Aceptado, pero el banco cambiará algo, como la fecha | `ACCEPTED`; revisar los motivos |
| `ACFC` | Verificación de fondos positiva | `ACCEPTED` |
| `PATC` | Hechas algunas de varias autorizaciones requeridas | `PENDING_APPROVAL` |
| `ACFW` | Fondos verificados, falta la confirmación del iniciador | `PENDING_APPROVAL` |
| `ACSP` | Aceptado para ejecución, liquidación en curso | `PROCESSING` |
| `ACPD` | Liberado por el banco del deudor y aceptado por la cámara | `PROCESSING` |
| `ACWP` | Aceptado sin abono en la cuenta del acreedor | `PROCESSING` |
| `PDNG` | Pendiente; habrá más verificaciones | `PROCESSING` |
| `ACSC` | Liquidación completada en la cuenta del **deudor** | `PROCESSING`; `SETTLED` solo si el perfil del conector declara el débito completado como su evidencia de liquidación |
| `ACCC` | Liquidación completada en la cuenta del **acreedor** | `SETTLED` |
| `RJCT` | Rechazado | `REJECTED` |
| `CANC` | Cancelado | `CANCELLED` |
| `BLCK` | Bloqueado: ni abonado ni devuelto | `UNKNOWN`; investigar |
| `PRES`, `CPUC`, `ACIS`, `RCVC`, `RVNA`, `RVNM`, `RVMC`, `RVNC`, `RVCM` | Códigos de solicitud de pago, retiro en efectivo, cheque y verificación del beneficiario | Sin valor por defecto |

`PART` solo existe en el juego de estados de grupo. Su definición es que algunas
transacciones fueron aceptadas y otras no han alcanzado un estado aceptado. No da
información sobre ningún pago en particular.

Ejemplo: [estado con códigos ISO](../../examples/payment-status/05-iso20022-status-codes.json).

## 17.6 Reporte de cuenta ↔ `camt.052`, `camt.053`, `camt.054` (`.001.08`)

Los tres mensajes comparten la estructura de sus movimientos. Las rutas son relativas
a `BkToCstmrStmt/Stmt` (`camt.053`), `BkToCstmrAcctRpt/Rpt` (`camt.052`) o
`BkToCstmrDbtCdtNtfctn/Ntfctn` (`camt.054`). Un reporte de cuenta FideX contiene un
solo bloque de esos; un mensaje con varios bloques produce varios documentos.

### Nivel de reporte

| Campo FideX | Elemento | Notas |
|---|---|---|
| `source.message_id` | `GrpHdr/MsgId` | |
| `report_id` | `Id` | |
| `page.number`, `page.last` | `StmtPgntn/PgNb`, `LastPgInd` (`RptPgntn`, `NtfctnPgntn`) | |
| `sequence.electronic` | `ElctrncSeqNb` | Un salto revela un estado de cuenta faltante |
| `sequence.legal` | `LglSeqNb` | |
| `period.from`, `period.to` | `FrToDt/FrDtTm`, `ToDtTm` | |
| `account_id` → registro | `Acct` | Se resuelve con el registro `bank-account` |
| `balances[]` | `Bal` | Obligatorio en `camt.053`, opcional en `camt.052`, ausente en `camt.054` |
| `balances[].iso_type` | `Bal/Tp/CdOrPrtry/Cd` o `Prtry` | Literal |
| `balances[].amount`, `direction` | `Bal/Amt`, `Bal/CdtDbtInd` | `CRDT` ↔ `CREDIT`, `DBIT` ↔ `DEBIT` |
| `balances[].reported_date`, `as_of` | `Bal/Dt/Dt` o `Bal/Dt/DtTm` | Regla I10 |

`TxsSummry`, `Intrst`, `RltdAcct`, `RptgSrc`, `CpyDplctInd`, `Bal/CdtLine` y
`Bal/Avlbty` no tienen campo en FideX.

### Tipos de saldo

| `iso_type.code` | Nombre en el juego de códigos | `type` FideX |
|---|---|---|
| `OPBD` | Opening booked | `OPENING_BOOKED` |
| `CLBD` | Closing booked | `CLOSING_BOOKED` |
| `ITBD` | Interim booked | `INTERIM_BOOKED` |
| `CLAV` | Closing available | `AVAILABLE` |
| `ITAV` | Interim available | `AVAILABLE` |
| `PRCD` | Previously closed booked | `OTHER`; `OPENING_BOOKED` solo si el perfil del banco declara que es el saldo inicial del estado de cuenta |
| `OPAV`, `FWAV`, `XPCD`, `INFO` | Opening available, forward available, expected, information | `OTHER` |

### Nivel de movimiento (`Ntry`)

| Campo FideX | Elemento | Notas |
|---|---|---|
| `entry_reference` | `NtryRef` | |
| `amount`, `direction` | `Amt`, `CdtDbtInd` | |
| `is_reversal` | `RvslInd` | |
| `status` | `Sts/Cd` | `BOOK` ↔ `BOOKED`, `PDNG` ↔ `PENDING`; regla I11 para `INFO` y `FUTR` |
| `booking_date`, `booked_at` | `BookgDt/Dt` o `BookgDt/DtTm` | Con `DtTm`, `booked_at` conserva el instante y `booking_date` su fecha |
| `value_date` | `ValDt/Dt` | |
| `bank_reference` | `AcctSvcrRef` | |
| `bank_transaction_code` | `BkTxCd`: `Domn/Cd`, `Domn/Fmly/Cd`, `Domn/Fmly/SubFmlyCd`, `Prtry/Cd`, `Prtry/Issr` | Obligatorio en el XSD; regla I12 |
| `charges[]` | `Chrgs/Rcrd`: `Amt`, `CdtDbtInd`, `ChrgInclInd`, `Tp`, `Br` | |
| `batch` | `NtryDtls/Btch`: `MsgId`, `PmtInfId`, `NbOfTxs`, `TtlAmt` | |
| `transactions[]` | `NtryDtls/TxDtls` | Tabla siguiente; regla I09 |
| `description` | `AddtlNtryInf` | |
| `entry_id` | — | Identidad estable asignada según el perfil del conector |
| `end_to_end_id`, `counterparty` | — | Copias de conveniencia para un movimiento con una sola transacción |

### Detalle de transacciones (`NtryDtls/TxDtls`)

| Campo FideX | Elemento |
|---|---|
| `references.*` | `Refs`: `MsgId`, `AcctSvcrRef`, `PmtInfId`, `InstrId`, `EndToEndId`, `UETR`, `TxId`, `MndtId`, `ChqNb`, `ClrSysRef` |
| `amount`, `direction` | `Amt`, `CdtDbtInd` |
| `instructed_amount` | `AmtDtls/InstdAmt/Amt` |
| `bank_transaction_code` | `BkTxCd` |
| `charges[]` | `Chrgs/Rcrd` |
| `counterparty`, `counterparty_account` | `RltdPties`: `Cdtr` y `CdtrAcct` en un débito, `Dbtr` y `DbtrAcct` en un crédito |
| `ultimate_counterparty` | `RltdPties/UltmtCdtr` o `UltmtDbtr` |
| `counterparty_agent` | `RltdAgts/CdtrAgt` o `DbtrAgt` |
| `purpose` | `Purp/Cd` o `Prtry` |
| `remittance_unstructured[]` | `RmtInf/Ustrd` |
| `remittance_structured[]` | `RmtInf/Strd` |
| `return_reason` | `RtrInf/Rsn/Cd` o `Prtry`, `RtrInf/AddtlInf` |
| `additional_information` | `AddtlTxInf` |

El cambio de moneda de `AmtDtls` (`CcyXchg`), `Intrst`, `Tax`, `RltdDts` y los
elementos de tarjetas, depósitos en efectivo y valores no tienen campo en FideX.

Ejemplo: [estado de cuenta con detalle de movimientos](../../examples/account-report/04-iso20022-statement-entry-details.json).

## 17.7 Juegos de códigos

ISO 20022 mantiene casi todos los códigos de negocio fuera de los esquemas de mensaje
y los vuelve a publicar cada trimestre. Por eso FideX solo comprueba la **forma** de un
código externo (`externalCode`), nunca su valor. La regla I04 dice quién comprueba el
valor.

| Campo FideX | Juego de códigos externo | Códigos usados en este capítulo |
|---|---|---|
| `payment_type.service_level.code` | `ExternalServiceLevel1Code` | `NURG` no urgente (típicamente cámara de bajo valor), `URGP` urgente (típicamente liquidación bruta en tiempo real) |
| `payment_type.category_purpose.code` | `ExternalCategoryPurpose1Code` | `SUPP`, `SALA`, `TAXS`, `INTC` intracompañía, `TREA` tesorería |
| `payment_type.local_instrument.code` | `ExternalLocalInstrument1Code` | `INST` |
| `purpose_code`, `transactions[].purpose.code` | `ExternalPurpose1Code` | `SUPP`, `INTC`, `TREA` |
| `iso_status` | `ExternalPaymentTransactionStatus1Code` | Sección 17.5 |
| `iso_group_status` | `ExternalPaymentGroupStatus1Code` | `PART` |
| `iso_status_reasons[].code` | `ExternalStatusReason1Code` | `AC01` |
| `return_reason.code` | `ExternalReturnReason1Code` | `AC04` |
| `balances[].iso_type.code` | `ExternalBalanceType1Code` | Sección 17.6 |
| `bank_transaction_code.*` | `ExternalBankTransactionDomain1Code`, `…Family1Code`, `…SubFamily1Code` | `PMNT`/`ICDT`/`DMCT`, `PMNT`/`RCDT`/`DMCT` |
| `account.type.code` | `ExternalCashAccountType1Code` | `CACC` |
| `accountIdentification.scheme_code` | `ExternalAccountIdentification1Code` | `BBAN` |
| `other_identifiers[].scheme_code` | `ExternalOrganisationIdentification1Code` | `TXID`, `GS1G` |
| `clearing_system_code` | `ExternalClearingSystemIdentification1Code` | `VE` |
| `charges[].type.code` | `ExternalChargeType1Code` | `COMM` |

Las listas internas que forman parte del XSD están enumeradas en el esquema FideX:
`ChargeBearerType1Code`, `Priority2Code`, `DocumentType6Code`, `DocumentType3Code`.

## 17.8 Reglas

DEBE y NO DEBE aplican a un adaptador que convierte entre FideX e ISO 20022. JSON
Schema comprueba I05 y la parte de forma de I01 e I04; el resto necesita código.

| ID | Regla |
|---|---|
| I01 | **Longitudes.** Un valor que va a un elemento `Max35Text` (`document_number` → `MsgId`, `payment_id` → `InstrId` cuando falta `instruction_id`, `report_id`, referencias) DEBE tener 35 caracteres o menos, un nombre de participante 140 o menos, un `Othr/Id` de cuenta 34 o menos. Un valor más largo DEBE rechazarse antes del envío. NO DEBE truncarse |
| I02 | **Juego de caracteres.** Un canal bancario puede aceptar menos caracteres que el JSON en UTF-8. El perfil del conector DEBE publicar el juego aceptado y su tabla de transliteración (por ejemplo para `ñ` y vocales acentuadas). Un valor fuera del juego sin transliteración publicada DEBE rechazarse |
| I03 | **Montos.** Los XSD fijados aceptan como máximo 18 dígitos en total y 5 decimales. El `decimal` de FideX acepta hasta 8 decimales. Un monto con más decimales que la unidad menor de la moneda, o que los que acepta el XSD, DEBE rechazarse. NO DEBE redondearse |
| I04 | **Valores de código.** El adaptador DEBE validar cada código externo contra una publicación fijada de los juegos de códigos externos y registrar cuál. De salida, un código desconocido DEBE rechazarse. De entrada, un código desconocido DEBE conservarse y marcarse, nunca sustituirse |
| I05 | **Un solo nivel.** `payment_type` y `charge_bearer` se fijan en la instrucción o en sus pagos, nunca en ambos. `purpose` y `purpose_code` se excluyen. El esquema lo impone. Refleja reglas de exclusión mutua de la definición del mensaje, que no se releyeron para este borrador |
| I06 | **Datos del deudor.** `Dbtr`, `DbtrAcct` y `DbtrAgt` se resuelven desde la cuenta registrada. Si al registro le falta lo que exige el banco (nombre, número de cuenta, identificador del banco), la instrucción DEBE rechazarse. Una identificación `TOKEN` NO DEBE enviarse como número de cuenta |
| I07 | **Pago móvil.** `destination.mobile_payment` no tiene número de cuenta, y `CdtrAcct/Id` es obligatorio siempre que exista `CdtrAcct`. Un teléfono puede viajar como alias de cuenta (`Prxy`, tipo `MBNO` o `TELE`) solo junto a un identificador de cuenta. Por eso un pago móvil queda fuera del subconjunto convertible, salvo que el perfil de un banco defina su representación |
| I08 | **Estado.** `iso_status` e `iso_status_reasons` llevan literalmente los valores del banco. `status` se fija según la interpretación del perfil del conector. Un estado de grupo o de bloque de pago NO DEBE crear ni cambiar el estado de ningún pago |
| I09 | **Movimiento y transacciones.** `transactions[]` detalla un movimiento; no es dinero adicional. Un consumidor DEBE contar el movimiento o sus transacciones, nunca ambos. Cuando están todas las transacciones del movimiento, sus montos suman el monto del movimiento; una diferencia significa que falta detalle, no dinero |
| I10 | **Fechas de saldo.** Cuando el origen da la fecha del saldo sin hora, `reported_date` la lleva literalmente y `as_of` se fija con la convención publicada del perfil del conector. La convención DEBE ser la misma para todos los estados de la cuenta |
| I11 | **Estado del movimiento.** Los movimientos `INFO` y `FUTR` no cambian un saldo contable ni pendiente. NO DEBEN importarse como `entries[]`. Su omisión se anota en el registro de pérdida de campos del conector |
| I12 | **Código de transacción bancaria.** `BkTxCd` es obligatorio en cada `Ntry`. Un reporte FideX sin `bank_transaction_code` no puede escribirse como mensaje `camt`. De entrada, el código DEBE conservarse exactamente, incluido uno propietario |
| I13 | **Los identificadores no se inventan.** El adaptador NO DEBE generar un `EndToEndId`, un `UETR` ni una referencia del acreedor en nombre del originador. Si falta uno obligatorio, se rechaza |
| I14 | **Evidencia.** El mensaje ISO 20022 original se guarda en almacenamiento controlado y se referencia con `source.message_id`; `source.format_version` registra la versión exacta. Un documento FideX es una vista normalizada, nunca el registro legal del mensaje bancario |
| I15 | **Alcance de una afirmación.** Un conector puede llamar «convertible a ISO 20022» a un documento solo para los campos de este capítulo, la versión fijada y el perfil bancario que probó. Lo listado en la sección 17.11 queda fuera de esa afirmación |

## 17.9 Operaciones de tesorería

| Operación | Cómo se expresa | Estado |
|---|---|---|
| Corrida de pago a proveedores | Instrucción de pago; `category_purpose` `SUPP`; remesa estructurada | Relacionado |
| Nómina | Instrucción de pago; `category_purpose` `SALA` | Relacionado en estructura; no cubre las reglas de privacidad y de nómina del perfil bancario |
| Pago de impuestos | Instrucción de pago; `category_purpose` `TAXS` | Relacionado en estructura; el elemento `Tax` no está cubierto |
| Fondeo entre cuentas propias o del grupo | Instrucción de pago; `category_purpose` `INTC` o `TREA` | Relacionado |
| Pago por cuenta de una entidad del grupo | `ultimate_debtor` | Relacionado |
| Ejecución urgente o no urgente | `payment_type.service_level` `URGP` / `NURG`, `instruction_priority` | Relacionado |
| Reparto de comisiones | `charge_bearer` | Relacionado |
| Seguimiento del pago | `uetr`, `payment-status` | Relacionado; los datos de rastreo del reporte de estado no |
| Estado de cuenta de cierre | Reporte de cuenta `STATEMENT` | Relacionado |
| Posición intradía | Reporte de cuenta `INTRADAY` | Relacionado |
| Aviso de débito y crédito | Reporte de cuenta `NOTIFICATION` | Relacionado |
| Posición de caja | `cash-position`, derivada de los reportes de cuenta | Sin mensaje ISO 20022; sin cambios |
| Barridos y saldo cero | El banco los reporta como movimientos con códigos de transacción bancaria como `CAMT`/`ACCB`/`SWEP` o `ZABA` | Solo se reportan. Configurar u ordenar un barrido no está cubierto |
| Cancelación o retiro de un pago | Solicitud `camt.055`, respuesta `camt.029` | No cubierto |
| Estado de cuenta a demanda | `camt.060` | No cubierto |
| Débito directo y mandatos | `pain.008`, mensajes de mandato | No cubierto |
| Operación de cambio de divisas | Mensajes `fxtr` | No cubierto |
| Pago en moneda distinta a la de la cuenta | `EqvtAmt`, `XchgRateInf` | No cubierto; el perfil financiero solo lleva transferencias en la misma moneda |
| Análisis de comisiones bancarias | `camt.086` | No cubierto |
| Apertura de cuentas, firmantes | Mensajes `acmt` | No cubierto |
| Solicitud de pago | `collection-request`, conceptualmente `pain.013` | No alineado campo por campo en este capítulo |
| Aviso de remesa | `remittance-advice`, conceptualmente `remt.001` | No alineado campo por campo en este capítulo |

## 17.10 Venezuela

Lo que está establecido:

- El juego de códigos externo `ExternalClearingSystemIdentification1Code` contiene el
  código `VE`, de nombre «VenezuelaClearingSystemID». Un banco venezolano puede
  identificarse entonces como `ClrSysMmbId/ClrSysId/Cd` `VE` con un identificador de
  miembro, sin BIC. Los ejemplos lo usan con el código bancario de cuatro dígitos.
- Una `VE_ACCOUNT` no es un IBAN. Va a `Othr/Id` (20 dígitos caben en el límite de 34
  caracteres), y los ejemplos la califican con `scheme_code` `BBAN`.
- Un RIF va a un identificador de organización con esquema `TXID`.

Lo que no está verificado:

- Si el código bancario de cuatro dígitos es el identificador de miembro que las
  instituciones venezolanas esperan bajo el código `VE`. El juego de códigos da el
  código, no el formato del identificador de miembro.
- Si algún banco venezolano ofrece un canal empresarial ISO 20022, y con qué versión.
  No se revisó la guía de implementación de ningún banco venezolano.
- El estado de ISO 20022 en el sistema nacional de pagos. Los resultados de búsqueda
  apuntan a una presentación del Banco Central de Venezuela sobre la modernización del
  sistema de pagos con XML de ISO 20022; los documentos no pudieron abrirse el
  2026-12-16, así que su fecha, alcance y estado actual se desconocen. Una migración
  interbancaria, de estar vigente, no crea por sí sola un canal empresarial.
- Cómo representan los bancos venezolanos, si lo hacen, el pago móvil, el crédito
  inmediato y el débito inmediato en ISO 20022. Ver la regla I07.
- El juego de caracteres que aceptan los canales bancarios venezolanos para nombres
  con `ñ` y acentos. Ver la regla I02.

Hay que confirmar cada punto con el banco antes de construir su conector.

## 17.11 No cubierto

Elementos de los mensajes fijados para los que FideX no tiene campo. Un conector que
necesite alguno requiere una extensión de perfil versionada; NO DEBE meter el valor en
un campo de texto libre.

| Mensaje | Elementos |
|---|---|
| `pain.001.001.09` | `Authstn`, `FwdgAgt`, `PoolgAdjstmntDt`, `DbtrAgtAcct`, `InstrForDbtrAgt`, `ChrgsAcct`, `ChrgsAcctAgt`, `Amt/EqvtAmt`, `XchgRateInf`, `ChqInstr`, `IntrmyAgt2`, `IntrmyAgt3`, cuentas de agentes, `InstrForCdtrAgt`, `RgltryRptg`, `Tax`, `RltdRmtInf`, `SplmtryData`, identificación de personas naturales (`PrvtId`), `CtctDtls`, `BrnchId`, varias ocurrencias de `SvcLvl`, `UltmtDbtr` a nivel de pago |
| `pain.002.001.10` | `PmtInfSts` y sus motivos, `NbOfTxsPerSts`, `OrgnlTxRef`, `TrckrData`, `StsId`, motivos a nivel de grupo, `ChrgsInf/Agt` |
| `camt.05x.001.08` | `TxsSummry`, `Intrst`, `RltdAcct`, `RptgSrc`, `CpyDplctInd`, `Bal/CdtLine`, `Bal/Avlbty`, `Ntry/Avlbty`, `AmtDtls/…/CcyXchg`, `TechInptChanl`, `CardTx`, `Tax`, `RltdDts`, elementos de valores y de depósitos en efectivo, movimientos con estado `INFO` o `FUTR` |

También fuera de este capítulo: el Business Application Header (`head.001`), que
algunas redes exigen alrededor de un mensaje y que el sobre AS5 no sustituye; la firma
de mensajes y el transporte del canal bancario; y los mensajes marcados «No cubierto»
en la sección 17.9.

## 17.12 Ejemplos y casos de rechazo

| Archivo | Qué muestra |
|---|---|
| [`payment-instruction/05-iso20022-supplier-batch.json`](../../examples/payment-instruction/05-iso20022-supplier-batch.json) | Dos pagos a proveedores en USD con iniciador, LEI, direcciones estructuradas, UETR, comisiones compartidas, remesa estructurada con referencia ISO 11649, cuentas IBAN y no IBAN, un banco intermediario y pago por cuenta de una filial |
| [`payment-instruction/06-iso20022-treasury-intercompany.json`](../../examples/payment-instruction/06-iso20022-treasury-intercompany.json) | Fondeo intracompañía urgente en VES entre dos bancos venezolanos identificados por código de compensación |
| [`payment-status/05-iso20022-status-codes.json`](../../examples/payment-status/05-iso20022-status-codes.json) | Un `pain.002.001.10` con estado de grupo `PART`: un pago en proceso y otro rechazado con motivo `AC01` |
| [`account-report/04-iso20022-statement-entry-details.json`](../../examples/account-report/04-iso20022-statement-entry-details.json) | Un estado de cuenta `camt.053.001.08`: números de secuencia, códigos de saldo, un movimiento de lote con dos transacciones, una comisión con código propietario y una transferencia recibida con remesa estructurada |
| [`bank-account/03-iso20022-account-attributes.json`](../../examples/bank-account/03-iso20022-account-attributes.json) | Tipo de cuenta, nombre de cuenta, código de compensación e identificadores del titular |

Todos los participantes, cuentas, identificadores y montos son sintéticos. Los valores
de LEI y BIC tienen la forma correcta y no están registrados. Trece casos de rechazo
cubren las restricciones nuevas; ver
[`examples/_invalid/README.md`](../../examples/_invalid/README.md).

## 17.13 Puntos abiertos

- No se ha producido ningún XML de ISO 20022 desde estos documentos ni se ha validado
  contra un XSD.
- Ningún banco ni equipo de tesorería ha revisado este capítulo.
- No se leyeron los Message Definition Reports; pueden existir reglas entre elementos,
  más allá de I05, que restrinjan combinaciones que este capítulo permite.
- Las versiones más nuevas (sección 17.1) no se compararon con las fijadas.
- Las reglas I01–I15 solo están documentadas. Su validador pertenece al conector.
- El registro del protocolo FideX AS5 todavía no lista los tipos financieros
  `FIDEX_*_JSON`.
