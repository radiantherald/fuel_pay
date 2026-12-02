# Fuel AutoPay API Specification: Biller Forecourt ↔ BOU ↔ BBPS

Fuel AutoPay enables automatic, cashless fuel payments at retail fuel stations using vehicle identification (FASTag RFID, with an ANPR camera that may optionally capture the vehicle registration number) linked to a customer's payment mandate. Four participants interact across three stages (**Stage 1 - Precheck and Presetting**, **Stage 2 - Fuel Dispensing**, and **Stage 3 - Payment**):

* **Biller Forecourt**: The fuel retailer's edge gateway and pump controller at the station.
* **BOU (Biller Operating Unit)**: Bridges the Biller Forecourt and BBPS.
* **BBPS (Bharat Bill Payment System)**: The central switch and Fuel AutoPay token registry.
* **COU (Customer Operating Unit)**: The customer-side payment provider that debits the customer.

## Summary of APIs

| Stage | API | Name |
| :--- | :--- | :--- |
| Stage 1 - Precheck and Presetting | `API-BLR-BOU-PRECHECK` | Fuel Precheck Initiation |
| Stage 1 - Precheck and Presetting | `API-BOU-BBPS-VERIFY` | Vehicle Fuel Precheck Request |
| Stage 2 - Fuel Dispensing | `API-BLR-BOU-COMPLETE` | Fuelling Completion & Payment Trigger |
| Stage 2 - Fuel Dispensing | `API-BOU-BBPS-TRIGGER` | Fuel Payment Trigger Request |
| Stage 3 - Payment | `API-BBPS-BOU-PAYMENT` (`E2`: BBPS → BOU) | Inbound BillPaymentRequest Forward |
| Stage 3 - Payment | `API-BOU-BLR-PAID` | Payment Notification & Forecourt Release |
| Stage 3 - Payment | `API-BBPS-BOU-DECLINE` | Trigger Response & Decline Forward |
| Stage 3 - Payment | `API-BOU-BLR-FALLBACK` | Trigger Decline & Manual Fallback Notification |

> Note: Stages 1–2 and `E1` (COU → BBPS BillPaymentRequest) / `E2` (BBPS → BOU BillPaymentRequest forward) in Stage 3 are synchronous (`E2`'s confirmation marks the token `CONSUMED` and `E1`'s confirmation finalizes payment with the COU). Biller ↔ BOU interfaces use JSON; BOU ↔ BBPS interfaces use XML (`http://bbps.org/schema`).

---

# Stage 1 - Precheck and Presetting

Vehicle arrives at the forecourt lane; the FASTag RFID reader captures the vehicle's `fastagId` (where exactly one tag is read in the lane's zone), and an ANPR camera may optionally capture the vehicle registration number.

```mermaid
sequenceDiagram
    autonumber
    participant BLR as Biller Forecourt
    participant BOU as BOU
    participant BBPS as BBPS / Central Registry

    rect rgb(235, 245, 255)
        Note over BLR,BBPS: Stage 1 - Precheck and Presetting
        Note over BLR: Vehicle arrives at lane, FASTag RFID captures fastagId (optional ANPR for reg. no.)
        BLR->>BOU: API-BLR-BOU-PRECHECK: Fuel Precheck Initiation
        BOU->>BBPS: API-BOU-BBPS-VERIFY: Vehicle Fuel Precheck
        alt Path A (Happy Path) - Vehicle eligible
            BBPS-->>BOU: eligible + precheckRefId + limit + fuel.fuelType (0000)
            BOU-->>BLR: SUCCESS (precheckRefId + limit + fuel.fuelType)
            Note over BLR: Dispenser controller preset up to authorized limit & fuel.fuelType
        else Path B (Failure Path) - Not eligible or precheck error
            BBPS-->>BOU: NOT_ELIGIBLE (FA01-FA06) or timeout
            BOU-->>BLR: NOT_ELIGIBLE / ERROR (no preset, manual payment)
        end
    end
```

## API-BLR-BOU-PRECHECK: Fuel Precheck Initiation

`POST /bou/api/v1/fuel/precheck` · Biller → BOU · synchronous

### Purpose

Sent when a vehicle's tag is read at a specific pump, before the nozzle is authorised. The BOU forwards the precheck to BBPS (`API-BOU-BBPS-VERIFY`) and answers with the token and how to set the pump.

### Request Schema

```json
{
  "requestId": "REQ-ST1-20261126-00101",
  "fastagId": "34161FA82032D6980000A001",
  "fuel": {
    "stationCode": "IOCL-KA-001",
    "laneNumber": 1,
    "dispenserId": "DISP-01"
  },
  "timestamp": "2026-11-26T07:15:30.120Z"
}
```

#### Request Data Elements

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `requestId` | String(64) | Yes | Precheck ID, unique within the station; repeated unchanged on a resend |
| `fastagId` | String(24) | Yes | FASTag ID (EPC): 24 hex characters, upper case |
| `fuel.stationCode` | String(32) | Yes | Station (outlet) code |
| `fuel.laneNumber` | Integer | Yes | Lane of the pump the vehicle is at; the token is bound to station, dispenser and lane |
| `fuel.dispenserId` | String(32) | Yes | Fuel dispenser identifier |
| `timestamp` | String (ISO 8601, UTC) | Yes | Time of this send or attempt |

### Response Schema

*Success path (`SUCCESS`):*

```json
{
  "responseCode": "SUCCESS",
  "eligible": true,
  "precheckRefId": "FAPC20261126000777",
  "availableLimit": "1500.00",
  "fuel": {
    "fillType": "AMOUNT",
    "fuelType": "PETROL"
  },
  "validitySeconds": 1800,
  "expiresAt": "2026-11-26T07:45:31.450Z",
  "timestamp": "2026-11-26T07:15:31.450Z"
}
```

*Failure path (`NOT_ELIGIBLE`):*

```json
{
  "responseCode": "NOT_ELIGIBLE",
  "eligible": false,
  "declineReason": "REGISTRATION_PAUSED",
  "timestamp": "2026-11-26T07:15:31.450Z"
}
```

#### Response Data Elements

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `responseCode` | String(16) | Yes | `SUCCESS`, `NOT_ELIGIBLE` or `ERROR` |
| `eligible` | Boolean | Yes | `true` only for `SUCCESS` |
| `precheckRefId` | String(35) | Cond | If eligible. The token issued by BBPS (opaque to the biller), sent back in the trigger |
| `availableLimit` | String (Decimal, 2 d.p.) | Cond | If eligible. The most the pump may dispense in INR (2 decimal places): the preset for `AMOUNT`, the ceiling for `FULL_TANK` (rule in `API-BOU-BBPS-VERIFY`) |
| `fuel.fillType` | String(16) | Cond | If eligible. `AMOUNT`: preset the pump to `availableLimit`. `FULL_TANK`: fill until the tank is full, stopping at `availableLimit` if it is reached first |
| `fuel.fuelType` | String(8) | Cond | If eligible. The registered fuel family (`PETROL` or `DIESEL`); the pump opens only this family's nozzles, and the grade (e.g. XP95) is chosen at the pump |
| `validitySeconds` | Integer | Cond | If eligible. Token life in seconds before the trigger (`1800`, i.e. 30 min); the trigger must arrive within it. The pump's start timeout is separate |
| `expiresAt` | String (ISO 8601, UTC) | Cond | If eligible. The same deadline as an absolute time, set by BBPS |
| `declineReason` | String(32) | Cond | If `NOT_ELIGIBLE`: `NOT_REGISTERED`, `REGISTRATION_PAUSED`, `LIMIT_EXHAUSTED`, `BILLER_NOT_ELIGIBLE`, `ACTIVE_TOKEN`, `PAYMENT_UNAVAILABLE` or `SYSTEM_TIMEOUT` (see `API-BOU-BBPS-VERIFY`) |
| `errorCode` | String(16) | Cond | If `ERROR`: BOU-defined error code (e.g. validation or upstream failure) |
| `errorMessage` | String(128) | Cond | If `ERROR`: human-readable error description |
| `timestamp` | String (ISO 8601, UTC) | Yes | Response time |

---

## API-BOU-BBPS-VERIFY: Vehicle Fuel Precheck Request

`POST /bbps/fuel-autopay/1.0/precheck/{refId}` · BOU → BBPS · synchronous XML

### Purpose

The BOU maps the forecourt JSON into BBPS XML, passing `fastagId` and `fuel.*` (`stationCode`, `laneNumber`, `dispenserId`) to BBPS unchanged. BBPS checks the registration and the biller (MCC `5541`/`5542`), works out `availableLimit`, and issues a token (`ISSUED`) bound to the station, dispenser and lane.

| `Fuel/@fillType` | How `availableLimit` is calculated | Pump behaviour |
| :--- | :--- | :--- |
| `AMOUNT` | Lowest of: customer's configured fill amount, the hard cap, and the amount available under the configured customer payment model | Pump is preset to `availableLimit` |
| `FULL_TANK` | Lowest of: the hard cap, and the amount available under the configured customer payment model | Pump fills until the tank is full, stopping at `availableLimit` if reached first |

* **Hard cap**: the maximum cost of any single fill — `"10000.00"` INR (₹10,000.00) by default, configurable up to `"15000.00"` INR (₹15,000.00).
* **No response from BBPS within 180 s**: if BBPS fails to respond to `API-BOU-BBPS-VERIFY` within 180 s, the BOU replies `SYSTEM_TIMEOUT` to the pump (`API-BLR-BOU-PRECHECK`) so the lane isn't blocked, while retrying `API-BOU-BBPS-VERIFY` in the background with the same `Head/@refId`.

### Request Schema

```xml
<bbps:FuelPrecheckRequest xmlns:bbps="http://bbps.org/schema">
  <Head refId="K7QX2MVA9RTLB4ZC8NWE1HYS5DG63301245" msgId="M4TZ8QKX1VNB6RWD9LYC3HGA7PE63301245" origInst="OU12" ts="2026-11-26T12:45:30+05:30" ver="1.0"/>
  <Biller id="IOCL00000NAT01"/>
  <Vehicle fastagId="34161FA82032D6980000A001"/>
  <Fuel stationCode="IOCL-KA-001" laneNumber="1" dispenserId="DISP-01"/>
</bbps:FuelPrecheckRequest>
```

#### Request Data Elements

| Element / Attribute | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `Head/@refId` | String(35) | Yes | Fixed-length 35-char reference ID generated by the sender; unchanged on resends |
| `Head/@msgId` | String(35) | Yes | Fixed-length 35-char message ID; the same on every resend |
| `Head/@origInst` | String(4) | Yes | BBPS-allocated code of the institution sending the message (the BOU) |
| `Head/@ts` | String (ISO 8601, +05:30) | Yes | Request send timestamp with Indian offset |
| `Head/@ver` | String(4) | Yes | BBPS protocol version (`1.0`) |
| `Biller/@id` | String(14) | Yes | BBPS-allocated biller ID, fixed length 14: short name (9), coverage (3), number (2) |
| `Vehicle/@fastagId` | String(24) | Yes | FASTag ID (EPC): 24 hex characters, upper case |
| `Fuel/@stationCode` | String(32) | Yes | Station (outlet) code |
| `Fuel/@laneNumber` | Integer | Yes | Pump lane number |
| `Fuel/@dispenserId` | String(32) | Yes | Fuel dispenser identifier |

### Response Schema

*Success path (`eligible="true"`):*

```xml
<bbps:FuelPrecheckResponse xmlns:bbps="http://bbps.org/schema">
  <Head refId="K7QX2MVA9RTLB4ZC8NWE1HYS5DG63301245" ts="2026-11-26T12:45:30+05:30" ver="1.0"/>
  <Result eligible="true" precheckRefId="FAPC20261126000777" availableLimit="1500.00" validitySeconds="1800" expiresAt="2026-11-26T13:15:30+05:30" rspCd="0000"/>
  <Fuel fillType="AMOUNT" fuelType="PETROL"/>
</bbps:FuelPrecheckResponse>
```

*Failure path (`eligible="false"`):*

```xml
<bbps:FuelPrecheckResponse xmlns:bbps="http://bbps.org/schema">
  <Head refId="K7QX2MVA9RTLB4ZC8NWE1HYS5DG63301245" ts="2026-11-26T12:45:30+05:30" ver="1.0"/>
  <Result eligible="false" declineReason="ACTIVE_TOKEN" rspCd="FA05"/>
</bbps:FuelPrecheckResponse>
```

#### Response Data Elements

| Element / Attribute | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `Head/@refId` | String(35) | Yes | Echoed `Head/@refId` from the request |
| `Head/@ts` | String (ISO 8601, +05:30) | Yes | Response timestamp with Indian offset |
| `Head/@ver` | String(4) | Yes | BBPS protocol version (`1.0`) |
| `Result/@eligible` | Boolean | Yes | Eligibility verdict (`true` or `false`) |
| `Result/@precheckRefId` | String(35) | Cond | If eligible. Token created in the registry (`ISSUED`) |
| `Result/@availableLimit` | String (Decimal, 2 d.p.) | Cond | If eligible. Maximum authorized amount in INR (2 decimal places) |
| `Fuel/@fillType` | String(16) | Cond | If eligible. `AMOUNT` or `FULL_TANK` |
| `Fuel/@fuelType` | String(8) | Cond | If eligible. Registered fuel family (`PETROL` or `DIESEL`) |
| `Result/@validitySeconds` | Integer | Cond | If eligible. Token life in seconds before the trigger, counted from this response (e.g. `1800`, i.e. 30 min) |
| `Result/@expiresAt` | String (ISO 8601, +05:30) | Cond | If eligible. The same deadline as an absolute time |
| `Result/@declineReason` | String(32) | Cond | If not eligible (see Precheck Decline Codes below) |
| `Result/@rspCd` | String(5) | Yes | `0000`, or `FA01`–`FA06` (see Precheck Decline Codes below) |

#### Precheck Decline Codes (`FA01`–`FA06`)

| `Result/@rspCd` | `Result/@declineReason` | Meaning |
| :--- | :--- | :--- |
| `FA01` | `NOT_REGISTERED` | Vehicle not registered |
| `FA02` | `REGISTRATION_PAUSED` | Registration paused or suspended |
| `FA03` | `LIMIT_EXHAUSTED` | Less than `"100.00"` INR (₹100.00, the minimum fill) available |
| `FA04` | `BILLER_NOT_ELIGIBLE` | Biller not eligible (MCC mismatch) |
| `FA05` | `ACTIVE_TOKEN` | The vehicle has an active token at another pump |
| `FA06` | `PAYMENT_UNAVAILABLE` | The customer's COU didn't answer within 180 s |

`SYSTEM_TIMEOUT` is the BOU's own `declineReason` to the pump (`API-BLR-BOU-PRECHECK`) when BBPS doesn't answer in time; BBPS never returns it.

---

# Stage 2 - Fuel Dispensing

```mermaid
sequenceDiagram
    autonumber
    participant BLR as Biller Forecourt
    participant BOU as BOU
    participant BBPS as BBPS / Central Registry
    participant COU as COU (Customer Operating Unit)

    rect rgb(240, 250, 240)
        Note over BLR,COU: Stage 2 - Fuel Dispensing
        Note over BLR: Vehicle confirmed at nozzle, fuels up to preset or ceiling
        BLR->>BOU: API-BLR-BOU-COMPLETE: Fuelling Completion & Trigger (fuel.*, amount)
        BOU->>BBPS: API-BOU-BBPS-TRIGGER: Fuel Payment Trigger
        alt Path A (Happy Path) - Token valid and ACCEPTED
            BBPS-->>BOU: ACCEPTED (0000)
            BOU-->>BLR: ACCEPTED (payment started, not yet paid)
            BBPS->>COU: Request payment for locked token
        else Path B (Failure Path) - Token expired or invalid
            BBPS-->>BOU: REJECTED (e.g. TRG05 WRONG_DISPENSER)
            BOU-->>BLR: REJECTED (collect payment manually)
        end
    end
```

## API-BLR-BOU-COMPLETE: Fuelling Completion & Payment Trigger

`POST /bou/api/v1/fuel/trigger` · Biller → BOU · synchronous

### Purpose

Sent at nozzle hang-up for every fill that dispensed fuel (0 ml hang-ups do not trigger a payment). A preset is only a ceiling: the customer pays for what was dispensed.

| Fill | `fuel.fillType` | Pump preset | `amount` |
| :--- | :--- | :--- | :--- |
| Recurring fixed amount (e.g. ₹300.00) | `AMOUNT` | `"300.00"` | Actual, up to `"300.00"` (less if the tank fills first or the customer stops early) |
| Single-visit fixed amount (e.g. ₹500.00) | `AMOUNT` | `"500.00"` | Actual, up to `"500.00"` |
| Single-visit full tank | `FULL_TANK` | Ceiling `availableLimit` (e.g. `"5000.00"`) | Actual, up to the ceiling (less when the tank fills first) |

The BOU forwards these values to BBPS unchanged (`API-BOU-BBPS-TRIGGER`).

### Request Schema

```json
{
  "triggerId": "TRG-ST1-20261126-0992",
  "precheckRefId": "FAPC20261126000777",
  "amount": "1496.50",
  "startedAt": "2026-11-26T07:18:10.000Z",
  "completedAt": "2026-11-26T07:22:45.000Z",
  "fuel": {
    "stationCode": "IOCL-KA-001",
    "laneNumber": 1,
    "dispenserId": "DISP-01",
    "nozzleId": "NZ-01-MS",
    "fuelType": "PETROL",
    "volumeMl": 14600,
    "unitPricePerL": "102.50",
    "startTotalizerMl": 104500000,
    "endTotalizerMl": 104514600
  },
  "timestamp": "2026-11-26T07:22:45.300Z"
}
```

#### Request Data Elements

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `triggerId` | String(64) | Yes | Biller's sale ID, unique within the station; the same on every resend |
| `precheckRefId` | String(35) | Yes | The token issued at precheck |
| `amount` | String (Decimal, 2 d.p.) | Yes | Sale amount in INR (2 decimal places); more than `"0.00"` |
| `startedAt` | String (ISO 8601, UTC) | Yes | Timestamp when nozzle was lifted (flow started) |
| `completedAt` | String (ISO 8601, UTC) | Yes | Timestamp when nozzle was hung up |
| `fuel.stationCode` | String(32) | Yes | Station (outlet) code |
| `fuel.laneNumber` | Integer | Yes | Lane the fuel was delivered to |
| `fuel.dispenserId` | String(32) | Yes | Fuel dispenser identifier |
| `fuel.nozzleId` | String(32) | Yes | Fuel nozzle used |
| `fuel.fuelType` | String(8) | Yes | Family dispensed (`PETROL` or `DIESEL`). The outlet maps its grades to the family (e.g. `MS` and `XP95` are `PETROL`, `HSD` is `DIESEL`) |
| `fuel.volumeMl` | Integer | Yes | Dispensed volume in millilitres |
| `fuel.unitPricePerL` | String (Decimal, 2 d.p.) | Yes | Pump price in INR per litre (2 decimal places) |
| `fuel.startTotalizerMl` | Long | Yes | Nozzle totalizer reading before the fill (mL) |
| `fuel.endTotalizerMl` | Long | Yes | Nozzle totalizer reading after the fill (mL) |
| `timestamp` | String (ISO 8601, UTC) | Yes | Time of this send or attempt |

### Response Schema

*Success path (`ACCEPTED`):*

```json
{
  "statusCode": "ACCEPTED",
  "triggerId": "TRG-ST1-20261126-0992",
  "triggerRefId": "R3WN8YKD5PXG1TQZ7CBM4AVL9HE63301252",
  "precheckRefId": "FAPC20261126000777",
  "timestamp": "2026-11-26T07:22:45.900Z"
}
```

*Failure path (`REJECTED`):*

```json
{
  "statusCode": "REJECTED",
  "triggerId": "TRG-ST1-20261126-0992",
  "triggerRefId": "R3WN8YKD5PXG1TQZ7CBM4AVL9HE63301252",
  "precheckRefId": "FAPC20261126000777",
  "rejectReason": "WRONG_DISPENSER",
  "timestamp": "2026-11-26T07:22:45.900Z"
}
```

#### Response Data Elements

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `statusCode` | String(16) | Yes | `ACCEPTED` (payment started, not yet paid), `REJECTED` (token invalid, expired or closed; collect payment manually while the vehicle is still at the pump) or `ERROR` (failure, timeout or token conflict; see `errorCode`) |
| `triggerId` | String(64) | Yes | Echoed, so the gateway can clear its outbox |
| `triggerRefId` | String(35) | Cond | If `ACCEPTED` or `REJECTED`: the `Head/@refId` the BOU sent to BBPS |
| `precheckRefId` | String(35) | Cond | If `ACCEPTED` or `REJECTED`: echoed |
| `rejectReason` | String(32) | Cond | If `REJECTED`: `TOKEN_NOT_FOUND`, `TOKEN_EXPIRED`, `TOKEN_CLOSED` or `WRONG_DISPENSER` (see `API-BOU-BBPS-TRIGGER`) |
| `errorCode` | String(16) | Cond | If `ERROR`: BOU-defined error code (e.g. validation failure, BBPS timeout requiring resend, or token conflict requiring hold/reconciliation) |
| `errorMessage` | String(128) | Cond | If `ERROR`: human-readable error description |
| `timestamp` | String (ISO 8601, UTC) | Yes | Response time |

---

## API-BOU-BBPS-TRIGGER: Fuel Payment Trigger Request

`POST /bbps/fuel-autopay/1.0/trigger/{refId}` · BOU → BBPS · synchronous XML

### Purpose

The BOU maps the trigger into BBPS XML, passing `triggerId`, `amount`, and `fuel.*` (`stationCode`, `laneNumber`, `dispenserId`, `fuelType`, `volumeMl`, `unitPricePerL`) unchanged. BBPS validates the token in strict check order (`TRG01`–`TRG05` below) and stops at the first failure; when all checks pass (`0000`), BBPS locks the token (`TRIGGERED`), answers `ACCEPTED` as soon as the lock is saved, and requests payment from the COU under the configured customer payment model.

### Request Schema

```xml
<bbps:FuelTriggerRequest xmlns:bbps="http://bbps.org/schema">
  <Head refId="R3WN8YKD5PXG1TQZ7CBM4AVL9HE63301252" msgId="H2LX7WPB5KTD9QNV3MRZ8CYA1GF63301252" origInst="OU12" ts="2026-11-26T12:52:45+05:30" ver="1.0"/>
  <Trigger precheckRefId="FAPC20261126000777" triggerId="TRG-ST1-20261126-0992" amount="1496.50"/>
  <Biller id="IOCL00000NAT01"/>
  <Fuel stationCode="IOCL-KA-001" laneNumber="1" dispenserId="DISP-01" fuelType="PETROL" volumeMl="14600" unitPricePerL="102.50"/>
</bbps:FuelTriggerRequest>
```

#### Request Data Elements

| Element / Attribute | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `Head/@refId` | String(35) | Yes | Fixed-length 35-char reference ID generated by the sender; unchanged on resends |
| `Head/@msgId` | String(35) | Yes | Fixed-length 35-char message ID; the same on every resend |
| `Head/@origInst` | String(4) | Yes | BBPS-allocated code of the institution sending the message (the BOU) |
| `Head/@ts` | String (ISO 8601, +05:30) | Yes | Request send timestamp with Indian offset |
| `Head/@ver` | String(4) | Yes | BBPS protocol version (`1.0`) |
| `Trigger/@precheckRefId` | String(35) | Yes | The token issued at precheck |
| `Trigger/@triggerId` | String(64) | Yes | Biller's sale ID, unique within the station |
| `Trigger/@amount` | String (Decimal, 2 d.p.) | Yes | Sale amount in INR (2 decimal places) |
| `Biller/@id` | String(14) | Yes | BBPS-allocated biller ID, fixed length 14: short name (9), coverage (3), number (2) |
| `Fuel/@stationCode` | String(32) | Yes | Station (outlet) code |
| `Fuel/@laneNumber` | Integer | Yes | Pump lane number |
| `Fuel/@dispenserId` | String(32) | Yes | Fuel dispenser identifier |
| `Fuel/@fuelType` | String(8) | Yes | Fuel family dispensed (`PETROL` or `DIESEL`) |
| `Fuel/@volumeMl` | Integer | Yes | Dispensed volume in millilitres |
| `Fuel/@unitPricePerL` | String (Decimal, 2 d.p.) | Yes | Pump price in INR per litre (2 decimal places) |

### Response Schema

*Success path (`ACCEPTED`):*

```xml
<bbps:FuelTriggerResponse xmlns:bbps="http://bbps.org/schema">
  <Head refId="R3WN8YKD5PXG1TQZ7CBM4AVL9HE63301252" ts="2026-11-26T12:52:45+05:30" ver="1.0"/>
  <Result status="ACCEPTED" rspCd="0000"/>
</bbps:FuelTriggerResponse>
```

*Failure path (`REJECTED`):*

```xml
<bbps:FuelTriggerResponse xmlns:bbps="http://bbps.org/schema">
  <Head refId="R3WN8YKD5PXG1TQZ7CBM4AVL9HE63301252" ts="2026-11-26T12:52:45+05:30" ver="1.0"/>
  <Result status="REJECTED" rspCd="TRG05"/>
</bbps:FuelTriggerResponse>
```

#### Response Data Elements

| Element / Attribute | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `Head/@refId` | String(35) | Yes | Echoed `Head/@refId` from the request |
| `Head/@ts` | String (ISO 8601, +05:30) | Yes | Response timestamp with Indian offset |
| `Head/@ver` | String(4) | Yes | BBPS protocol version (`1.0`) |
| `Result/@status` | String(16) | Yes | `ACCEPTED` or `REJECTED` |
| `Result/@rspCd` | String(5) | Yes | `0000`, or `TRG01`–`TRG05` (see Trigger Outcome Codes below) |

#### Trigger Outcome Codes (`0000`, `TRG01`–`TRG05`)

Evaluated in check order (`1`–`5`), stopping at the first failure:

| Order | BBPS `Result/@rspCd` | Meaning | Pump `statusCode` | Pump `rejectReason` / guidance | Token afterwards |
| :--- | :--- | :--- | :--- | :--- | :--- |
| — | `0000` | All checks pass; token locked to this sale and payment requested from the COU | `ACCEPTED` | — | `TRIGGERED` |
| 1 | `TRG01` | **Token not found** (`precheckRefId` does not exist) | `REJECTED` | `TOKEN_NOT_FOUND` | — |
| 2 | `TRG02` | **Token expired** (trigger arrived after `expiresAt`) | `REJECTED` | `TOKEN_EXPIRED` | `EXPIRED` |
| 3 | `TRG03` | **Token already closed** (previously rejected or closed without payment) | `REJECTED` | `TOKEN_CLOSED` | `CLOSED` |
| 4 | `TRG04` | **Token already used by another `triggerId`** (locked, in progress, or paid by a different sale) | `ERROR` | Conflict — hold / reconcile, do not collect blindly | Unchanged |
| 5 | `TRG05` | **Pump/biller mismatch** (biller, station, dispenser, or lane differs from precheck) | `REJECTED` | `WRONG_DISPENSER` | `CLOSED` (`REJECTED`) |

---

# Stage 3 - Payment

> Note: Confirmation/webhook `[ACK]` responses are highlighted in purple in the rendered diagram.

```mermaid
sequenceDiagram
    autonumber
    participant BLR as Biller Forecourt
    participant BOU as BOU
    participant BBPS as BBPS / Central Registry
    participant COU as COU (Customer Operating Unit)

    rect rgb(255, 248, 235)
        Note over BLR,COU: Stage 3 - Payment
        alt Path A (Happy Path) - Payment succeeds
            COU->>BBPS: E1 (COU → BBPS): BillPaymentRequest (payment collected)
            BBPS->>BOU: API-BBPS-BOU-PAYMENT (E2: BBPS → BOU): BillPaymentRequest Forward
            BOU-->>BBPS: [ACK] Confirmed (000 Successful, amount verified, approvalRefNum), token CONSUMED
            BBPS-->>COU: [ACK] Confirmed (payment final + approvalRefNum)
            BOU->>BLR: API-BOU-BLR-PAID: Payment Notification (sale is paid)
            Note over BLR: Payment received notification in POS machine
            BLR-->>BOU: [ACK] CONFIRMED (invoiceNumber)
        else Path B (Failure Path) - Payment declined, failed or timed out
            COU-->>BBPS: Payment declined / timeout
            BBPS->>BOU: API-BBPS-BOU-DECLINE: Decline (DECLINED / TIMEOUT), token DECLINED
            BOU-->>BBPS: [ACK] ACK (0000)
            BOU->>BLR: API-BOU-BLR-FALLBACK: Trigger Decline & Manual Fallback
            BLR-->>BOU: [ACK] ACKNOWLEDGED (MANUAL_PAYMENT_ACTIVE)
        end
    end
```

## API-BBPS-BOU-PAYMENT (E2: BBPS → BOU): Inbound BillPaymentRequest Forward

`POST {bouEndpoint}/bbps/BillPaymentRequest/1.0/urn:referenceId:{refId}` · BBPS → BOU · synchronous XML

### Purpose

After the COU collects the payment under the configured customer payment model, it sends the synchronous `BillPaymentRequest` (`E1`: COU → BBPS). BBPS accepts it only for a `TRIGGERED` token, moves the token to `IN_PROGRESS`, and forwards it here (`E2`: BBPS → BOU).

The BOU validates `E2` (BBPS → BOU) synchronously and returns the final business verdict directly in the `E2` response:
* **`000` (Success):** `E2` (BBPS → BOU) passes the BOU's checks. BBPS marks the token `CONSUMED` (`supportDeemed` = `Yes`, so an accepted success cannot be reversed), updates the amount available, and confirms the payment directly to the COU in the `E1` (COU → BBPS) response; the BOU then sends the payment credit (`API-BOU-BLR-PAID`).
* **`200` (Failure):** Returned if the amount differs from the trigger's `amount`, if the token isn't a sale the BOU accepted, if the sale is already declined or closed, or if it is already paid by a different payment (another `refId`). BBPS declines the payment to the COU in `E1` (COU → BBPS) (a token that is already `CONSUMED` stays `CONSUMED`; `approvalRefNum` carries `AB123456`). If `E2` (BBPS → BOU) can't be delivered or fails, BBPS declines the payment (see Appendix B: Token Lifecycle).

### Request Schema

```xml
<bbps:BillPaymentRequest xmlns:bbps="http://bbps.org/schema">
  <Head refId="D6HB1ZTC9MWQ4XLR8PKE2GNY7VA63301253" origInst="BBCU" ts="2026-11-26T12:53:00+05:30" ver="1.0"/>
  <Txn txnReferenceId="PP0163308812AB34CD56" msgId="V8NC3QYT6ZKM1BXR5WDH9LPA4GE63301253" type="FORWARD TYPE REQUEST"/>
  <BillDetails>
    <Biller id="IOCL00000NAT01"/>
    <CustomerParams>
      <Tag name="FASTAG_ID" value="34161FA82032D6980000A001"/>
      <Tag name="PRECHECK_REF_ID" value="FAPC20261126000777"/>
    </CustomerParams>
  </BillDetails>
  <Amount>
    <Amt amount="1496.50" custConvFee="0.00" currency="356"/>
  </Amount>
  <PaymentMethod paymentMode="AutoPay" autoPay="Yes" quickPay="Yes" splitPay="No"/>
</bbps:BillPaymentRequest>
```

#### Request Data Elements

| Element / Attribute | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `Head/@refId` | String(35) | Yes | Fixed-length 35-char reference ID generated by the COU; unchanged end to end |
| `Head/@origInst` | String(4) | Yes | `BBCU`, since BBPS forwards the message. The COU is the first 4 characters of `Txn/@txnReferenceId` |
| `Head/@ts` | String (ISO 8601, +05:30) | Yes | Request send timestamp with Indian offset |
| `Head/@ver` | String(4) | Yes | BBPS protocol version (`1.0`) |
| `Txn/@txnReferenceId` | String(20) | Yes | BBPS transaction reference, fixed length 20: originating OU ID (4), Julian date (4), random characters (12) |
| `Txn/@msgId` | String(35) | Yes | Fixed-length 35-char message ID created by the COU; the same on every resend |
| `Txn/@type` | String(50) | Yes | `FORWARD TYPE REQUEST` |
| `BillDetails/Biller/@id` | String(14) | Yes | BBPS-allocated ID of the fuel biller |
| `BillDetails/CustomerParams/Tag` | Array | Yes | `<Tag name="..." value="..."/>` pairs for `FASTAG_ID` and `PRECHECK_REF_ID` |
| `Amount/Amt/@amount` | String (Decimal, 2 d.p.) | Yes | Payment amount in INR (2 decimal places); must equal the trigger's `amount` |
| `Amount/Amt/@custConvFee` | String (Decimal, 2 d.p.) | Yes | Customer convenience fee (`"0.00"`) |
| `Amount/Amt/@currency` | String(3) | Yes | ISO 4217 numeric currency code (`356` for INR) |
| `PaymentMethod/@paymentMode` | String(50) | Yes | A BBPS payment mode; determined by the configured customer payment model |
| `PaymentMethod/@autoPay` | String(3) | Cond | `Yes` (payment made automatically). The BOU doesn't reject an `E2` (BBPS → BOU) without it |
| `PaymentMethod/@paymentFlowIdentification` | String | Cond | Determined by the configured customer payment model. The BOU doesn't reject an `E2` (BBPS → BOU) without it |
| `PaymentMethod/@payerAccountType` | String | Cond | Determined by the configured customer payment model. The BOU doesn't reject an `E2` (BBPS → BOU) without it |
| `PaymentMethod/@quickPay` | String(3) | Yes | `Yes` |
| `PaymentMethod/@splitPay` | String(3) | Yes | `No` |

### Response Schema

*Success path (`000` Successful):*

```xml
<bbps:Ack xmlns:bbps="http://bbps.org/schema" api="PAYMENT_REQUEST" refId="D6HB1ZTC9MWQ4XLR8PKE2GNY7VA63301253" msgId="V8NC3QYT6ZKM1BXR5WDH9LPA4GE63301253" rspCd="Successful" ts="2026-11-26T12:53:01+05:30">
  <Reason approvalRefNum="AP2611261253001" responseCode="000" responseReason="Successful"/>
  <BillerResponse amount="1496.50"/>
</bbps:Ack>
```

*Failure path (`200` Failure):*

```xml
<bbps:Ack xmlns:bbps="http://bbps.org/schema" api="PAYMENT_REQUEST" refId="D6HB1ZTC9MWQ4XLR8PKE2GNY7VA63301253" msgId="V8NC3QYT6ZKM1BXR5WDH9LPA4GE63301253" rspCd="Successful" ts="2026-11-26T12:53:01+05:30">
  <Reason approvalRefNum="AB123456" responseCode="200" responseReason="Failure" complianceReason="Amount differs from the trigger"/>
  <BillerResponse amount="1496.50"/>
</bbps:Ack>
```

#### Response Data Elements

| Element / Attribute | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `@api` | String(50) | Yes | Message being confirmed: `PAYMENT_REQUEST` |
| `@refId` | String(35) | Yes | Echoed `Head/@refId` from the request |
| `@msgId` | String(35) | Yes | Echoed `Txn/@msgId` from the request |
| `@ts` | String (ISO 8601, +05:30) | Yes | Response timestamp with Indian offset |
| `@rspCd` | String(50) | Yes | Transport/schema code: `Successful`, `VALIDATION_ERR` or `DUPLICATE_REQ` |
| `Reason/@approvalRefNum` | String(100) | Cond | On `Successful`: BOU's approval reference (4 to 100 chars), sent to the biller in `API-BOU-BLR-PAID` and to the COU in `E1` (COU → BBPS) (`AB123456` on failure) |
| `Reason/@responseCode` | String(3) | Cond | On `Successful`: `000` (success) or `200` (failure) |
| `Reason/@responseReason` | String(50) | Cond | On `Successful`: `Successful` or `Failure` |
| `Reason/@complianceRespCd` | String(6) | Cond | On `200` failure: BBPS compliance response code |
| `Reason/@complianceReason` | String(100) | Cond | On `200` failure: `Amount differs from the trigger`, `Not an accepted sale`, `Sale declined or closed` or `Sale already paid` |
| `BillerResponse/@amount` | String (Decimal, 2 d.p.) | Cond | Amount in INR (2 decimal places); equals the `E2` (BBPS → BOU) amount |
| `errorMessages/error` | Array | Cond | Included on `VALIDATION_ERR`: `<errorCd>` and `<errorDtl>` elements |

---

## API-BOU-BLR-PAID: Payment Notification & Forecourt Release

`POST {billerBaseUrl}/biller/webhook/fuel/payment-credit` · BOU → Biller · webhook

### Purpose

Tells the biller the sale is paid. It is sent only after BBPS has received the BOU's `E2` (BBPS → BOU) success (`000`) and marked the token `CONSUMED`, so the payment is final even if BBPS can't reach the COU. The biller marks the sale paid, issues the GST invoice and, if it holds vehicles until payment, releases the lane. It confirms the payment, not the settlement: the dealer is paid later through the BOU, in the BBPS settlement cycle. If it reaches the gateway before the trigger's answer, it counts as that answer (`ACCEPTED`).

### Request Schema

```json
{
  "creditId": "CRD-PP0163308812AB34CD56",
  "triggerId": "TRG-ST1-20261126-0992",
  "precheckRefId": "FAPC20261126000777",
  "bbpsTxnRefId": "PP0163308812AB34CD56",
  "amount": "1496.50",
  "paymentStatus": "SUCCESS",
  "approvalRefNum": "AP2611261253001",
  "paidAt": "2026-11-26T07:23:01.800Z",
  "fuel": {
    "stationCode": "IOCL-KA-001",
    "dispenserId": "DISP-01",
    "nozzleId": "NZ-01-MS"
  },
  "timestamp": "2026-11-26T07:23:02.100Z"
}
```

#### Request Data Elements

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `creditId` | String(64) | Yes | `CRD-` + BBPS `Txn/@txnReferenceId`; the same on every retry and for a repeated `E2` (BBPS → BOU) |
| `triggerId` | String(64) | Yes | Biller's sale ID from the trigger |
| `precheckRefId` | String(35) | Yes | The token issued at precheck |
| `bbpsTxnRefId` | String(64) | Yes | BBPS `Txn/@txnReferenceId`; used for complaints and settlement |
| `amount` | String (Decimal, 2 d.p.) | Yes | Amount paid in INR (2 decimal places); equals the trigger's `amount` |
| `paymentStatus` | String(16) | Yes | `SUCCESS` |
| `approvalRefNum` | String(100) | Yes | The BOU's approval reference from the `E2` (BBPS → BOU) response; printed on the invoice |
| `paidAt` | String (ISO 8601, UTC) | Yes | Timestamp when BBPS received the BOU's `E2` (BBPS → BOU) confirmation |
| `fuel.stationCode` | String(32) | Yes | Station (outlet) code |
| `fuel.dispenserId` | String(32) | Yes | Fuel dispenser identifier |
| `fuel.nozzleId` | String(32) | Yes | Fuel nozzle used |
| `timestamp` | String (ISO 8601, UTC) | Yes | Time of this webhook delivery attempt |

### Response Schema

```json
{
  "status": "CONFIRMED",
  "creditId": "CRD-PP0163308812AB34CD56",
  "invoiceNumber": "INV-2026-11-009912",
  "timestamp": "2026-11-26T07:23:02.350Z"
}
```

#### Response Data Elements

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `status` | String(16) | Yes | `CONFIRMED` |
| `creditId` | String(64) | Yes | Echoed |
| `invoiceNumber` | String(32) | Cond | If `CONFIRMED`: the station's GST invoice number; a repeat gets the same number |
| `timestamp` | String (ISO 8601, UTC) | Yes | Response time |

---

## API-BBPS-BOU-DECLINE: Trigger Response & Decline Forward

`POST {bouEndpoint}/fuel-autopay/1.0/trigger/response/{refId}` · BBPS → BOU · synchronous ACK (XML)

### Purpose

Sent once per token, when it becomes `DECLINED`. That only happens after an `ACCEPTED` trigger, never to an unused, expired or closed token. The BOU handles each decline notice once and sends the decline webhook (`API-BOU-BLR-FALLBACK`).

| Cause | `Result/@status` | `Result/@reason` |
| :--- | :--- | :--- |
| The COU declined the payment, or the BOU answered `E2` (BBPS → BOU) failure (`200`) | `DECLINED` | `PAYMENT_DECLINED` |
| `E2` (BBPS → BOU) not delivered, timed out, or malformed | `TIMEOUT` | `PAYMENT_TIMEOUT` |
| No payment within 180 s of `ACCEPTED` | `TIMEOUT` | `PAYMENT_TIMEOUT` |

### Request Schema

```xml
<bbps:FuelDeclineNotification xmlns:bbps="http://bbps.org/schema">
  <Head refId="R3WN8YKD5PXG1TQZ7CBM4AVL9HE63301252" msgId="Q1BG6XRM4YHT8NZK2WCV7DLP5AE63301253" origInst="BBCU" ts="2026-11-26T12:53:05+05:30" ver="1.0"/>
  <Result precheckRefId="FAPC20261126000777" status="DECLINED" reason="PAYMENT_DECLINED"/>
</bbps:FuelDeclineNotification>
```

#### Request Data Elements

| Element / Attribute | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `Head/@refId` | String(35) | Yes | The trigger's `Head/@refId` |
| `Head/@msgId` | String(35) | Yes | Fixed-length 35-char message ID; the same on every resend |
| `Head/@origInst` | String(4) | Yes | `BBCU`: BBPS sends this message |
| `Head/@ts` | String (ISO 8601, +05:30) | Yes | Request send timestamp with Indian offset |
| `Head/@ver` | String(4) | Yes | BBPS protocol version (`1.0`) |
| `Result/@precheckRefId` | String(35) | Yes | The token |
| `Result/@status` | String(16) | Yes | `DECLINED` or `TIMEOUT` (cause table above) |
| `Result/@reason` | String(32) | Yes | `PAYMENT_DECLINED` or `PAYMENT_TIMEOUT` (cause table above) |

### Response Schema

```xml
<bbps:Ack xmlns:bbps="http://bbps.org/schema">
  <Head refId="R3WN8YKD5PXG1TQZ7CBM4AVL9HE63301252" ts="2026-11-26T12:53:05+05:30" ver="1.0"/>
  <Result status="ACK" rspCd="0000"/>
</bbps:Ack>
```

#### Response Data Elements

| Element / Attribute | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `Head/@refId` | String(35) | Yes | Echoed `Head/@refId` from the request |
| `Head/@ts` | String (ISO 8601, +05:30) | Yes | Acknowledgement timestamp with Indian offset |
| `Head/@ver` | String(4) | Yes | BBPS protocol version (`1.0`) |
| `Result/@status` | String(16) | Yes | `ACK` |
| `Result/@rspCd` | String(4) | Yes | `0000`. Any answer other than HTTP 200 counts as a failed delivery and is retried |

---

## API-BOU-BLR-FALLBACK: Trigger Decline & Manual Fallback Notification

`POST {billerBaseUrl}/biller/webhook/fuel/trigger-decline` · BOU → Biller · webhook

### Purpose

Tells the biller that a sale with an `ACCEPTED` trigger won't be paid through Fuel AutoPay, so the attendant collects payment the normal way (cash, card, UPI QR). It follows `API-BBPS-BOU-DECLINE` and is never sent together with a payment credit for the same sale. If the vehicle has already left (the biller released it before the result), the sale stays unpaid per the configured settlement/risk model. The biller's follow-up isn't reported back.

### Request Schema

```json
{
  "notificationId": "NTF-20261126-00012",
  "triggerId": "TRG-ST1-20261126-0992",
  "precheckRefId": "FAPC20261126000777",
  "amount": "1496.50",
  "declineReason": "PAYMENT_DECLINED",
  "fallbackInstruction": "COLLECT_MANUAL_PAYMENT",
  "declinedAt": "2026-11-26T07:23:05.000Z",
  "fuel": {
    "stationCode": "IOCL-KA-001",
    "laneNumber": 1,
    "dispenserId": "DISP-01"
  },
  "timestamp": "2026-11-26T07:23:05.100Z"
}
```

#### Request Data Elements

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `notificationId` | String(64) | Yes | BOU's notice ID; the same on every retry |
| `triggerId` | String(64) | Yes | Biller's sale ID from the trigger |
| `precheckRefId` | String(35) | Yes | The token issued at precheck |
| `amount` | String (Decimal, 2 d.p.) | Yes | Unpaid amount in INR (2 decimal places): the trigger's `amount` |
| `declineReason` | String(32) | Yes | `PAYMENT_DECLINED` or `PAYMENT_TIMEOUT` (causes in `API-BBPS-BOU-DECLINE`) |
| `fallbackInstruction` | String(32) | Yes | `COLLECT_MANUAL_PAYMENT` |
| `declinedAt` | String (ISO 8601, UTC) | Yes | Timestamp when BBPS declared the payment failed |
| `fuel.stationCode` | String(32) | Yes | Station (outlet) code |
| `fuel.laneNumber` | Integer | Yes | Lane number from the precheck |
| `fuel.dispenserId` | String(32) | Yes | Fuel dispenser identifier |
| `timestamp` | String (ISO 8601, UTC) | Yes | Time of this webhook delivery attempt |

### Response Schema

```json
{
  "status": "ACKNOWLEDGED",
  "notificationId": "NTF-20261126-00012",
  "laneStatus": "MANUAL_PAYMENT_ACTIVE",
  "timestamp": "2026-11-26T07:23:05.220Z"
}
```

#### Response Data Elements

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `status` | String(16) | Yes | `ACKNOWLEDGED` |
| `notificationId` | String(64) | Yes | Echoed |
| `laneStatus` | String(32) | Cond | If `ACKNOWLEDGED`: `MANUAL_PAYMENT_ACTIVE` (the sale is switched to manual payment) |
| `timestamp` | String (ISO 8601, UTC) | Yes | Response time |

---

# Appendix

## Appendix A: Common Conventions

### Terms

| Term | Meaning |
| :--- | :--- |
| ANPR | Automatic Number Plate Recognition camera used to optionally capture the vehicle registration number |
| E1–E2 | Legs of the synchronous BBPS bill payment: E1 COU ↔ BBPS (`BillPaymentRequest` & final confirmation), E2 BBPS ↔ BOU (`BillPaymentRequest` forward & BOU verdict) |
| FASTag | RFID-based electronic toll/vehicle tag linked to the customer's payment account |
| MCC | Merchant Category Code (`5541` service station, `5542` automated fuel dispenser) |
| OMC | Oil Marketing Company (fuel retailer) |
| Token | `precheckRefId`: issued at precheck, one per sale attempt (Appendix B: Token Lifecycle) |

---

## Appendix B: Token Lifecycle

BBPS holds one token per sale attempt. Every change of state is a single conditional write, so each token has exactly one outcome. Final tokens are retained for audit and reconciliation.

| State | Meaning |
| :--- | :--- |
| `ISSUED` | Precheck passed; the token isn't used yet |
| `TRIGGERED` | Trigger accepted; the token is locked to this sale and the payment has been requested from the COU |
| `IN_PROGRESS` | The COU's payment arrived (`E1`: COU → BBPS) and was forwarded to the BOU (`E2`: BBPS → BOU) |
| `CONSUMED` | The BOU's `E2` (BBPS → BOU) success (`000`) was accepted; the payment is final |
| `DECLINED` | The payment failed; `API-BBPS-BOU-DECLINE` is sent |
| `CLOSED` | Closed without payment through Fuel AutoPay (`REJECTED`) |
| `EXPIRED` | No trigger before `expiresAt` |

| From | To | When |
| :--- | :--- | :--- |
| — | `ISSUED` | Precheck eligible |
| `ISSUED` | `TRIGGERED` | Trigger accepted |
| `ISSUED` | `CLOSED` (`REJECTED`) | BBPS rejects the trigger for mismatch (`TRG05`) |
| `ISSUED` | `EXPIRED` | No trigger before `expiresAt` |
| `TRIGGERED` | `IN_PROGRESS` | The COU's payment (`E1`: COU → BBPS) arrives |
| `TRIGGERED` | `DECLINED` | The COU declines, or no payment within 180 s of `ACCEPTED` |
| `IN_PROGRESS` | `CONSUMED` | `E2` (BBPS → BOU) success (`000`) accepted |
| `IN_PROGRESS` | `DECLINED` | `E2` (BBPS → BOU) can't be delivered, is malformed, or returns failure (`200`) (BBPS declines the payment to the COU) |

Rules:
* `CONSUMED`, `DECLINED`, `CLOSED` and `EXPIRED` are final. BBPS refuses a payment (`E1`: COU → BBPS) for a token that isn't `TRIGGERED`, and the COU then reverses any debit automatically.
* The 180 s payment deadline runs only while the token is `TRIGGERED`; it can't fire once the payment has arrived.
* One fill per token. A second sale needs a new precheck.
* An **active token** is one that is `ISSUED`, `TRIGGERED` or `IN_PROGRESS`. A precheck for a vehicle with an active token at another pump gets `ACTIVE_TOKEN` (`FA05`); at the same station, dispenser and lane, an unused (`ISSUED`) token is returned again.
