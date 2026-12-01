# Fuel AutoPay API Specification: Biller Forecourt ↔ BOU ↔ BBPS

Fuel AutoPay enables automatic, cashless fuel payments at retail fuel stations using vehicle identification (FASTag RFID, with an ANPR camera that may optionally capture the vehicle registration number) linked to a customer's payment mandate. Four participants interact across three stages (**Stage 1 - Precheck and Presetting**, **Stage 2 - Fuel Dispensing**, and **Stage 3 - Payment**):

* **Biller Forecourt**: The fuel retailer's edge gateway and pump controller at the station.
* **BOU (Biller Operating Unit)**: Bridges the Biller Forecourt and BBPS.
* **BBPS (Bharat Bill Payment System)**: The central switch and Fuel AutoPay token registry.
* **COU (Customer Operating Unit)**: The customer-side payment provider that debits the customer.

## Summary of APIs

| Stage | API | Name |
| :--- | :--- | :--- |
| Stage 1 - Precheck and Presetting | `API-BLR-BOU-01` | Fuel Precheck Initiation |
| Stage 1 - Precheck and Presetting | `API-BOU-BBPS-01` | Vehicle Fuel Precheck Request |
| Stage 2 - Fuel Dispensing | `API-BLR-BOU-02` | Fuelling Completion & Payment Trigger |
| Stage 2 - Fuel Dispensing | `API-BOU-BBPS-02` | Fuel Payment Trigger Request |
| Stage 3 - Payment | `API-BBPS-BOU-02` (E2) | Inbound BillPaymentRequest Forward |
| Stage 3 - Payment | `API-BOU-BBPS-03` (E3) | BillPaymentResponse |
| Stage 3 - Payment | `API-BOU-BLR-01` | Payment Notification & Forecourt Release |
| Stage 3 - Payment | `API-BBPS-BOU-01` | Trigger Response & Decline Forward |
| Stage 3 - Payment | `API-BOU-BLR-02` | Trigger Decline & Manual Fallback Notification |

---

## End-to-End API Flow (Grouped by Stage)

> Note: Synchronous APIs (Stages 1–2) return the business result directly in the HTTP response. Asynchronous messages and webhooks (Stage 3) return a purple `[ACK]` receipt acknowledgement; for `E1`/`E2`, the actual business verdict follows separately in `E3`/`E4`.

```mermaid
sequenceDiagram
    autonumber
    participant BLR as Biller Forecourt
    participant BOU as BOU
    participant BBPS as BBPS / Central Registry
    participant COU as COU (Customer Operating Unit)

    rect rgb(235, 245, 255)
        Note over BLR,COU: Stage 1 - Precheck and Presetting
        Note over BLR: Vehicle arrives at lane, FASTag RFID captures fastagId (optional ANPR for reg. no.)
        BLR->>BOU: API-BLR-BOU-01: Fuel Precheck Initiation
        BOU->>BBPS: API-BOU-BBPS-01: Vehicle Fuel Precheck
        alt Path A (Happy Path) - Vehicle eligible
            BBPS-->>BOU: eligible + precheckRefId + limit + fuel.fuelType (0000)
            BOU-->>BLR: SUCCESS (precheckRefId + limit + fuel.fuelType)
            Note over BLR: Dispenser controller preset up to authorized limit & fuel.fuelType
        else Path B (Failure Path) - Not eligible or precheck error
            BBPS-->>BOU: NOT_ELIGIBLE (FA01-FA06) or timeout
            BOU-->>BLR: NOT_ELIGIBLE / ERROR (no preset, manual payment)
        end
    end

    rect rgb(240, 250, 240)
        Note over BLR,COU: Stage 2 - Fuel Dispensing
        Note over BLR: Vehicle confirmed at nozzle, fuels up to preset or ceiling
        BLR->>BOU: API-BLR-BOU-02: Fuelling Completion & Trigger (fuel.*, amountPaise)
        BOU->>BBPS: API-BOU-BBPS-02: Fuel Payment Trigger
        alt Path A (Happy Path) - Token valid and ACCEPTED
            BBPS-->>BOU: ACCEPTED (0000)
            BOU-->>BLR: ACCEPTED (payment started, not yet paid)
            BBPS->>COU: Request payment for locked token
        else Path B (Failure Path) - Token expired or invalid
            BBPS-->>BOU: REJECTED (e.g. TRG06 TOKEN_EXPIRED)
            BOU-->>BLR: REJECTED (collect payment manually)
        end
    end

    rect rgb(255, 248, 235)
        Note over BLR,COU: Stage 3 - Payment
        alt Path A (Happy Path) - Payment succeeds
            COU->>BBPS: E1: BillPaymentRequest (payment collected)
            BBPS-->>COU: [ACK] Transport Ack (E1 received, format valid)
            BBPS->>BOU: API-BBPS-BOU-02 (E2): BillPaymentRequest Forward
            BOU-->>BBPS: [ACK] Transport Ack (E2 received, format valid)
            BOU->>BBPS: API-BOU-BBPS-03 (E3): BillPaymentResponse (verdict: 000 Successful, amount verified)
            BBPS-->>BOU: [ACK] Transport Ack (E3 received), token CONSUMED
            BBPS->>COU: E4: BillPaymentResponse Forward (final verdict + approvalRefNum)
            BOU->>BLR: API-BOU-BLR-01: Payment Notification (sale is paid)
            Note over BLR: Payment received notification in POS machine
            BLR-->>BOU: [ACK] CONFIRMED (invoiceNumber)
        else Path B (Failure Path) - Payment declined, failed or timed out
            COU-->>BBPS: Payment declined / timeout
            BBPS->>BOU: API-BBPS-BOU-01: Decline (DECLINED / TIMEOUT), token DECLINED
            BOU-->>BBPS: [ACK] ACK (0000)
            BOU->>BLR: API-BOU-BLR-02: Trigger Decline & Manual Fallback
            BLR-->>BOU: [ACK] ACKNOWLEDGED (MANUAL_PAYMENT_ACTIVE)
        end
    end
```

---

# Stage 1 - Precheck and Presetting

Vehicle arrives at the forecourt lane; the FASTag RFID reader captures the vehicle's `fastagId` (where exactly one tag is read in the lane's zone), and an ANPR camera may optionally capture the vehicle registration number.

## API-BLR-BOU-01: Fuel Precheck Initiation

`POST /bou/api/v1/fuel/precheck` · Biller → BOU · synchronous, signed

### Purpose

Sent when a vehicle's tag is read for a specific pump (at the pump, or when the vehicle joins that pump's queue), before the nozzle is authorised. The BOU verifies the device, asks BBPS (`API-BOU-BBPS-01`) and answers with the token and how to set the pump.

### Request Schema

```json
{
  "requestId": "REQ-ST1-20261126-00101",
  "stationCode": "IOCL-KA-001",
  "laneNumber": 1,
  "deviceId": "DEV-IOCL-KA-001-01",
  "fastagId": "34161FA82032D6980000A001",
  "fuel": {
    "dispenserId": "DISP-01"
  },
  "timestamp": "2026-11-26T07:15:30.120Z",
  "signature": "<64 hex characters>"
}
```

#### Request Data Elements

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `requestId` | String(64) | Yes | Precheck ID, unique within the station; repeated unchanged on a resend |
| `stationCode` | String(32) | Yes | Station (outlet) code |
| `laneNumber` | Integer | Yes | Lane of the pump the vehicle is at or queued for; the token is bound to station, dispenser and lane |
| `deviceId` | String(32) | Yes | Device registered with the BOU at device onboarding |
| `fastagId` | String(24) | Yes | FASTag ID (EPC): 24 hex characters, upper case |
| `fuel.dispenserId` | String(32) | Yes | Fuel dispenser identifier |
| `timestamp` | String (ISO 8601, UTC) | Yes | Time of this send or attempt |
| `signature` | String(64) | Yes | Hex HMAC-SHA256 device signature |

### Response Schema

*Success path (`SUCCESS`):*

```json
{
  "responseCode": "SUCCESS",
  "eligible": true,
  "precheckRefId": "FAPC20261126000777",
  "availableLimitPaise": 150000,
  "fuel": {
    "fillType": "AMOUNT",
    "fuelType": "PETROL"
  },
  "validitySeconds": 180,
  "expiresAt": "2026-11-26T07:18:31.450Z",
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
| `precheckRefId` | String(64) | Cond | If eligible. The token issued by BBPS (opaque to the biller), sent back in the trigger |
| `availableLimitPaise` | Integer | Cond | If eligible. The most the pump may dispense (in paise): the preset for `AMOUNT`, the ceiling for `FULL_TANK` (rule in `API-BOU-BBPS-01`) |
| `fuel.fillType` | String(16) | Cond | If eligible. `AMOUNT`: preset the pump to `availableLimitPaise`. `FULL_TANK`: fill until the tank is full, stopping at `availableLimitPaise` if it is reached first |
| `fuel.fuelType` | String(8) | Cond | If eligible. The registered fuel family (`PETROL` or `DIESEL`); the pump opens only this family's nozzles, and the grade (e.g. XP95) is chosen at the pump |
| `validitySeconds` | Integer | Cond | If eligible. Token life in seconds; the trigger must arrive within it. The pump's start timeout is separate |
| `expiresAt` | String (ISO 8601, UTC) | Cond | If eligible. The same deadline as an absolute time, set by BBPS |
| `declineReason` | String(32) | Cond | If `NOT_ELIGIBLE`: `NOT_REGISTERED`, `REGISTRATION_PAUSED`, `LIMIT_EXHAUSTED`, `BILLER_NOT_ELIGIBLE`, `ACTIVE_TOKEN`, `PAYMENT_UNAVAILABLE` or `SYSTEM_TIMEOUT` (see `API-BOU-BBPS-01`) |
| `errorCode` | String(16) | Cond | If `ERROR`: `ERR_BLR_001`, `ERR_BLR_002`, `ERR_BLR_004`–`ERR_BLR_008` (Appendix B: Error Catalogue) |
| `errorMessage` | String(128) | Cond | If `ERROR`: human-readable error description |
| `timestamp` | String (ISO 8601, UTC) | Yes | Response time |

---

## API-BOU-BBPS-01: Vehicle Fuel Precheck Request

`POST /bbps/fuel-autopay/1.0/precheck/{refId}` · BOU → BBPS · synchronous

### Purpose

The BOU verifies the device signature itself (it isn't forwarded) and passes the pump's `stationCode`, `laneNumber`, `fastagId` and `fuel.dispenserId` unchanged. BBPS checks the registration and the biller (MCC `5541`/`5542`), works out `availableLimitPaise`, and issues a token (`ISSUED`) bound to the station, dispenser and lane.

* **`availableLimitPaise`**: for `fuel.fillType = AMOUNT`, the lowest of the customer's configured fill amount, the hard cap and the amount available under the configured customer payment model (see Open Items); the pump is preset to it. For `fuel.fillType = FULL_TANK`, the lowest of the hard cap and the amount available; the pump stops there if the tank isn't full first.
* **Hard cap**: the most any single fill can cost: `1000000` paise (₹10,000) by default, configurable up to `1500000` paise (₹15,000).
* **No answer within 180 s**: the BOU answers the pump `SYSTEM_TIMEOUT`, and keeps resending in the background with the same `head.refId`.
* Active-token rule (`FA05`): see Appendix C: Token Lifecycle. Downstream payment-availability timeout (`FA06`): 180 s.

### Request Schema

```json
{
  "head": {
    "refId": "K7QX2MVA9RTLB4ZC8NWE1HYS5DG63301245",
    "msgId": "M4TZ8QKX1VNB6RWD9LYC3HGA7PE63301245",
    "origInst": "OU12",
    "ts": "2026-11-26T12:45:30+05:30",
    "ver": "1.0"
  },
  "billerId": "IOCL00000NAT01",
  "stationCode": "IOCL-KA-001",
  "laneNumber": 1,
  "fastagId": "34161FA82032D6980000A001",
  "fuel": {
    "dispenserId": "DISP-01"
  }
}
```

#### Request Data Elements

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `head.refId` | String(35) | Yes | Fixed-length 35-char reference ID generated by the sender; unchanged on resends |
| `head.msgId` | String(35) | Yes | Fixed-length 35-char message ID; the same on every resend |
| `head.origInst` | String(4) | Yes | BBPS-allocated code of the institution sending the message (the BOU) |
| `head.ts` | String (ISO 8601, +05:30) | Yes | Request send timestamp with Indian offset |
| `head.ver` | String(4) | Yes | BBPS protocol version (`1.0`) |
| `billerId` | String(14) | Yes | BBPS-allocated biller ID, fixed length 14: short name (9), coverage (3), number (2) |
| `stationCode` | String(32) | Yes | Station (outlet) code |
| `laneNumber` | Integer | Yes | Pump lane number |
| `fastagId` | String(24) | Yes | FASTag ID (EPC): 24 hex characters, upper case |
| `fuel.dispenserId` | String(32) | Yes | Fuel dispenser identifier |

### Response Schema

*Success path (`eligible: true`):*

```json
{
  "head": {
    "refId": "K7QX2MVA9RTLB4ZC8NWE1HYS5DG63301245",
    "ts": "2026-11-26T12:45:30+05:30",
    "ver": "1.0"
  },
  "eligible": true,
  "precheckRefId": "FAPC20261126000777",
  "availableLimitPaise": 150000,
  "fuel": {
    "fillType": "AMOUNT",
    "fuelType": "PETROL"
  },
  "validitySeconds": 180,
  "expiresAt": "2026-11-26T12:48:30+05:30",
  "rspCd": "0000"
}
```

*Failure path (`eligible: false`):*

```json
{
  "head": {
    "refId": "K7QX2MVA9RTLB4ZC8NWE1HYS5DG63301245",
    "ts": "2026-11-26T12:45:30+05:30",
    "ver": "1.0"
  },
  "eligible": false,
  "declineReason": "ACTIVE_TOKEN",
  "rspCd": "FA05"
}
```

#### Response Data Elements

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `head.refId` | String(35) | Yes | Echoed `head.refId` from the request |
| `head.ts` | String (ISO 8601, +05:30) | Yes | Response timestamp with Indian offset |
| `head.ver` | String(4) | Yes | BBPS protocol version (`1.0`) |
| `eligible` | Boolean | Yes | Eligibility verdict |
| `precheckRefId` | String(35) | Cond | If eligible. Token created in the registry (`ISSUED`) |
| `availableLimitPaise` | Integer | Cond | If eligible. Maximum authorized amount in paise |
| `fuel.fillType` | String(16) | Cond | If eligible. `AMOUNT` or `FULL_TANK` |
| `fuel.fuelType` | String(8) | Cond | If eligible. Registered fuel family (`PETROL` or `DIESEL`) |
| `validitySeconds` | Integer | Cond | If eligible. Token life in seconds, counted from this response (e.g. `180`) |
| `expiresAt` | String (ISO 8601, +05:30) | Cond | If eligible. The same deadline as an absolute time |
| `declineReason` | String(32) | Cond | If not eligible (see Precheck Decline Codes below) |
| `rspCd` | String(5) | Yes | `0000`, or `FA01`–`FA06` (see Precheck Decline Codes below) |

#### Precheck Decline Codes (`FA01`–`FA06`)

| `rspCd` | `declineReason` | Meaning |
| :--- | :--- | :--- |
| `FA01` | `NOT_REGISTERED` | Vehicle not registered |
| `FA02` | `REGISTRATION_PAUSED` | Registration paused or suspended |
| `FA03` | `LIMIT_EXHAUSTED` | Less than `10000` paise (the ₹100 minimum fill) available |
| `FA04` | `BILLER_NOT_ELIGIBLE` | Biller not eligible (MCC mismatch) |
| `FA05` | `ACTIVE_TOKEN` | The vehicle has an active token at another pump |
| `FA06` | `PAYMENT_UNAVAILABLE` | The customer's COU didn't answer within 180 s |

`SYSTEM_TIMEOUT` is the BOU's own `declineReason` to the pump (`API-BLR-BOU-01`) when BBPS doesn't answer in time; BBPS never returns it.

---

# Stage 2 - Fuel Dispensing

## API-BLR-BOU-02: Fuelling Completion & Payment Trigger

`POST /bou/api/v1/fuel/trigger` · Biller → BOU · synchronous, signed

### Purpose

Sent at nozzle hang-up for every fill that dispensed fuel (0 ml hang-ups do not trigger a payment). A preset is only a ceiling: the customer pays for what was dispensed.

| Fill | `fuel.fillType` | Pump preset | `amountPaise` |
| :--- | :--- | :--- | :--- |
| Recurring fixed amount (e.g. ₹300) | `AMOUNT` | `30000` | Actual, up to `30000` (less if the tank fills first or the customer stops early) |
| Single-visit fixed amount (e.g. ₹500) | `AMOUNT` | `50000` | Actual, up to `50000` |
| Single-visit full tank | `FULL_TANK` | Ceiling `availableLimitPaise` (e.g. `500000`) | Actual, up to the ceiling (less when the tank fills first) |

The BOU forwards these values to BBPS unchanged (`API-BOU-BBPS-02`).

### Request Schema

```json
{
  "triggerId": "TRG-ST1-20261126-0992",
  "precheckRefId": "FAPC20261126000777",
  "stationCode": "IOCL-KA-001",
  "laneNumber": 1,
  "deviceId": "DEV-IOCL-KA-001-01",
  "amountPaise": 149650,
  "startedAt": "2026-11-26T07:18:10.000Z",
  "completedAt": "2026-11-26T07:22:45.000Z",
  "fuel": {
    "dispenserId": "DISP-01",
    "nozzleId": "NZ-01-MS",
    "fuelType": "PETROL",
    "volumeMl": 14600,
    "unitPricePaisePerL": 10250,
    "startTotalizerMl": 104500000,
    "endTotalizerMl": 104514600
  },
  "timestamp": "2026-11-26T07:22:45.300Z",
  "signature": "<64 hex characters>"
}
```

#### Request Data Elements

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `triggerId` | String(64) | Yes | Biller's sale ID, unique within the station; the same on every resend |
| `precheckRefId` | String(64) | Yes | The token issued at precheck |
| `stationCode` | String(32) | Yes | Station (outlet) code |
| `laneNumber` | Integer | Yes | Lane the fuel was delivered to |
| `deviceId` | String(32) | Yes | Device registered with the BOU at device onboarding |
| `amountPaise` | Integer | Yes | Sale amount in paise; more than 0 |
| `startedAt` | String (ISO 8601, UTC) | Yes | Timestamp when nozzle was lifted (flow started) |
| `completedAt` | String (ISO 8601, UTC) | Yes | Timestamp when nozzle was hung up |
| `fuel.dispenserId` | String(32) | Yes | Fuel dispenser identifier |
| `fuel.nozzleId` | String(32) | Yes | Fuel nozzle used |
| `fuel.fuelType` | String(8) | Yes | Family dispensed (`PETROL` or `DIESEL`). The outlet maps its grades to the family (e.g. `MS` and `XP95` are `PETROL`, `HSD` is `DIESEL`) |
| `fuel.volumeMl` | Integer | Yes | Dispensed volume in millilitres |
| `fuel.unitPricePaisePerL` | Integer | Yes | Pump price in paise per litre |
| `fuel.startTotalizerMl` | Long | Yes | Nozzle totalizer reading before the fill (mL) |
| `fuel.endTotalizerMl` | Long | Yes | Nozzle totalizer reading after the fill (mL) |
| `timestamp` | String (ISO 8601, UTC) | Yes | Time of this send or attempt |
| `signature` | String(64) | Yes | Hex HMAC-SHA256 device signature |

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
  "rejectReason": "TOKEN_EXPIRED",
  "timestamp": "2026-11-26T07:22:45.900Z"
}
```

#### Response Data Elements

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `statusCode` | String(16) | Yes | `ACCEPTED` (payment started, not yet paid), `REJECTED` (token closed; collect payment the normal way while the vehicle is still at the pump) or `ERROR` (outcome unknown; resend) |
| `triggerId` | String(64) | Yes | Echoed, so the gateway can clear its outbox |
| `triggerRefId` | String(64) | Cond | If `ACCEPTED` or `REJECTED`: the `head.refId` the BOU sent to BBPS |
| `precheckRefId` | String(64) | Cond | If `ACCEPTED` or `REJECTED`: echoed |
| `rejectReason` | String(32) | Cond | If `REJECTED`: `TOKEN_NOT_FOUND`, `TOKEN_EXPIRED` or `TOKEN_CLOSED` (Appendix B: Error Catalogue) |
| `errorCode` | String(16) | Cond | If `ERROR`: `ERR_BLR_002`, `ERR_BLR_004`–`ERR_BLR_009`, `ERR_BLR_011` (Appendix B: Error Catalogue) |
| `errorMessage` | String(128) | Cond | If `ERROR`: human-readable error description |
| `timestamp` | String (ISO 8601, UTC) | Yes | Response time |

---

## API-BOU-BBPS-02: Fuel Payment Trigger Request

`POST /bbps/fuel-autopay/1.0/trigger/{refId}` · BOU → BBPS · synchronous

### Purpose

The BOU passes the pump's `triggerId`, `stationCode`, `laneNumber`, `amountPaise`, `fuel.dispenserId`, `fuel.fuelType`, `fuel.volumeMl` and `fuel.unitPricePaisePerL` unchanged. BBPS checks in this order and stops at the first failure:

1. `TRG01`: the token exists.
2. `TRG06`: it hasn't expired.
3. `TRG07`: it hasn't been closed.
4. `TRG04`: it isn't already used by another sale.
5. `TRG02`: biller, station, dispenser and lane match the precheck.

When all checks pass, BBPS locks the token (`TRIGGERED`), answers `ACCEPTED` as soon as the lock is saved, then requests the payment from the COU under the configured customer payment model (see Open Items). Code meanings and token effects: Appendix B: Error Catalogue.

### Request Schema

```json
{
  "head": {
    "refId": "R3WN8YKD5PXG1TQZ7CBM4AVL9HE63301252",
    "msgId": "H2LX7WPB5KTD9QNV3MRZ8CYA1GF63301252",
    "origInst": "OU12",
    "ts": "2026-11-26T12:52:45+05:30",
    "ver": "1.0"
  },
  "precheckRefId": "FAPC20261126000777",
  "triggerId": "TRG-ST1-20261126-0992",
  "billerId": "IOCL00000NAT01",
  "stationCode": "IOCL-KA-001",
  "laneNumber": 1,
  "amountPaise": 149650,
  "fuel": {
    "dispenserId": "DISP-01",
    "fuelType": "PETROL",
    "volumeMl": 14600,
    "unitPricePaisePerL": 10250
  }
}
```

#### Request Data Elements

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `head.refId` | String(35) | Yes | Fixed-length 35-char reference ID generated by the sender; unchanged on resends |
| `head.msgId` | String(35) | Yes | Fixed-length 35-char message ID; the same on every resend |
| `head.origInst` | String(4) | Yes | BBPS-allocated code of the institution sending the message (the BOU) |
| `head.ts` | String (ISO 8601, +05:30) | Yes | Request send timestamp with Indian offset |
| `head.ver` | String(4) | Yes | BBPS protocol version (`1.0`) |
| `precheckRefId` | String(35) | Yes | The token issued at precheck |
| `triggerId` | String(64) | Yes | Biller's sale ID, unique within the station |
| `billerId` | String(14) | Yes | BBPS-allocated biller ID, fixed length 14: short name (9), coverage (3), number (2) |
| `stationCode` | String(32) | Yes | Station (outlet) code |
| `laneNumber` | Integer | Yes | Pump lane number |
| `amountPaise` | Integer | Yes | Sale amount in paise |
| `fuel.dispenserId` | String(32) | Yes | Fuel dispenser identifier |
| `fuel.fuelType` | String(8) | Yes | Fuel family dispensed (`PETROL` or `DIESEL`) |
| `fuel.volumeMl` | Integer | Yes | Dispensed volume in millilitres |
| `fuel.unitPricePaisePerL` | Integer | Yes | Pump price in paise per litre |

### Response Schema

*Success path (`ACCEPTED`):*

```json
{
  "head": {
    "refId": "R3WN8YKD5PXG1TQZ7CBM4AVL9HE63301252",
    "ts": "2026-11-26T12:52:45+05:30",
    "ver": "1.0"
  },
  "status": "ACCEPTED",
  "rspCd": "0000"
}
```

*Failure path (`REJECTED`):*

```json
{
  "head": {
    "refId": "R3WN8YKD5PXG1TQZ7CBM4AVL9HE63301252",
    "ts": "2026-11-26T12:52:45+05:30",
    "ver": "1.0"
  },
  "status": "REJECTED",
  "rspCd": "TRG02"
}
```

#### Response Data Elements

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `head.refId` | String(35) | Yes | Echoed `head.refId` from the request |
| `head.ts` | String (ISO 8601, +05:30) | Yes | Response timestamp with Indian offset |
| `head.ver` | String(4) | Yes | BBPS protocol version (`1.0`) |
| `status` | String(16) | Yes | `ACCEPTED` or `REJECTED` |
| `rspCd` | String(5) | Yes | `0000`, or `TRG01`, `TRG02`, `TRG04`, `TRG06`, `TRG07` (Appendix B: Error Catalogue) |

---

# Stage 3 - Payment

## API-BBPS-BOU-02 (E2): Inbound BillPaymentRequest Forward

`POST {bouEndpoint}/bbps/BillPaymentRequest/1.0/urn:referenceId:{refId}` · BBPS → BOU · BBPS message, acknowledged at once

### Purpose

After the COU collects the payment under the configured customer payment model (see Open Items), it sends the BillPaymentRequest (E1). BBPS accepts it only for a `TRIGGERED` token, moves the token to `IN_PROGRESS` and forwards it here. The BOU answers E3 failure (`200`) if the amount differs from the trigger's `amountPaise`, if the token isn't a sale the BOU accepted, if the sale is already declined or closed, or if it is already paid by a different payment (another `refId`). If E2 can't be delivered or acknowledged, BBPS declines the payment (see Appendix C: Token Lifecycle and Appendix B: Error Catalogue).

### Request Schema

```json
{
  "head": {
    "refId": "D6HB1ZTC9MWQ4XLR8PKE2GNY7VA63301253",
    "origInst": "BBCU",
    "ts": "2026-11-26T12:53:00+05:30",
    "ver": "1.0"
  },
  "txn": {
    "txnReferenceId": "PP0163308812AB34CD56",
    "msgId": "V8NC3QYT6ZKM1BXR5WDH9LPA4GE63301253",
    "type": "FORWARD TYPE REQUEST"
  },
  "billDetails": {
    "biller": { "id": "IOCL00000NAT01" },
    "customerParams": [
      { "name": "FASTAG_ID", "value": "34161FA82032D6980000A001" },
      { "name": "PRECHECK_REF_ID", "value": "FAPC20261126000777" }
    ]
  },
  "amount": {
    "amt": {
      "amount": 149650,
      "custConvFee": 0,
      "currency": "356"
    }
  },
  "paymentMethod": {
    "paymentMode": "AutoPay",
    "autoPay": "Yes",
    "quickPay": "Yes",
    "splitPay": "No"
  }
}
```

#### Request Data Elements

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `head.refId` | String(35) | Yes | Fixed-length 35-char reference ID generated by the COU; unchanged end to end |
| `head.origInst` | String(4) | Yes | `BBCU`, since BBPS forwards the message. The COU is the first 4 characters of `txn.txnReferenceId` |
| `head.ts` | String (ISO 8601, +05:30) | Yes | Request send timestamp with Indian offset |
| `head.ver` | String(4) | Yes | BBPS protocol version (`1.0`) |
| `txn.txnReferenceId` | String(20) | Yes | BBPS transaction reference, fixed length 20: originating OU ID (4), Julian date (4), random characters (12) |
| `txn.msgId` | String(35) | Yes | Fixed-length 35-char message ID created by the COU; the same in E2 and E3 and on every resend |
| `txn.type` | String(50) | Yes | `FORWARD TYPE REQUEST` |
| `billDetails.biller.id` | String(14) | Yes | BBPS-allocated ID of the fuel biller |
| `billDetails.customerParams` | Array | Yes | `FASTAG_ID` and `PRECHECK_REF_ID` |
| `amount.amt.amount` | Integer | Yes | Payment amount in paise; must equal the trigger's `amountPaise` |
| `amount.amt.custConvFee` | Integer | Yes | Customer convenience fee (`0`) |
| `amount.amt.currency` | String(3) | Yes | ISO 4217 numeric currency code (`356` for INR) |
| `paymentMethod.paymentMode` | String(50) | Yes | A BBPS payment mode; determined by the configured customer payment model (see Open Items) |
| `paymentMethod.autoPay` | String(3) | Cond | `Yes` (payment made automatically). The BOU doesn't reject an E2 without it |
| `paymentMethod.paymentFlowIdentification` | String | Cond | Determined by the configured customer payment model (see Open Items). The BOU doesn't reject an E2 without it |
| `paymentMethod.payerAccountType` | String | Cond | Determined by the configured customer payment model (see Open Items). The BOU doesn't reject an E2 without it |
| `paymentMethod.quickPay` | String(3) | Yes | `Yes` |
| `paymentMethod.splitPay` | String(3) | Yes | `No` |

### Response Schema

BBPS acknowledgement (see Appendix A: Common Conventions).

```json
{
  "api": "PAYMENT_REQUEST",
  "refId": "D6HB1ZTC9MWQ4XLR8PKE2GNY7VA63301253",
  "msgId": "V8NC3QYT6ZKM1BXR5WDH9LPA4GE63301253",
  "rspCd": "Successful",
  "ts": "2026-11-26T12:53:01+05:30"
}
```

#### Response Data Elements

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `api` | String(50) | Yes | Message being acknowledged: `PAYMENT_REQUEST` |
| `refId` | String(35) | Yes | Echoed `head.refId` from the request |
| `msgId` | String(35) | Yes | Echoed `txn.msgId` from the request |
| `ts` | String (ISO 8601, +05:30) | Yes | Acknowledgement timestamp with Indian offset |
| `rspCd` | String(50) | Yes | BBPS acknowledgement code: `Successful`, `VALIDATION_ERR` or `DUPLICATE_REQ` |
| `errorMessages` | Array | Cond | Included on `VALIDATION_ERR`: list of `{ errorCd, errorDtl }` |

---

## API-BOU-BBPS-03 (E3): BillPaymentResponse

`POST /bbps/BillPaymentResponse/1.0/urn:referenceId:{refId}` · BOU → BBPS · BBPS message, acknowledged at once

### Purpose

The BOU's answer to E2. It is sent before the payment credit (`API-BOU-BLR-01`) and within BBPS's response timeout for the biller.

| `reason.responseCode` | When | Effect |
| :--- | :--- | :--- |
| `000` (success) | E2 passes the BOU's checks | BBPS marks the token `CONSUMED`, updates the amount available and forwards the response to the COU (E4). The payment is final (`supportDeemed` = `Yes`, so an accepted success cannot be reversed); the BOU then sends the payment credit |
| `200` (failure) | E2 fails the BOU's checks; never because the forecourt refuses | BBPS declines the payment (Appendix C: Token Lifecycle); a token that is already `CONSUMED` stays `CONSUMED`. `approvalRefNum` carries BBPS's default `AB123456` |

A late (`BOU003`) or malformed (`BOU002`) E3 also ends in a decline, and the BOU sends no payment credit.

### Request Schema

```json
{
  "head": {
    "refId": "D6HB1ZTC9MWQ4XLR8PKE2GNY7VA63301253",
    "origInst": "OU12",
    "ts": "2026-11-26T12:53:01+05:30",
    "ver": "1.0"
  },
  "reason": {
    "approvalRefNum": "AP2611261253001",
    "responseCode": "000",
    "responseReason": "Successful"
  },
  "txn": {
    "txnReferenceId": "PP0163308812AB34CD56",
    "msgId": "V8NC3QYT6ZKM1BXR5WDH9LPA4GE63301253",
    "type": "FORWARD TYPE RESPONSE"
  },
  "billerResponse": {
    "amount": 149650
  }
}
```

#### Request Data Elements

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `head.refId` | String(35) | Yes | E2's `head.refId`, unchanged |
| `head.origInst` | String(4) | Yes | BBPS-allocated code of the institution sending the message (the BOU) |
| `head.ts` | String (ISO 8601, +05:30) | Yes | Request send timestamp with Indian offset |
| `head.ver` | String(4) | Yes | BBPS protocol version (`1.0`) |
| `reason.approvalRefNum` | String(100) | Yes | BOU's approval reference, 4 to 100 characters; sent to the biller in the payment credit (`AB123456` on failure) |
| `reason.responseCode` | String(3) | Yes | `000` (success) or `200` (failure) |
| `reason.responseReason` | String(50) | Yes | `Successful` or `Failure` |
| `reason.complianceRespCd` | String(6) | Cond | On failure. Values to be decided (see Open Items) |
| `reason.complianceReason` | String(100) | Cond | On failure: `Amount differs from the trigger`, `Not an accepted sale`, `Sale declined or closed` or `Sale already paid` |
| `txn.txnReferenceId` | String(20) | Yes | BBPS transaction reference from E2 |
| `txn.msgId` | String(35) | Yes | Fixed-length 35-char message ID created by the COU; the same in E2 and E3 and on every resend |
| `txn.type` | String(50) | Yes | `FORWARD TYPE RESPONSE`, for success and failure |
| `billerResponse.amount` | Integer | Yes | Amount in paise; equals the E2 amount. Sent on success and failure |

### Response Schema

BBPS acknowledgement (see Appendix A: Common Conventions).

```json
{
  "api": "PAYMENT_RESPONSE",
  "refId": "D6HB1ZTC9MWQ4XLR8PKE2GNY7VA63301253",
  "msgId": "V8NC3QYT6ZKM1BXR5WDH9LPA4GE63301253",
  "rspCd": "Successful",
  "ts": "2026-11-26T12:53:01+05:30"
}
```

#### Response Data Elements

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `api` | String(50) | Yes | Message being acknowledged: `PAYMENT_RESPONSE` |
| `refId` | String(35) | Yes | Echoed `head.refId` from the request |
| `msgId` | String(35) | Yes | Echoed `txn.msgId` from the request |
| `ts` | String (ISO 8601, +05:30) | Yes | Acknowledgement timestamp with Indian offset |
| `rspCd` | String(50) | Yes | BBPS acknowledgement code: `Successful`, `VALIDATION_ERR` or `DUPLICATE_REQ` |
| `errorMessages` | Array | Cond | Included on `VALIDATION_ERR`: list of `{ errorCd, errorDtl }` |

---

## API-BOU-BLR-01: Payment Notification & Forecourt Release

`POST {billerBaseUrl}/biller/webhook/fuel/payment-credit` · BOU → Biller · HTTPS JSON webhook (signed via `X-BOU-Signature` HMAC-SHA256)

### Purpose

Tells the biller the sale is paid. It is sent only after BBPS has accepted the BOU's E3 success (`000`), so the payment is final even if BBPS can't reach the COU. The biller marks the sale paid, issues the GST invoice and, if it holds vehicles until payment, releases the lane. It confirms the payment, not the settlement: the dealer is paid later through the BOU, in the BBPS settlement cycle. If it reaches the gateway before the trigger's answer, it counts as that answer (`ACCEPTED`).

### Request Schema

```json
{
  "creditId": "CRD-PP0163308812AB34CD56",
  "triggerId": "TRG-ST1-20261126-0992",
  "precheckRefId": "FAPC20261126000777",
  "stationCode": "IOCL-KA-001",
  "bbpsTxnRefId": "PP0163308812AB34CD56",
  "amountPaise": 149650,
  "paymentStatus": "SUCCESS",
  "approvalRefNum": "AP2611261253001",
  "paidAt": "2026-11-26T07:23:01.800Z",
  "fuel": {
    "dispenserId": "DISP-01",
    "nozzleId": "NZ-01-MS"
  },
  "timestamp": "2026-11-26T07:23:02.100Z"
}
```

#### Request Data Elements

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `creditId` | String(64) | Yes | `CRD-` + the BBPS `txnReferenceId`; the same on every retry and for a repeated E2 |
| `triggerId` | String(64) | Yes | Biller's sale ID from the trigger |
| `precheckRefId` | String(64) | Yes | The token issued at precheck |
| `stationCode` | String(32) | Yes | Station (outlet) code |
| `bbpsTxnRefId` | String(64) | Yes | BBPS `txnReferenceId`; used for complaints and settlement |
| `amountPaise` | Integer | Yes | Amount paid in paise; equals the trigger's `amountPaise` |
| `paymentStatus` | String(16) | Yes | `SUCCESS` |
| `approvalRefNum` | String(100) | Yes | The BOU's approval reference from E3; printed on the invoice |
| `paidAt` | String (ISO 8601, UTC) | Yes | Timestamp when BBPS accepted the BOU's E3 |
| `fuel.dispenserId` | String(32) | Yes | Fuel dispenser identifier |
| `fuel.nozzleId` | String(32) | Yes | Fuel nozzle used |
| `timestamp` | String (ISO 8601, UTC) | Yes | Time of this webhook delivery attempt |

### Response Schema

*Success path (`CONFIRMED`):*

```json
{
  "status": "CONFIRMED",
  "creditId": "CRD-PP0163308812AB34CD56",
  "invoiceNumber": "INV-2026-11-009912",
  "timestamp": "2026-11-26T07:23:02.350Z"
}
```

*Failure path (`ERROR`):*

```json
{
  "status": "ERROR",
  "creditId": "CRD-PP0163308812AB34CD56",
  "errorCode": "UNKNOWN_SALE",
  "errorMessage": "No sale for this triggerId",
  "timestamp": "2026-11-26T07:23:02.350Z"
}
```

#### Response Data Elements

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `status` | String(16) | Yes | `CONFIRMED` or `ERROR` |
| `creditId` | String(64) | Yes | Echoed |
| `invoiceNumber` | String(32) | Cond | If `CONFIRMED`: the station's GST invoice number; a repeat gets the same number |
| `errorCode` | String(32) | Cond | If `ERROR`: `UNKNOWN_SALE`, `AMOUNT_DIFFERS` or `BAD_SIGNATURE` (Appendix B: Error Catalogue) |
| `errorMessage` | String(128) | Cond | If `ERROR`: human-readable error description |
| `timestamp` | String (ISO 8601, UTC) | Yes | Response time |

---

## API-BBPS-BOU-01: Trigger Response & Decline Forward

`POST {bouEndpoint}/fuel-autopay/1.0/trigger/response/{refId}` · BBPS → BOU · acknowledged at once

### Purpose

Sent once per token, when it becomes `DECLINED`. That only happens after an `ACCEPTED` trigger, never to an unused, expired or closed token. The BOU handles each decline notice once and sends the decline webhook (`API-BOU-BLR-02`).

| Cause | `status` | `reason` |
| :--- | :--- | :--- |
| The COU declined the payment, or the BOU answered E3 failure (`200`) | `DECLINED` | `PAYMENT_DECLINED` |
| E2 not delivered, or E3 late or malformed | `TIMEOUT` | `PAYMENT_TIMEOUT` |
| No payment within 180 s of `ACCEPTED` | `TIMEOUT` | `PAYMENT_TIMEOUT` |

### Request Schema

```json
{
  "head": {
    "refId": "R3WN8YKD5PXG1TQZ7CBM4AVL9HE63301252",
    "msgId": "Q1BG6XRM4YHT8NZK2WCV7DLP5AE63301253",
    "origInst": "BBCU",
    "ts": "2026-11-26T12:53:05+05:30",
    "ver": "1.0"
  },
  "precheckRefId": "FAPC20261126000777",
  "status": "DECLINED",
  "reason": "PAYMENT_DECLINED"
}
```

#### Request Data Elements

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `head.refId` | String(35) | Yes | The trigger's `head.refId` |
| `head.msgId` | String(35) | Yes | Fixed-length 35-char message ID; the same on every resend |
| `head.origInst` | String(4) | Yes | `BBCU`: BBPS sends this message |
| `head.ts` | String (ISO 8601, +05:30) | Yes | Request send timestamp with Indian offset |
| `head.ver` | String(4) | Yes | BBPS protocol version (`1.0`) |
| `precheckRefId` | String(35) | Yes | The token |
| `status` | String(16) | Yes | `DECLINED` or `TIMEOUT` (cause table above) |
| `reason` | String(32) | Yes | `PAYMENT_DECLINED` or `PAYMENT_TIMEOUT` (cause table above) |

### Response Schema

```json
{
  "head": {
    "refId": "R3WN8YKD5PXG1TQZ7CBM4AVL9HE63301252",
    "ts": "2026-11-26T12:53:05+05:30",
    "ver": "1.0"
  },
  "status": "ACK",
  "rspCd": "0000"
}
```

#### Response Data Elements

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `head.refId` | String(35) | Yes | Echoed `head.refId` from the request |
| `head.ts` | String (ISO 8601, +05:30) | Yes | Acknowledgement timestamp with Indian offset |
| `head.ver` | String(4) | Yes | BBPS protocol version (`1.0`) |
| `status` | String(16) | Yes | `ACK` |
| `rspCd` | String(4) | Yes | `0000`. Any answer other than HTTP 200 counts as a failed delivery and is retried |

---

## API-BOU-BLR-02: Trigger Decline & Manual Fallback Notification

`POST {billerBaseUrl}/biller/webhook/fuel/trigger-decline` · BOU → Biller · HTTPS JSON webhook (signed via `X-BOU-Signature` HMAC-SHA256)

### Purpose

Tells the biller that a sale with an `ACCEPTED` trigger won't be paid through Fuel AutoPay, so the attendant collects payment the normal way (cash, card, UPI QR). It follows `API-BBPS-BOU-01` and is never sent together with a payment credit for the same sale. If the vehicle has already left (the biller released it before the result), the sale stays unpaid (see Open Items). The biller's follow-up isn't reported back.

### Request Schema

```json
{
  "notificationId": "NTF-20261126-00012",
  "triggerId": "TRG-ST1-20261126-0992",
  "precheckRefId": "FAPC20261126000777",
  "stationCode": "IOCL-KA-001",
  "laneNumber": 1,
  "amountPaise": 149650,
  "declineReason": "PAYMENT_DECLINED",
  "fallbackInstruction": "COLLECT_MANUAL_PAYMENT",
  "declinedAt": "2026-11-26T07:23:05.000Z",
  "fuel": {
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
| `precheckRefId` | String(64) | Yes | The token issued at precheck |
| `stationCode` | String(32) | Yes | Station (outlet) code |
| `laneNumber` | Integer | Yes | Lane number from the precheck |
| `amountPaise` | Integer | Yes | Unpaid amount in paise: the trigger's `amountPaise` |
| `declineReason` | String(32) | Yes | `PAYMENT_DECLINED` or `PAYMENT_TIMEOUT` (causes in `API-BBPS-BOU-01`) |
| `fallbackInstruction` | String(32) | Yes | `COLLECT_MANUAL_PAYMENT` |
| `declinedAt` | String (ISO 8601, UTC) | Yes | Timestamp when BBPS declared the payment failed |
| `fuel.dispenserId` | String(32) | Yes | Fuel dispenser identifier |
| `timestamp` | String (ISO 8601, UTC) | Yes | Time of this webhook delivery attempt |

### Response Schema

*Success path (`ACKNOWLEDGED`):*

```json
{
  "status": "ACKNOWLEDGED",
  "notificationId": "NTF-20261126-00012",
  "laneStatus": "MANUAL_PAYMENT_ACTIVE",
  "timestamp": "2026-11-26T07:23:05.220Z"
}
```

*Failure path (`ERROR`):*

```json
{
  "status": "ERROR",
  "notificationId": "NTF-20261126-00012",
  "errorCode": "UNKNOWN_SALE",
  "errorMessage": "No sale for this triggerId",
  "timestamp": "2026-11-26T07:23:05.220Z"
}
```

#### Response Data Elements

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `status` | String(16) | Yes | `ACKNOWLEDGED` or `ERROR` |
| `notificationId` | String(64) | Yes | Echoed |
| `laneStatus` | String(32) | Cond | If `ACKNOWLEDGED`: `MANUAL_PAYMENT_ACTIVE` (the sale is switched to manual payment) |
| `errorCode` | String(32) | Cond | If `ERROR`: `UNKNOWN_SALE` or `BAD_SIGNATURE` (Appendix B: Error Catalogue) |
| `errorMessage` | String(128) | Cond | If `ERROR`: human-readable error description |
| `timestamp` | String (ISO 8601, UTC) | Yes | Response time |

---

## Open Items

| Item | What is open |
| :--- | :--- |
| Payment model (D1) | Customer payment model: what the precheck checks, how the COU collects the payment, `paymentMode`, `paymentFlowIdentification` and `payerAccountType` in E2, and who carries the loss when a payment fails after the vehicle has left |
| Reader placement and vehicle confirmation at the nozzle | How billers confirm the vehicle at the nozzle with their readers needs more thought |
| FASTag changes hands or is copied | A car sold with its tag, or a copied tag, is charged to the registered customer. A registration-side control is needed (for example a tag status check with NETC) |
| Failure codes (`complianceRespCd`) | `reason.complianceRespCd` values for a failed E3 (`200`) are to be finalized with BBPS (the `complianceReason` texts may adjust with them) |
| `billerResponse` in a failed E3 | Confirm with BBPS whether `billerResponse` is required on a failed E3 (`200`) |

---

# Appendix

## Appendix A: Common Conventions

### Terms

| Term | Meaning |
| :--- | :--- |
| ANPR | Automatic Number Plate Recognition camera used to optionally capture the vehicle registration number |
| E1–E4 | Legs of a standard BBPS bill payment: E1 COU → BBPS, E2 BBPS → BOU, E3 BOU → BBPS, E4 BBPS → COU |
| FASTag | RFID-based electronic toll/vehicle tag linked to the customer's payment account |
| MCC | Merchant Category Code (`5541` service station, `5542` automated fuel dispenser) |
| OMC | Oil Marketing Company (fuel retailer) |
| Token | `precheckRefId`: issued at precheck, one per sale attempt (Appendix C: Token Lifecycle) |

### BOU ↔ BBPS messages

Every request carries this `head`; every response carries `head.refId` (matching the request), `head.ts` and `head.ver`, plus the API's result fields and `rspCd` (Appendix B: Error Catalogue). E2 and E3 carry `msgId` in `txn`, and their acknowledgement has no `head`.

| Field | Type | Rule |
| :--- | :--- | :--- |
| `head.refId` | String(35) | Fixed length 35: 27 random letters and digits, Julian date (`YDDD`) and time (`HHMM`) when the transaction started, as in the BBPS API Specifications v14.1. Generated by the sender (by the COU for E2 and E3); the same on every resend |
| `head.msgId` | String(35) | Fixed length 35, built like `head.refId`. Created by the sender of the request and the same on every resend. In E2 and E3 it is `txn.msgId`, created by the COU and the same in both |
| `head.origInst` | String(4) | BBPS-allocated code of the institution sending the message: 2 letters and 2 digits; `BBCU` when BBPS sends it. `OU12` in the samples stands in for the BOU's code |
| `head.ts` | String (ISO 8601) | Send time with the Indian offset (`+05:30`) |
| `head.ver` | String(4) | Protocol version, `1.0` |

E2 and E3 are standard BBPS messages, shown in JSON for readability. Only the fields Fuel AutoPay uses are shown; the full message follows the BBPS API Specifications v14.1. Their acknowledgement is BBPS's Ack, with `rspCd` (String(50)) `Successful`, `VALIDATION_ERR` (a negative acknowledgement, with error codes) or `DUPLICATE_REQ`:

```json
{
  "api": "PAYMENT_REQUEST",
  "refId": "D6HB1ZTC9MWQ4XLR8PKE2GNY7VA63301253",
  "msgId": "V8NC3QYT6ZKM1BXR5WDH9LPA4GE63301253",
  "rspCd": "VALIDATION_ERR",
  "ts": "2026-11-26T12:53:01+05:30",
  "errorMessages": [
    { "errorCd": "CPR001", "errorDtl": "CustomerParams mandatory" }
  ]
}
```

### Units and time

* Amounts are integer paise, volumes integer millilitres and prices paise per litre on both interfaces, held and calculated as 64-bit integers. The BOU passes them through unchanged.
* Fuel billers charge no customer convenience fee (`custConvFee` = 0).
* Biller-side timestamps are UTC (ISO 8601). Pump devices, the BOU and BBPS keep time with NTP.

---

## Appendix B: Error Catalogue

### Biller ↔ BOU (`ERR_BLR_*`)

| Code | HTTP | Meaning | Used by |
| :--- | :--- | :--- | :--- |
| `ERR_BLR_001` | 400 | Invalid FASTag ID format | Precheck |
| `ERR_BLR_002` | 403 | Station suspended or inactive | Precheck, trigger |
| `ERR_BLR_004` | 401 | Unknown device | Precheck, trigger |
| `ERR_BLR_005` | 403 | Device not registered for this station, dispenser or lane | Precheck, trigger |
| `ERR_BLR_006` | 400 | Timestamp outside the allowed window | Precheck, trigger |
| `ERR_BLR_007` | 401 | Signature check failed | Precheck, trigger |
| `ERR_BLR_008` | 400 | Malformed request or missing field | All |
| `ERR_BLR_009` | 504 | BBPS didn't answer in time; the outcome is unknown, resend | Trigger |
| `ERR_BLR_011` | 409 | Token already used by another sale; don't collect until resolved | Trigger |

### Biller answers to BOU webhooks

| Code | Meaning | BOU action |
| :--- | :--- | :--- |
| `UNKNOWN_SALE` | The biller has no sale for this `triggerId` | Payment credit: retry later, then the exception queue |
| `AMOUNT_DIFFERS` | The amount doesn't match the biller's sale (payment credit only) | Exception queue for manual review; the payment is final |
| `BAD_SIGNATURE` | The `X-BOU-Signature` check failed | Payment credit: exception queue for manual review |

Unanswered or failed decline webhooks are retried.

### Trigger: BBPS code → what the pump sees

| BBPS `rspCd` | Meaning | `statusCode` | `rejectReason` / `errorCode` | Token afterwards |
| :--- | :--- | :--- | :--- | :--- |
| `0000` | Token locked to this sale; payment requested from the COU | `ACCEPTED` | — | `TRIGGERED` |
| `TRG01` | Token not found | `REJECTED` | `TOKEN_NOT_FOUND` | — |
| `TRG02` | Biller, station, dispenser or lane differs from the precheck | `REJECTED` | `WRONG_DISPENSER` | `CLOSED` (`REJECTED`) |
| `TRG04` | Token already used by another sale (a different `triggerId`): locked, in progress or paid | `ERROR` | `ERR_BLR_011` | Unchanged |
| `TRG06` | Trigger arrived after `expiresAt` | `REJECTED` | `TOKEN_EXPIRED` | `EXPIRED` |
| `TRG07` | Token already closed | `REJECTED` | `TOKEN_CLOSED` | `CLOSED` |

### Other BOU ↔ BBPS codes

| Codes | Where | Meaning |
| :--- | :--- | :--- |
| `0000` | `API-BOU-BBPS-01`, `-02` and the `API-BBPS-BOU-01` acknowledgement | Success |
| `Successful`, `VALIDATION_ERR`, `DUPLICATE_REQ` | E2 and E3 acknowledgements | BBPS acknowledgement codes |
| `BOU001`, `BOU002`, `BOU003`, `BOU006`, `BOU007`, `BOU008` | E2 and E3 | BBPS compliance codes: BBPS couldn't complete the payment with the BOU (E2 not delivered or not acknowledged; E3 late or malformed). The payment is declined and `API-BBPS-BOU-01` is sent |

---

## Appendix C: Token Lifecycle

BBPS holds one token per sale attempt. Every change of state is a single conditional write, so each token has exactly one outcome. Final tokens are retained for audit and reconciliation.

| State | Meaning |
| :--- | :--- |
| `ISSUED` | Precheck passed; the token isn't used yet |
| `TRIGGERED` | Trigger accepted; the token is locked to this sale and the payment has been requested from the COU |
| `IN_PROGRESS` | The COU's payment arrived (E1) and was forwarded to the BOU (E2) |
| `CONSUMED` | The BOU's E3 success (`000`) was accepted; the payment is final |
| `DECLINED` | The payment failed; `API-BBPS-BOU-01` is sent |
| `CLOSED` | Closed without payment through Fuel AutoPay (`REJECTED`) |
| `EXPIRED` | No trigger before `expiresAt` |

| From | To | When |
| :--- | :--- | :--- |
| — | `ISSUED` | Precheck eligible |
| `ISSUED` | `TRIGGERED` | Trigger accepted |
| `ISSUED` | `CLOSED` (`REJECTED`) | BBPS rejects the trigger (`TRG02`) |
| `ISSUED` | `EXPIRED` | No trigger before `expiresAt` |
| `TRIGGERED` | `IN_PROGRESS` | The COU's payment (E1) arrives |
| `TRIGGERED` | `DECLINED` | The COU declines, or no payment within 180 s of `ACCEPTED` |
| `IN_PROGRESS` | `CONSUMED` | E3 success (`000`) accepted |
| `IN_PROGRESS` | `DECLINED` | E2 can't be delivered, or E3 is late, malformed or failure (`200`) (BBPS declines the payment to the COU) |

Rules:
* `CONSUMED`, `DECLINED`, `CLOSED` and `EXPIRED` are final. BBPS refuses a payment (E1) for a token that isn't `TRIGGERED`, and the COU then reverses any debit automatically.
* The 180 s payment deadline runs only while the token is `TRIGGERED`; it can't fire once the payment has arrived.
* One fill per token. A second sale needs a new precheck.
* An **active token** is one that is `ISSUED`, `TRIGGERED` or `IN_PROGRESS`. A precheck for a vehicle with an active token at another pump gets `ACTIVE_TOKEN` (`FA05`); at the same station, dispenser and lane, an unused (`ISSUED`) token is returned again.
