# IA - Monloc (Inbound) - Integration FMS 2.0 to FMS - VM (Vehicle Management) - (SW-0724)

## Table of Contents

* [Document Approval](#document-approval)
* [Overview](#overview)
* [Data Model](#data-model)
  * [Entity Relationship Diagram](#entity-relationship-diagram)
  * [Entity Detail](#entity-detail)
  * [Endpoint Name](#endpoint-name)
* [1. INTEGRATION FMS VM - FMS 2.0](#1-integration-fms-vm---fms-20)
  * [Process Inbound Skyward](#process-inbound-skyward)
  * [Interface Agreement](#interface-agreement)
* [2. INTEGRATION FMS VM - FMS 2.0 (New Updated)](#2-integration-fms-vm---fms-20-new-updated)
  * [Process Inbound Skyward (Updated)](#process-inbound-skyward-updated)
  * [Interface Agreement (Updated)](#interface-agreement-updated)

---

## Document Approval

| Date | Author By | JIRA | Description of Changes | Role | Approved By |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Jul 12, 2024 | Cinthya | `[SKW-1034]` Integrasi monloc dengan FMS - Jira (atlassian.net) | - | **Product Owner**<br>**Developer**<br>**Business**<br>**Architecture**<br>**QA** | Sepfira Reztika Sabrina<br>Firdaus Nanda<br>Pradanggapasti<br>Sintha Dwiferma *(Unlicensed)*<br>Rendra Rendy<br>Zakiy Farhan Fuad |

---

## Overview

| Attribute | Details |
| :--- | :--- |
| **Reference Docs** | `PRD-SW-Integrasi Skyward to FMS-Monitoring Location-072024-004` - AstraFMS TRIBES - Confluence (atlassian.net) |
| **Document Owner** | Cinthhya Wahyuning Limaran |
| **Document Status** | `ON PROGRESS` |
| **Security ID** | `CONFIDENTIAL` |

---

## Data Model

### Entity Relationship Diagram

*Design ERD*

### Entity Detail

**Database Name:** `skyward-user`

| Table Name | Column Name | Data Type | Length | Nullable | Keys |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `UserAlertNotification` | *Column name* | *Data type* | *Length* | *Nullable* | *PK/FK* |

### Endpoint Name

*(Refer to diagrams on Page 3: Transportation Solution – Vehicle Monitoring Concept & Sequence Diagram)*

---

## 1. INTEGRATION FMS VM - FMS 2.0

### Process Inbound Skyward

**Alur Konsep Vehicle Monitoring (SERA / AstraFMS):**
1. **TRAC to Go (Reservation)** memicu proses:
   * **Auto-dispatch Vehicle**
   * **Journey Plan**
   * **Driver Dispatch**
2. **Inspection** terhubung dengan **Vehicle Monitoring** untuk pengecekan:
   * `1. Current Location`
   * `2. Current Odometer`
3. Tahapan operasional monitoring:
   * **Journey Plan** $\rightarrow$ **Pool-out** (*Pool-out Monitoring*) $\rightarrow$ **Customer Location** (*Customer Pick and Drop Monitoring*) $\rightarrow$ **Pool-in** (*Pool-in Monitoring*) $\rightarrow$ kembali melaporkan ke **Vehicle Monitoring**.

---

### Interface Agreement

| Attribute | Details |
| :--- | :--- |
| **JIRA** | `[SKW-1034]` Integrasi monloc dengan FMS - Jira (atlassian.net) |
| **Description** | Integrasi monitoring location skyward dengan FMS |
| **Method** | `POST` |
| **Private** | - |
| **Swagger** | - |
| **Private URL** | - |
| **Public URL** | - |
| **Content-Type** | `application/json` |

#### Header

| Parameter | Description | Mandatory (M) / Optional (O) | Rules | Type |
| :--- | :--- | :--- | :--- | :--- |
| - | - | - | - | - |

#### Request Params (KIRIM DATA ORDER RENTAL TO SKYWARD)

| Parameter | Description | Mandatory (M) / Optional (O) | Default Value | Type | Max Length |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `vehicleNumber` | - | M | - | text | 20 |
| `licensePlate` | - | M | - | text | 20 |
| **Driver (`driver`)** | *array* | - | - | - | - |
| `driverId` | - | O | - | text | 20 |
| `driverCode` | - | O | - | text | 20 |
| `driverName` | - | O | - | text | 20 |
| **Order Information (`orderInformation`)** | *object* | - | - | - | - |
| `reservationNumber` | - | M | - | text | 100 |
| `bookingOrderNumber` | - | M | - | text | 100 |
| `pickupLocation` | - | M | - | text | 250 |
| `dropOffLocation` | - | M | - | text | 250 |
| `startRental` | - | M | - | datetime | - |
| `endRental` | - | M | - | datetime | - |
| `customer` | - | M | - | text | 100 |
| **Activities (`activities`)** | *array* | - | - | - | - |
| `sequence` | - | M | - | integer | - |
| `activity` | - | M | - | text | 100 |
| **Location (`location`)** | *object* | - | - | - | - |
| `latitude` | - | M | - | double | 10,5 |
| `longitude` | - | M | - | double | 10,5 |
| `radius` | - | M | - | integer | - |
| `time` | - | M | - | datetime | - |

#### Request Params (GET DATA CURRENT LOCATION)

| Parameter | Description | Mandatory (M) / Optional (O) | Default Value | Type | Max Length |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `vehicleNumber` | - | M | - | text | 20 |

#### Response

| Parameter | Description | Type |
| :--- | :--- | :--- |
| `vehicleNumber` | Vehicle number | String |
| `latitude` | Latitude | Float |
| `longitude` | Longitude | Float |
| `deviceTime` | Device time | String (ISO 8601) |
| `totalOdometer` | Total odometer | Integer |
| `fuelLevel` | Fuel level | Float |
| `licensePlate` | License plate | String |
| `speed` | Speed | Integer |
| `address` | Address | String |

#### HTTP Response Code

| Code | Description |
| :--- | :--- |
| `200` | Request accepted and return success |
| `400` | Invalid user input |
| `401` | Invalid access token / RBAC |
| `404` | Resource not found / URL invalid |
| `500` | Internal server error |

#### Sample Request Create Inbound

```json
{
  "vehicleNumber": "MKH748728334",
  "licensePlate": "B6739IKF",
  "driver": [
    {
      "driverCode": "00318292",
      "driverName": "TESTING251",
      "driverPhone": "62811111111",
      "driverEmail": "testing251@gmail.com",
      "driverSIMExpired": "2024-07-07 00:00:00",
      "contractDate": "2024-07-07 00:00:00",
      "typeSIM": "A",
      "isInternal": true,
      "nrp": "00318292"
    }
  ],
  "orderInformation": {
    "customerCode": "BCA",
    "reservationNumber": "2322302fh",
    "bookingOrderNumber": "bo-88888-2024",
    "pickupLocation": "POOL CONDET",
    "dropOffLocation": "POOL SUNTER",
    "startRental": "2024-07-07 10:00:00",
    "endRental": "2024-07-08 10:00:00",
    "customer": "Bank Central Asia",
    "customerOrderType": "B2B",
    "orderType": "WITH DRIVER"
  },
  "activities": [
    {
      "sequence": "1",
      "activity": "pool-out",
      "activityType": "out",
      "locationName": "testing 01",
      "locationCode": "TST01",
      "location": {
        "latitude": -6.34322,
        "longitude": 103.36363,
        "radius": "500"
      },
      "time": "2024-07-07 09:00:00"
    },
    {
      "sequence": "2",
      "activity": "pool-in",
      "activityType": "in",
      "locationName": "testing 02",
      "locationCode": "TST02",
      "location": {
        "latitude": -7.34322,
        "longitude": 100.36363,
        "radius": "500"
      },
      "time": "2024-07-08 10:00:00"
    }
  ]
}
```

#### Sample Request Updated Inbound

```json
{
  "vehicleNumber": "MNK123GFGRJI8382",
  "licensePlate": "L1234TES",
  "orderInformation": {
    "reservationNumber": "2322302fhg",
    "bookingOrderNumber": "bo-21123-2024",
    "endRental": "2024-07-08 10:00:00",
    "extendDuration": 12
  },
  "activities": [
    {
      "sequence": "1",
      "activity": "pool-out",
      "activityType": "out",
      "location": {
        "latitude": -6.34322,
        "longitude": 103.36363,
        "radius": "500"
      },
      "time": "2024-07-07 09:00:00",
      "isCompleted": 1
    },
    {
      "sequence": "2",
      "activity": "arrived",
      "activityType": "in",
      "location": {
        "latitude": -7.34322,
        "longitude": 100.36363,
        "radius": "500"
      },
      "time": "2024-07-08 10:00:00",
      "isCompleted": 1
    },
    {
      "sequence": "3",
      "activity": "dropoff",
      "activityType": "in",
      "location": {
        "latitude": -7.34322,
        "longitude": 100.36363,
        "radius": "500"
      },
      "time": "2024-07-08 10:00:00"
    },
    {
      "sequence": "4",
      "activity": "pool-in",
      "activityType": "in",
      "location": {
        "latitude": -7.34322,
        "longitude": 100.36363,
        "radius": "500"
      },
      "time": "2024-07-08 10:00:00"
    }
  ]
}
```

#### Payload Terbaru Create Order Inbound (Enhancement Penambahan Properti `flag`)

> Ada enhancement penambahan properti `flag` pada object pada array `activities`. Berikut ini payload terbaru untuk **Create Order Inbound**:

```json
{
  "vehicleNumber": "MKH748728334",
  "licensePlate": "B6739IKF",
  "driver": [
    {
      "driverCode": "00318292",
      "driverName": "TESTING251",
      "driverPhone": "62811111111",
      "driverEmail": "testing251@gmail.com",
      "driverSIMExpired": "2024-07-07 00:00:00",
      "contractDate": "2024-07-07 00:00:00",
      "typeSIM": "A",
      "isInternal": true,
      "nrp": "00318292"
    }
  ],
  "orderInformation": {
    "reservationNumber": "2322302fh",
    "bookingOrderNumber": "bo-88888-2024",
    "pickupLocation": "POOL CONDET",
    "dropOffLocation": "POOL SUNTER",
    "startRental": "2024-07-07 10:00:00",
    "endRental": "2024-07-08 10:00:00",
    "customer": "Bank Central Asia",
    "customerOrderType": "B2B",
    "customerCode": "BCA",
    "orderType": "WITH DRIVER"
  },
  "activities": [
    {
      "sequence": "1",
      "activity": "pool-out",
      "activityType": "out",
      "locationName": "testing 01",
      "locationCode": "TST01",
      "location": {
        "latitude": -6.34322,
        "longitude": 103.36363,
        "radius": "500"
      },
      "time": "2024-07-07 09:00:00",
      "flag": 1
    },
    {
      "sequence": "2",
      "activity": "pool-in",
      "activityType": "in",
      "locationName": "testing 02",
      "locationCode": "TST02",
      "location": {
        "latitude": -7.34322,
        "longitude": 100.36363,
        "radius": "500"
      },
      "time": "2024-07-08 10:00:00",
      "flag": 2
    }
  ]
}
```

#### Payload Update Activity Inbound

```json
{
  "time": "2024-11-07 10:00:00",
  "latitude": "-7.75032756",
  "longitude": "110.36348104"
}
```

#### Payload Update Status Order Inbound

```json
{
  "status": "Completed"
}
```

#### Sample Response

```json
{
  "vehicleNumber": "MNK123GFGRJI8382",
  "latitude": -6.013024,
  "longitude": 103.20303,
  "deviceTime": "2024-07-07T06:21:50+0000",
  "totalOdometer": 9000,
  "fuelLevel": 15.47388382,
  "licensePlate": "B123TES",
  "speed": 30,
  "address": "JL. MITRA SUNTER"
}
```

---

## 2. INTEGRATION FMS VM - FMS 2.0 (New Updated)

### Process Inbound Skyward (Updated)

**Pembaruan Alur Konsep Vehicle Monitoring (SERA / AstraFMS):**
* **TRAC to Go (Reservation):**
  * **Auto-dispatch Vehicle** (Initial) & **Manual Dispatch** (Update)
  * **Journey Plan** (Initial) $\rightarrow$ **Journey Plan A or B** (Initial) $\rightarrow$ **Pool-out** $\rightarrow$ **Customer Location** (*Estimate by distance*) $\rightarrow$ **Pool-in**
  * **Driver Dispatch** (Initial) & **Manual Dispatch** (Update)
* **Negatif Scenario:** Pengecekan *30 menit sebelum aktivitas pertama* ke **Vehicle Monitoring** (`1. Current Location`, `2. Current Odometer`).

---

### Interface Agreement (Updated)

| Attribute | Details |
| :--- | :--- |
| **JIRA** | `[SKW-1034]` Integrasi monloc dengan FMS - Jira (atlassian.net) |
| **Description** | Integrasi monitoring location skyward dengan FMS |
| **Method** | `POST` |
| **Private** | - |
| **Swagger** | - |
| **Private URL** | - |
| **Public URL** | - |
| **Content-Type** | `application/json` |

#### Header

| Parameter | Description | Mandatory (M) / Optional (O) | Rules | Type |
| :--- | :--- | :--- | :--- | :--- |
| - | - | - | - | - |

#### Request Params (KIRIM DATA ORDER RENTAL TO SKYWARD)

| Parameter | Description | Mandatory (M) / Optional (O) | Default Value | Type | Max Length |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `vehicleNumber` | - | M | - | text | 20 |
| `licensePlate` | - | M | - | text | 20 |
| **Driver (`driver`)** | *array* | - | - | - | - |
| `driverId` | - | O | - | text | 20 |
| `driverCode` | - | O | - | text | 20 |
| `driverName` | - | - | - | text | 20 |
| **Order Information (`orderInformation`)** | *object* | - | - | - | - |
| `reservationNumber` | - | M | - | text | 100 |
| `bookingOrderNumber` | - | M | - | text | 100 |
| `pickupLocation` | - | M | - | text | 250 |
| `dropOffLocation` | - | M | - | text | 250 |
| `startRental` | - | M | - | datetime | - |
| `endRental` | - | M | - | datetime | - |
| `customer` | - | M | - | text | 100 |
| **Activities (`activities`)** | *array* | - | - | - | - |
| `sequence` | - | M | - | integer | - |
| `activity` | - | M | - | text | 100 |
| **Location (`location`)** | *object* | - | - | - | - |
| `latitude` | - | M | - | double | 10,5 |
| `longitude` | - | M | - | double | 10,5 |
| `radius` | - | M | - | integer | - |
| `time` | - | M | - | datetime | - |

#### Request Params (GET DATA CURRENT LOCATION)

| Parameter | Description | Mandatory (M) / Optional (O) | Default Value | Type | Max Length |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `vehicleNumber` | - | M | - | text | 20 |

#### Response

| Parameter | Description | Type |
| :--- | :--- | :--- |
| `vehicleNumber` | Vehicle number | String |
| `latitude` | Latitude | Float |
| `longitude` | Longitude | Float |
| `deviceTime` | Device time | String (ISO 8601) |
| `totalOdometer` | Total odometer | Integer |
| `fuelLevel` | Fuel level | Float |
| `licensePlate` | License plate | String |
| `speed` | Speed | Integer |
| `address` | Address | String |

#### HTTP Response Code

| Code | Description |
| :--- | :--- |
| `200` | Request accepted and return success |
| `400` | Invalid user input |
| `401` | Invalid access token / RBAC |
| `404` | Resource not found / URL invalid |
| `500` | Internal server error |

#### Sample Request Create Inbound

```json
{
  "vehicleNumber": "MKH748728334",
  "licensePlate": "B6739IKF",
  "driver": [
    {
      "driverCode": "00318292",
      "driverName": "TESTING251",
      "driverPhone": "62811111111",
      "driverEmail": "testing251@gmail.com",
      "driverSIMExpired": "2024-07-07 00:00:00",
      "contractDate": "2024-07-07 00:00:00",
      "typeSIM": "A",
      "isInternal": true,
      "nrp": "00318292"
    }
  ],
  "orderInformation": {
    "reservationNumber": "2322302fh",
    "bookingOrderNumber": "bo-88888-2024",
    "pickupLocation": "POOL CONDET",
    "dropOffLocation": "POOL SUNTER",
    "startRental": "2024-07-07 10:00:00",
    "endRental": "2024-07-08 10:00:00",
    "customer": "Bank Central Asia",
    "customerOrderType": "B2B",
    "customerCode": "BCA",
    "orderType": "WITH DRIVER"
  },
  "activities": [
    {
      "sequence": "1",
      "activity": "pool-out",
      "activityType": "out",
      "locationName": "testing 01",
      "locationCode": "TST01",
      "location": {
        "latitude": -6.34322,
        "longitude": 103.36363,
        "radius": "500"
      },
      "time": "2024-07-07 09:00:00"
    },
    {
      "sequence": "2",
      "activity": "pool-in",
      "activityType": "in",
      "locationName": "testing 02",
      "locationCode": "TST02",
      "location": {
        "latitude": -7.34322,
        "longitude": 100.36363,
        "radius": "500"
      },
      "time": "2024-07-08 10:00:00"
    }
  ]
}
```

#### Sample Request Get Data Order Inbound

```json
{

}
```

#### Sample Response Get Data Order Inbound

```json
{

}
```

#### Sample Request Updated Inbound

```json
{
  "vehicleNumber": "MNK123GFGRJI8382",
  "licensePlate": "L1234TES",
  "isReservationCancel": "true",
  "orderInformation": {
    "reservationNumber": "2322302fhg",
    "bookingOrderNumber": "bo-21123-2024",
    "endRental": "2024-07-08 10:00:00",
    "extendDuration": 12
  },
  "activities": [
    {
      "sequence": "1",
      "activity": "pool-out",
      "activityType": "out",
      "location": {
        "latitude": -6.34322,
        "longitude": 103.36363,
        "radius": "500"
      },
      "time": "2024-07-07 09:00:00",
      "isCompleted": 1
    },
    {
      "sequence": "2",
      "activity": "arrived",
      "activityType": "in",
      "location": {
        "latitude": -7.34322,
        "longitude": 100.36363,
        "radius": "500"
      },
      "time": "2024-07-08 10:00:00",
      "isCompleted": 1
    },
    {
      "sequence": "3",
      "activity": "dropoff",
      "activityType": "in",
      "location": {
        "latitude": -7.34322,
        "longitude": 100.36363,
        "radius": "500"
      },
      "time": "2024-07-08 10:00:00"
    },
    {
      "sequence": "4",
      "activity": "pool-in",
      "activityType": "in",
      "location": {
        "latitude": -7.34322,
        "longitude": 100.36363,
        "radius": "500"
      },
      "time": "2024-07-08 10:00:00"
    }
  ]
}
```

#### Payload Terbaru Create Order Inbound (Enhancement Penambahan Properti `flag`)

> Ada enhancement penambahan properti `flag` pada object pada array `activities`. Berikut ini payload terbaru untuk **Create Order Inbound**:

```json
{
  "vehicleNumber": "MKH748728334",
  "licensePlate": "B6739IKF",
  "driver": [
    {
      "driverCode": "00318292",
      "driverName": "TESTING251",
      "driverPhone": "62811111111",
      "driverEmail": "testing251@gmail.com",
      "driverSIMExpired": "2024-07-07 00:00:00",
      "contractDate": "2024-07-07 00:00:00",
      "typeSIM": "A",
      "isInternal": true,
      "nrp": "00318292"
    }
  ],
  "orderInformation": {
    "reservationNumber": "2322302fh",
    "bookingOrderNumber": "bo-88888-2024",
    "pickupLocation": "POOL CONDET",
    "dropOffLocation": "POOL SUNTER",
    "startRental": "2024-07-07 10:00:00",
    "endRental": "2024-07-08 10:00:00",
    "customer": "Bank Central Asia",
    "customerOrderType": "B2B",
    "customerCode": "BCA",
    "orderType": "WITH DRIVER"
  },
  "activities": [
    {
      "sequence": "1",
      "activity": "pool-out",
      "activityType": "out",
      "locationName": "testing 01",
      "locationCode": "TST01",
      "location": {
        "latitude": -6.34322,
        "longitude": 103.36363,
        "radius": "500"
      },
      "time": "2024-07-07 09:00:00",
      "flag": 1
    },
    {
      "sequence": "2",
      "activity": "pool-in",
      "activityType": "in",
      "locationName": "testing 02",
      "locationCode": "TST02",
      "location": {
        "latitude": -7.34322,
        "longitude": 100.36363,
        "radius": "500"
      },
      "time": "2024-07-08 10:00:00",
      "flag": 2
    }
  ]
}
```

#### Payload Update Activity Inbound

```json
{
  "time": "2024-11-07 10:00:00",
  "latitude": "-7.75032756",
  "longitude": "110.36348104"
}
```

#### Payload Update Status Order Inbound

```json
{
  "status": "Completed"
}
```

#### Sample Response

```json
{
  "vehicleNumber": "MNK123GFGRJI8382",
  "latitude": -6.013024,
  "longitude": 103.20303,
  "deviceTime": "2024-07-07T06:21:50+0000",
  "totalOdometer": 9000,
  "fuelLevel": 15.47388382,
  "licensePlate": "B123TES",
  "speed": 30,
  "address": "JL. MITRA SUNTER"
}
```