# API DOCUMENTATION: ACV ACCOUNT

**Organization:** IBID - Member of ASTRA  
**Version:** 0.1  

## Document History

| Date | Name | Version | Summary of Changes |
| :--- | :--- | :--- | :--- |
| 30/11/2022 | Ika Fitriyanti | 1.0 | Initial Draft |

---

## Table of Contents
1. [Introduction](#1-introduction)
2. [API MENU](#2-api-menu)
3. [API ACL](#3-api-acl)
4. [API ROLE](#4-api-role)
5. [API CUSTOMER](#5-api-customer)
6. [API COMPANY](#6-api-company)
7. [API USER](#7-api-user)

---

## 1. Introduction

### 1.1. Intended Audience
The intended audience for this document is as follows:
* Development Team
* Testing Team

---

## 2. API MENU

### 2.1. GET Menu List

#### 2.1.1. Specification
| Field | Value |
| :--- | :--- |
| **URL** | `https://acv-svc-account.acv.astra.co.id` |
| **Endpoint** | `v3/menus?` |
| **Description** | - |
| **Transport Protocol** | HTTP(S) |
| **Method** | `GET` |

#### 2.1.2. Request & Response

**Request Headers**
| Header Field Name | Acceptable Value |
| :--- | :--- |
| `Authorization` | `Bearer {token}` |
| `Content-Type` | `Application/json` |

**Request Parameters**
| Element Name | Data Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| `Page` | Integer | Y | - |
| `per_page` | Integer | Y | - |
| `order-by` | String | Y | - |
| `Search` | String | N | - |

**Sample Request**
`-`

**Response Body Success Example**
```json
{
    "data": [],
    "page": {
        "total": 5,
        "from": 0,
        "to": 0,
        "per_page": 12,
        "total_page": 1,
        "current_page": 2,
        "last_page": 1
    },
    "code": 200,
    "status": "OK"
}
```

#### 2.1.3. Status Code
| HTTP Code | Description |
| :--- | :--- |
| 200 | OK |

---

### 2.2. POST Menu Store

#### 2.2.1. Specification
| Field | Value |
| :--- | :--- |
| **URL** | `https://acv-svc-account.acv.astra.co.id` |
| **Endpoint** | `/v3/menus` |
| **Description** | - |
| **Transport Protocol** | HTTP(S) |
| **Method** | `POST` |

#### 2.2.2. Request & Response

**Request Headers**
| Header Field Name | Acceptable Value |
| :--- | :--- |
| `Authorization` | `Bearer {token}` |
| `Content-Type` | `Application/json` |

**Request Body**
| Element Name | Data Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| `parent_id` | Integer | Y | - |
| `menu` | String | Y | - |
| `url` | String | Y | - |
| `icon` | String | Y | - |
| `order` | Integer | Y | - |
| `level` | Integer | Y | - |
| `is_active` | Integer | Y | - |

**Sample Request**
```json
{
    "parent_id": 3,
    "menu": "menu",
    "url": "url_menu",
    "icon": "fa fa-string",
    "order": 3,
    "level": 1,
    "is_active": 1
}
```

**Response Body Success Example**
```json
{
    "data": {},
    "code": 201,
    "status": "CREATED"
}
```

**Response Body Error Example**
```json
{
    "code": 422,
    "status": "VALIDATION_ERRORS",
    "errors": {
        "menu": [
            "The menu field is required."
        ],
        "url": [
            "The url field is required."
        ],
        "order": [
            "The order field is required."
        ],
        "level": [
            "The level field is required."
        ],
        "is_active": [
            "The is active field is required."
        ],
        "icon": [
            "The icon field is required."
        ]
    }
}
```

#### 2.2.3. Status Code
| HTTP Code | Description |
| :--- | :--- |
| 201 | Created |
| 422 | Unprocessable Entity |

---

### 2.3. GET Menu Show by ID

#### 2.3.1. Specification
| Field | Value |
| :--- | :--- |
| **URL** | `https://acv-svc-account-qa.acv.astra.co.id` |
| **Endpoint** | `v3/menu/32` |
| **Description** | - |
| **Transport Protocol** | HTTP(S) |
| **Method** | `GET` |

#### 2.3.2. Request & Response

**Request Headers**
| Header Field Name | Acceptable Value |
| :--- | :--- |
| `Authorization` | `Bearer {token}` |
| `Content-Type` | `Application/json` |

**Request Body**
`-`

**Sample Request**
`-`

**Response Body Success Example**
```json
{
    "data": {
        "id": 32,
        "url": "url_menu",
        "is_active": 1,
        "icon": "fa fa-string",
        "menu": "menu yey",
        "parent": {},
        "order": 3,
        "level": 1,
        "created_at": "2021-12-15 07:38:51",
        "updated_at": "2022-12-06 14:43:56"
    },
    "code": 200,
    "status": "OK"
}
```

#### 2.3.3. Status Code
| HTTP Code | Description |
| :--- | :--- |
| 200 | OK |

---

### 2.4. PUT Menu Update by ID

#### 2.4.1. Specification
| Field | Value |
| :--- | :--- |
| **URL** | `https://acv-svc-account.acv.astra.co.id` |
| **Endpoint** | `v3/menu/132` |
| **Description** | - |
| **Transport Protocol** | HTTP(S) |
| **Method** | `PUT` |

#### 2.4.2. Request & Response

**Request Headers**
| Header Field Name | Acceptable Value |
| :--- | :--- |
| `Authorization` | `Bearer {token}` |
| `Content-Type` | `Application/json` |

**Request Body**
| Element Name | Data Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| `parent_id` | Integer | Y | - |
| `Menu` | String | Y | - |
| `url` | String | Y | - |
| `Icon` | String | Y | - |
| `Order` | Integer | Y | - |
| `Level` | Integer | Y | - |
| `is_activty` | Integer | Y | - |

**Sample Request**
```json
{
    "parent_id": 3,
    "menu": "menu",
    "url": "url_menu",
    "icon": "fa fa-string",
    "order": 3,
    "level": 1,
    "is_active": 1
}
```

**Response Body Success Example**
`-`

#### 2.4.3. Status Code
| HTTP Code | Description |
| :--- | :--- |
| 204 | No Content |
| 422 | Unprocessable Entity |

---

### 2.5. DEL Menu Delete by ID

#### 2.5.1. Specification
| Field | Value |
| :--- | :--- |
| **URL** | `https://acv-svc-account.acv.astra.co.id` |
| **Endpoint** | `v3/menu/131` |
| **Description** | - |
| **Transport Protocol** | HTTP(S) |
| **Method** | `DEL` |

#### 2.5.2. Request & Response

**Request Headers**
| Header Field Name | Acceptable Value |
| :--- | :--- |
| `Authorization` | `Bearer {token}` |
| `Content-Type` | `Application/json` |

**Request Body**
`-`

**Sample Request**
`--`

**Response Body Success Example**
`-`

**Response Body Error Example**
```json
{
    "code": 404,
    "status": "NOT_FOUND",
    "errors": {
        "message": "Data Not Found",
        "trace": ""
    }
}
```

#### 2.5.3. Status Code
| HTTP Code | Description |
| :--- | :--- |
| 204 | No Content |
| 404 | Not Found |

---

## 3. API ACL

### 3.1. GET ACL List

#### 3.1.1. Specification
| Field | Value |
| :--- | :--- |
| **URL** | `https://acv-svc-account.acv.astra.co.id` |
| **Endpoint** | `v3/acls?role_id=1&page=2&per_page=&order_by=&search=d` |
| **Description** | - |
| **Transport Protocol** | HTTP(S) |
| **Method** | `GET` |

#### 3.1.2. Request & Response

**Request Headers**
| Header Field Name | Acceptable Value |
| :--- | :--- |
| `Authorization` | `Bearer {token}` |
| `Content-Type` | `Application/json` |

**Request Parameters**
| Element Name | Data Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| `role_id` | Integer | Y | - |
| `Page` | Integer | Y | - |
| `per_page` | Integer | Y | - |
| `order_by` | String | N | - |
| `Search` | String | N | - |

**Response Body Success Example**
```json
{
    "data": [
        {
            "id": 70,
            "icon": "fa fa-string",
            "menu": "menu yey",
            "level": 1,
            "access_create": 0,
            "access_read": 1,
            "access_update": 0,
            "access_delete": 0,
            "access_etc": 1,
            "created_at": "2021-12-15 07:38:52",
            "updated_at": "2022-10-28 03:41:28"
        },
        {
            "id": 1407,
            "icon": "fa fa-string",
            "menu": "menu",
            "level": 1,
            "access_create": 1,
            "access_read": 1,
            "access_update": 1,
            "access_delete": 1,
            "access_etc": 1,
            "created_at": "",
            "updated_at": ""
        },
        {
            "id": 1420,
            "icon": "fa fa-string",
            "menu": "menu",
            "level": 1,
            "access_create": 1,
            "access_read": 1,
            "access_update": 1,
            "access_delete": 1,
            "access_etc": 1,
            "created_at": "",
            "updated_at": ""
        },
        {
            "id": 1141,
            "icon": "fa fa-comments",
            "menu": "Order Management",
            "level": 1,
            "access_create": 1,
            "access_read": 1,
            "access_update": 1,
            "access_delete": 1,
            "access_etc": 1,
            "created_at": "",
            "updated_at": ""
        },
        {
            "id": 1111,
            "icon": "fa fa-percent",
            "menu": "Pricing ACV 1",
            "level": 1,
            "access_create": 1,
            "access_read": 1,
            "access_update": 1,
            "access_delete": 1,
            "access_etc": 1,
            "created_at": "",
            "updated_at": ""
        },
        {
            "id": 118,
            "icon": "fa fa-usd",
            "menu": "Pricing ACV Pro",
            "level": 1,
            "access_create": 1,
            "access_read": 1,
            "access_update": 1,
            "access_delete": 1,
            "access_etc": 1,
            "created_at": "2021-12-20 14:57:15",
            "updated_at": "2021-12-20 14:57:15"
        },
        {
            "id": 142,
            "icon": "fa fa-users",
            "menu": "Users",
            "level": 1,
            "access_create": 1,
            "access_read": 1,
            "access_update": 1,
            "access_delete": 1,
            "access_etc": 1,
            "created_at": "",
            "updated_at": ""
        },
        {
            "id": 126,
            "icon": "#",
            "menu": "Company",
            "level": 2,
            "access_create": 1,
            "access_read": 1,
            "access_update": 1,
            "access_delete": 1,
            "access_etc": 1,
            "created_at": "2021-12-20 15:07:03",
            "updated_at": "2022-01-21 02:57:40"
        },
        {
            "id": 134,
            "icon": "#",
            "menu": "B2B",
            "level": 2,
            "access_create": 1,
            "access_read": 1,
            "access_update": 1,
            "access_delete": 1,
            "access_etc": 1,
            "created_at": "2021-12-20 23:46:31",
            "updated_at": "2022-03-14 15:01:18"
        },
        {
            "id": 122,
            "icon": "#",
            "menu": "Customer",
            "level": 2,
            "access_create": 1,
            "access_read": 1,
            "access_update": 1,
            "access_delete": 1,
            "access_etc": 1,
            "created_at": "2021-12-20 15:02:51",
            "updated_at": "2021-12-20 15:02:51"
        },
        {
            "id": 214,
            "icon": "fa fa-comments",
            "menu": "Customer Feedback",
            "level": 1,
            "access_create": 1,
            "access_read": 1,
            "access_update": 1,
            "access_delete": 1,
            "access_etc": 1,
            "created_at": "2022-08-02 06:13:53",
            "updated_at": "2022-08-02 06:13:53"
        },
        {
            "id": 138,
            "icon": "#",
            "menu": "Customer Inquiry",
            "level": 2,
            "access_create": 1,
            "access_read": 1,
            "access_update": 1,
            "access_delete": 1,
            "access_etc": 1,
            "created_at": "2021-12-20 23:47:46",
            "updated_at": "2022-02-04 04:01:29"
        },
        {
            "id": 202,
            "icon": "#",
            "menu": "Customer Rating",
            "level": 2,
            "access_create": 1,
            "access_read": 1,
            "access_update": 1,
            "access_delete": 1,
            "access_etc": 1,
            "created_at": "2022-08-02 06:13:53",
            "updated_at": "2022-08-02 06:13:53"
        },
        {
            "id": 130,
            "icon": "fa fa-credit-card",
            "menu": "Voucher Management",
            "level": 1,
            "access_create": 1,
            "access_read": 1,
            "access_update": 1,
            "access_delete": 1,
            "access_etc": 1,
            "created_at": "2021-12-20 23:24:24",
            "updated_at": "2022-02-02 07:16:56"
        },
        {
            "id": 206,
            "icon": "#",
            "menu": "List Voucher",
            "level": 2,
            "access_create": 1,
            "access_read": 1,
            "access_update": 1,
            "access_delete": 1,
            "access_etc": 1,
            "created_at": "2022-08-02 06:13:53",
            "updated_at": "2022-08-02 06:13:53"
        },
        {
            "id": 210,
            "icon": "#",
            "menu": "Redemption History",
            "level": 2,
            "access_create": 1,
            "access_read": 1,
            "access_update": 1,
            "access_delete": 1,
            "access_etc": 1,
            "created_at": "2022-08-02 06:13:53",
            "updated_at": "2022-08-02 06:13:53"
        },
        {
            "id": 78,
            "icon": "fa fa-cogs",
            "menu": "Setting",
            "level": 1,
            "access_create": 1,
            "access_read": 1,
            "access_update": 1,
            "access_delete": 1,
            "access_etc": 1,
            "created_at": "2021-12-15 07:50:18",
            "updated_at": "2021-12-15 07:50:18"
        },
        {
            "id": 82,
            "icon": "#",
            "menu": "Menu",
            "level": 2,
            "access_create": 1,
            "access_read": 1,
            "access_update": 1,
            "access_delete": 1,
            "access_etc": 1,
            "created_at": "2021-12-15 07:51:49",
            "updated_at": "2022-01-25 03:43:15"
        },
        {
            "id": 86,
            "icon": "#",
            "menu": "Access Control List",
            "level": 2,
            "access_create": 1,
            "access_read": 1,
            "access_update": 1,
            "access_delete": 1,
            "access_etc": 1,
            "created_at": "2021-12-15 07:54:19",
            "updated_at": "2021-12-15 07:54:19"
        },
        {
            "id": 234,
            "icon": "fas",
            "menu": "Role Seting",
            "level": 2,
            "access_create": 1,
            "access_read": 1,
            "access_update": 1,
            "access_delete": 1,
            "access_etc": 1,
            "created_at": "2022-10-14 04:12:30",
            "updated_at": "2022-10-14 04:12:30"
        },
        {
            "id": 1001,
            "icon": "fa fa-solid fa-book-bookmark",
            "menu": "Package Management",
            "level": 1,
            "access_create": 1,
            "access_read": 1,
            "access_update": 1,
            "access_delete": 1,
            "access_etc": 1,
            "created_at": "",
            "updated_at": ""
        },
        {
            "id": 1117,
            "icon": "fa fa-user-group",
            "menu": "User Management",
            "level": 1,
            "access_create": 1,
            "access_read": 1,
            "access_update": 1,
            "access_delete": 1,
            "access_etc": 1,
            "created_at": "",
            "updated_at": ""
        },
        {
            "id": 1135,
            "icon": "-",
            "menu": "Customer List",
            "level": 2,
            "access_create": 1,
            "access_read": 1,
            "access_update": 1,
            "access_delete": 1,
            "access_etc": 1,
            "created_at": "",
            "updated_at": ""
        },
        {
            "id": 1123,
            "icon": "fa fa-comments",
            "menu": "Company List",
            "level": 2,
            "access_create": 1,
            "access_read": 1,
            "access_update": 1,
            "access_delete": 1,
            "access_etc": 1,
            "created_at": "",
            "updated_at": ""
        },
        {
            "id": 1129,
            "icon": "#",
            "menu": "User List",
            "level": 2,
            "access_create": 1,
            "access_read": 1,
            "access_update": 1,
            "access_delete": 1,
            "access_etc": 1,
            "created_at": "",
            "updated_at": ""
        },
        {
            "id": 1049,
            "icon": "fa fas fa-home",
            "menu": "Testing root",
            "level": 1,
            "access_create": 1,
            "access_read": 1,
            "access_update": 1,
            "access_delete": 1,
            "access_etc": 1,
            "created_at": "",
            "updated_at": ""
        }
    ],
    "page": {
        "total": 26,
        "from": 13,
        "to": 24,
        "per_page": 12,
        "total_page": 3,
        "current_page": 2,
        "last_page": 3
    },
    "code": 200,
    "status": "OK"
}
```

#### 3.1.3. Status Code
| HTTP Code | Description |
| :--- | :--- |
| 200 | OK |

---

### 3.2. PUT Update ACL

#### 3.2.1. Specification
| Field | Value |
| :--- | :--- |
| **URL** | `https://acv-svc-account-qa.acv.astra.co.id` |
| **Endpoint** | `v3/acl/70` |
| **Description** | - |
| **Transport Protocol** | HTTP(S) |
| **Method** | `PUT` |

#### 3.2.2. Request & Response

**Request Headers**
| Header Field Name | Acceptable Value |
| :--- | :--- |
| `Authorization` | `Bearer {token}` |
| `Content-Type` | `Application/json` |

**Request Body**
| Element Name | Data Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| `access_create` | Integer | N | - |
| `access_read` | Integer | N | - |
| `access_update` | Integer | N | - |
| `access_delete` | Integer | N | - |
| `access_etc` | Integer | N | - |

**Sample Request**
```json
{
    "access_create": 1,
    "access_read": 0,
    "access_update": 1,
    "access_delete": 1,
    "access_etc": 1
}
```

**Response Body Success Example**
`-`

#### 3.2.3. Status Code
| HTTP Code | Description |
| :--- | :--- |
| 204 | No Content |
| 404 | Not Found |

---

## 4. API ROLE

### 4.1. GET Role List

#### 4.1.1. Specification
| Field | Value |
| :--- | :--- |
| **URL** | `https://acv-svc-account-qa.acv.astra.co.id` |
| **Endpoint** | `v3/roles` |
| **Description** | - |
| **Transport Protocol** | HTTP(S) |
| **Method** | `GET` |

#### 4.1.2. Request & Response

**Request Headers**
| Header Field Name | Acceptable Value |
| :--- | :--- |
| `Authorization` | `Bearer {token}` |
| `Content-Type` | `Application/json` |

**Request Body**
`-`

**Sample Request**
`-`

**Response Body Success Example**
```json
{
    "data": [
        {
            "RoleId": 1,
            "Name": "Super Admin",
            "IsActive": 1,
            "created_at": "",
            "updated_at": ""
        },
        {
            "RoleId": 2,
            "Name": "Admin",
            "IsActive": 1,
            "created_at": "",
            "updated_at": ""
        },
        {
            "RoleId": 3,
            "Name": "Inspector",
            "IsActive": 1,
            "created_at": "",
            "updated_at": ""
        },
        {
            "RoleId": 9,
            "Name": "Customer",
            "IsActive": 1,
            "created_at": "",
            "updated_at": ""
        },
        {
            "RoleId": 10,
            "Name": "Admin Company",
            "IsActive": 1,
            "created_at": "2022-11-07 14:00:33",
            "updated_at": ""
        },
        {
            "RoleId": 11,
            "Name": "Testinggg role",
            "IsActive": 1,
            "created_at": "2022-11-09 04:34:35",
            "updated_at": ""
        },
        {
            "RoleId": 14,
            "Name": "asddddd",
            "IsActive": 1,
            "created_at": "2022-12-05 10:25:04",
            "updated_at": ""
        },
        {
            "RoleId": 15,
            "Name": "asddddd",
            "IsActive": 1,
            "created_at": "2022-12-05 11:25:44",
            "updated_at": ""
        },
        {
            "RoleId": 16,
            "Name": "asddddd",
            "IsActive": 1,
            "created_at": "2022-12-05 11:38:29",
            "updated_at": ""
        },
        {
            "RoleId": 17,
            "Name": "asddddd",
            "IsActive": 1,
            "created_at": "2022-12-05 15:34:00",
            "updated_at": ""
        }
    ],
    "page": {
        "total": 13,
        "from": 1,
        "to": 10,
        "per_page": 10,
        "total_page": 2,
        "current_page": 1,
        "last_page": 2
    },
    "code": 200,
    "status": "OK"
}
```

#### 4.1.3. Status Code
| HTTP Code | Description |
| :--- | :--- |
| 200 | OK |

---

### 4.2. POST Role Store

#### 4.2.1. Specification
| Field | Value |
| :--- | :--- |
| **Service** | `https://acv-svc-account-qa.acv.astra.co.id` |
| **Endpoint** | `v3/role` |
| **Description** | - |
| **Transport Protocol** | HTTP(S) |
| **Method** | `POST` |

#### 4.2.2. Request & Response

**Request Headers**
| Header Field Name | Acceptable Value |
| :--- | :--- |
| `Authorization` | `Bearer {token}` |
| `Content-Type` | `Application/json` |

**Request Body**
| Element Name | Data Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| `Name` | String | Y | - |
| `IsActive` | Integer | Y | - |

**Sample Request**
```json
{
    "Name": "asddddd",
    "IsActive": 1
}
```

**Response Body Success Example**
```json
{
    "data": {},
    "code": 201,
    "status": "CREATED"
}
```

**Response Body Error Example**
```json
{
    "code": 422,
    "status": "VALIDATION_ERRORS",
    "errors": {
        "Name": [
            "The name field is required."
        ],
        "IsActive": [
            "The is active field is required."
        ]
    }
}
```

#### 4.2.3. Status Code
| HTTP Code | Description |
| :--- | :--- |
| 201 | Created |
| 422 | Unprocessable Entity |

---

### 4.3. PUT Role Update by ID

#### 4.3.1. Specification
| Field | Value |
| :--- | :--- |
| **Service** | `https://acv-svc-account-qa.acv.astra.co.id` |
| **Endpoint** | `v3/role/17` |
| **Description** | - |
| **Transport Protocol** | HTTP(S) |
| **Method** | `PUT` |

#### 4.3.2. Request & Response

**Request Headers**
| Header Field Name | Acceptable Value |
| :--- | :--- |
| `Authorization` | `Bearer {token}` |
| `Content-Type` | `Application/json` |

**Request Body**
`-`

**Sample Request**
```json
{
    "Name": "tw",
    "IsActive": 1
}
```

**Response Body Success Example**
`-`

**Response Body Error Example**
```json
{
    "code": 422,
    "status": "VALIDATION_ERRORS",
    "errors": {
        "Name": [
            "The name field is required."
        ],
        "IsActive": [
            "The is active field is required."
        ]
    }
}
```

#### 4.3.3. Status Code
| HTTP Code | Description |
| :--- | :--- |
| 204 | No Content |
| 422 | Unprocessable Entity |

---

### 4.4. DEL Role Delete by ID

#### 4.4.1. Specification
| Field | Value |
| :--- | :--- |
| **Service** | `https://acv-svc-account.acv.astra.co.id` |
| **Endpoint** | `v3/role/16` |
| **Description** | - |
| **Transport Protocol** | HTTP(S) |
| **Method** | `DEL` |

#### 4.4.2. Request & Response

**Request Headers**
| Header Field Name | Acceptable Value |
| :--- | :--- |
| `Authorization` | `Bearer {token}` |
| `Content-Type` | `Application/json` |

**Request Body**
`-`

**Sample Request**
`-`

**Response Body Success Example**
`-`

**Response Body Error Example**
```json
{
    "code": 404,
    "status": "NOT_FOUND",
    "errors": {}
}
```

#### 4.4.3. Status Code
| HTTP Code | Description |
| :--- | :--- |
| 204 | No Content |
| 404 | Not Found |

---

### 4.5. GET Role Show by ID

#### 4.5.1. Specification
| Field | Value |
| :--- | :--- |
| **Service** | `https://acv-svc-account.acv.astra.co.id` |
| **Endpoint** | `v3/role/1` |
| **Description** | - |
| **Transport Protocol** | HTTP(S) |
| **Method** | `GET` |

#### 4.5.2. Request & Response

**Request Headers**
| Header Field Name | Acceptable Value |
| :--- | :--- |
| `Authorization` | `Bearer {token}` |
| `Content-Type` | `Application/json` |

**Request Body**
`-`

**Sample Request**
`-`

**Response Body Success Example**
```json
{
    "data": {
        "RoleId": 1,
        "Name": "Super Admin",
        "IsActive": 1,
        "created_at": "",
        "updated_at": ""
    },
    "code": 200,
    "status": "OK"
}
```

#### 4.5.3. Status Code
| HTTP Code | Description |
| :--- | :--- |
| 200 | OK |

---

## 5. API CUSTOMER

### 5.1. GET Customer List

#### 5.1.1. Specification
| Field | Value |
| :--- | :--- |
| **Service** | `https://acv-svc-account.acv.astra.co.id` |
| **Endpoint** | `v3/customers` |
| **Description** | - |
| **Transport Protocol** | HTTP(S) |
| **Method** | `GET` |

#### 5.1.2. Request & Response

**Request Headers**
| Header Field Name | Acceptable Value |
| :--- | :--- |
| `Authorization` | `Bearer {token}` |
| `Content-Type` | `Application/json` |

**Request Body**
`-`

**Sample Request**
`-`

**Response Body Success Example**
```json
{
    "data": [
        {
            "UserId": 593,
            "FullName": "testingdevismi ",
            "Email": "testingdevismi2@gmail.com",
            "Avatar": "",
            "PhoneNumber": "",
            "Provider": "google",
            "created_at": "2022-09-28 03:39:47",
            "updated_at": ""
        },
        {
            "UserId": 585,
            "FullName": "aku kamu dia dan mereka",
            "Email": "agustusza@mail.com",
            "Avatar": "",
            "PhoneNumber": "",
            "Provider": "",
            "created_at": "2022-09-15 07:03:48",
            "updated_at": ""
        },
        {
            "UserId": 580,
            "FullName": "gedha rizka",
            "Email": "gedharizka@gmail.com",
            "Avatar": "",
            "PhoneNumber": "",
            "Provider": "",
            "created_at": "2022-09-14 07:57:18",
            "updated_at": "2022-09-15 07:29:51"
        },
        {
            "UserId": 579,
            "FullName": "bot jhon",
            "Email": "box-tobox@maildrop.cc",
            "Avatar": "",
            "PhoneNumber": "+6281312268870",
            "Provider": "",
            "created_at": "2022-08-24 09:38:45",
            "updated_at": "2022-08-24 09:57:53"
        },
        {
            "UserId": 578,
            "FullName": "bot jejo",
            "Email": "crystal@maildrop.cc",
            "Avatar": "",
            "PhoneNumber": "",
            "Provider": "",
            "created_at": "2022-08-24 09:01:51",
            "updated_at": ""
        },
        {
            "UserId": 577,
            "FullName": "bot joe",
            "Email": "prima@maildrop.cc",
            "Avatar": "",
            "PhoneNumber": "",
            "Provider": "",
            "created_at": "2022-08-24 08:23:56",
            "updated_at": ""
        },
        {
            "UserId": 575,
            "FullName": "rikudo",
            "Email": "riku@maildrop.cc",
            "Avatar": "",
            "PhoneNumber": "",
            "Provider": "",
            "created_at": "2022-08-23 03:53:27",
            "updated_at": ""
        },
        {
            "UserId": 574,
            "FullName": "Ika Fitriyanti",
            "Email": "ikafitiyanti98@gmail.com",
            "Avatar": "",
            "PhoneNumber": "",
            "Provider": "",
            "created_at": "2022-08-23 02:25:06",
            "updated_at": ""
        },
        {
            "UserId": 573,
            "FullName": "Ika Fitriyanti",
            "Email": "ikafitriyanti98@gmail.com",
            "Avatar": "",
            "PhoneNumber": "+6289633341355",
            "Provider": "",
            "created_at": "2022-08-22 08:32:38",
            "updated_at": "2022-09-19 05:15:37"
        },
        {
            "UserId": 572,
            "FullName": "tesdas",
            "Email": "coubroucawakoi-4299@yopmail.com",
            "Avatar": "",
            "PhoneNumber": "",
            "Provider": "",
            "created_at": "2022-08-08 09:36:48",
            "updated_at": "2022-08-08 09:37:34"
        }
    ],
    "page": {
        "total": 228,
        "from": 1,
        "to": 10,
        "per_page": 10,
        "total_page": 23,
        "current_page": 1,
        "last_page": 23
    },
    "code": 200,
    "status": "OK"
}
```

#### 5.1.3. Status Code
| HTTP Code | Description |
| :--- | :--- |
| 200 | OK |

---

## 6. API COMPANY

### 6.1. GET Company

#### 6.1.1. Specification
| Field | Value |
| :--- | :--- |
| **URL** | `https://acv-svc-account.acv.astra.co.id` |
| **Endpoint** | `v3/companies` |
| **Description** | - |
| **Transport Protocol** | HTTP(S) |
| **Method** | `GET` |

#### 6.1.2. Request & Response

**Request Headers**
| Header Field Name | Acceptable Value |
| :--- | :--- |
| `Authorization` | `Bearer {token}` |
| `Content-Type` | `Application/json` |

**Request Body**
`-`

**Sample Request**
`-`

**Response Body Success Example**
```json
{
    "data": [
        {
            "id": 42,
            "pks_number": "PKS/ACV/02",
            "type": "PT",
            "name": "PT Angger Car Valuation 2",
            "region_id": 32,
            "city_id": 3203,
            "postal_code": 12345,
            "address": "testing testingtesting testing testingtesting testingtesting estingtesting testing testing testingtesting testingtesting testingtesting testingtesting testing testing testingtesting testingtesting testingtesting testingtesting testing testing testingtesting testingtesting testingtesting testing testing testingtesting testingtesting testingtesting testingtesting testingtesting testingtetesting testing testing testingtesting testingtesting testingtesting testingtesting testing testing testing",
            "npwp": "123456789123456",
            "npwp_address": "testing testingtesting testing testingtesting testingtesting testingtesting testing testing testingtesting testingtesting testingtesting testingtesting testing testing testingtesting testingtesting testingtesting testingtesting testing testing testingtesting testingtesting testingtesting testing testing testingtesting testingtesting testingtesting testingtesting testingtesting testingtetesting testing testing testingtesting testingtesting testingtesting testingtesting testing testing testing",
            "pic_name": "Karin",
            "pic_phone_number": "1234567891",
            "pic_email": "karin@gmail.com",
            "type_scheme": "FULL SERVICE",
            "pricing_scheme": "MONTHLY BRAKET PRICE",
            "price": "18000000",
            "max_transaction": 120,
            "period_at": "2023-01-04",
            "created_at": "2022-12-05 15:18:20",
            "updated_at": "2022-12-05 15:28:59"
        },
        {
            "id": 41,
            "pks_number": "12/01/Date-range",
            "type": "PT",
            "name": "update tgl ",
            "region_id": 31,
            "city_id": 3101,
            "postal_code": 12345,
            "address": " Jl Darmo Harapan IV/EK-9, Jawa Timur",
            "npwp": "987127364558382",
            "npwp_address": "Muncar, Banyuwangi, East Java",
            "pic_name": "Goceng",
            "pic_phone_number": "089123837450",
            "pic_email": "goceng@mail.com",
            "type_scheme": "FULL SERVICE",
            "pricing_scheme": "TRANSACTION BASED",
            "price": "100000",
            "max_transaction": 0,
            "period_at": "2022-12-31",
            "created_at": "2022-12-02 09:16:10",
            "updated_at": "2022-12-02 10:03:38"
        },
        {
            "id": 40,
            "pks_number": "FRI/11/ceria-update test",
            "type": "PT",
            "name": "Testing no symbol",
            "region_id": 32,
            "city_id": 3213,
            "postal_code": 12345,
            "address": "testingggg no Symbol",
            "npwp": "123456781234567",
            "npwp_address": "dssdsdssdsdsdds",
            "pic_name": "Daniel",
            "pic_phone_number": "123456781234567",
            "pic_email": "daniel@gmail.com",
            "type_scheme": "FULL SERVICE",
            "pricing_scheme": "TRANSACTION BASED",
            "price": "18000000",
            "max_transaction": 0,
            "period_at": "2022-12-01",
            "created_at": "2022-12-01 11:11:59",
            "updated_at": "2022-12-02 13:51:39"
        },
        {
            "id": 39,
            "pks_number": "oneJeti/2022/11",
            "type": "Persero",
            "name": "tessss",
            "region_id": 33,
            "city_id": 3374,
            "postal_code": 12345,
            "address": "JL Mampang prapatan",
            "npwp": "987127364558330",
            "npwp_address": "JL Mampang prapatan",
            "pic_name": "Zaki",
            "pic_phone_number": "087727560780",
            "pic_email": "zakia@mail.com",
            "type_scheme": "FULL SERVICE",
            "pricing_scheme": "MONTHLY BRAKET PRICE",
            "price": "1000000",
            "max_transaction": 20000,
            "period_at": "2022-12-21",
            "created_at": "2022-11-27 22:05:19",
            "updated_at": "2022-12-01 09:12:56"
        },
        {
            "id": 34,
            "pks_number": "SUTB/2022",
            "type": "Koperasi",
            "name": "Rocket kroket",
            "region_id": 31,
            "city_id": 3171,
            "postal_code": 10640,
            "address": "JL Ahmad yani",
            "npwp": "172847384883848",
            "npwp_address": "Cempaka putih ",
            "pic_name": "Kurin",
            "pic_phone_number": "08132384370",
            "pic_email": "zaku@mail.com",
            "type_scheme": "SAAS",
            "pricing_scheme": "TRANSACTION BASED",
            "price": "300",
            "max_transaction": 0,
            "period_at": "2022-12-01",
            "created_at": "2022-11-26 17:23:50",
            "updated_at": ""
        },
        {
            "id": 30,
            "pks_number": "TESTING PKS 01",
            "type": "Koperasi",
            "name": "PT. Testing By Created Ismi",
            "region_id": 1,
            "city_id": 2,
            "postal_code": 12345,
            "address": "Testing ",
            "npwp": "1234567812345678",
            "npwp_address": "Testing addrees npwp yesy ###### uhuy 123",
            "pic_name": "Testing ismi",
            "pic_phone_number": "089656526516",
            "pic_email": "dwi@gmail.com",
            "type_scheme": "FULL SERVICE",
            "pricing_scheme": "TRANSACTION BASED",
            "price": "2000000",
            "max_transaction": 0,
            "period_at": "2022-11-22",
            "created_at": "2022-11-22 04:22:10",
            "updated_at": "2022-11-22 08:05:45"
        },
        {
            "id": 18,
            "pks_number": "FRI/11/ceria-update test",
            "type": "Persero",
            "name": "Angger Car Valuation",
            "region_id": 2,
            "city_id": 2,
            "postal_code": 11450,
            "address": " Jl Darmo Harapan IV/EK-9, Jawa Timur",
            "npwp": "987127364558382",
            "npwp_address": "Jl RS Fatmawati Raya 1, Jakarta",
            "pic_name": "Ibiders",
            "pic_phone_number": "081332283770",
            "pic_email": "ibiders@mail.com",
            "type_scheme": "SAAS",
            "pricing_scheme": "MONTHLY BRAKET PRICE",
            "price": "5400000",
            "max_transaction": 120,
            "period_at": "2023-01-10",
            "created_at": "2022-11-18 06:49:49",
            "updated_at": "2022-11-22 04:20:50"
        },
        {
            "id": 17,
            "pks_number": "TES/2022",
            "type": "Persero",
            "name": "Mini Corp",
            "region_id": 1,
            "city_id": 3,
            "postal_code": 10645,
            "address": " Jl Darmo Harapan IV/EK-9, Jawa Timur",
            "npwp": "321339483748303",
            "npwp_address": "Jln Permata Raya",
            "pic_name": "Bayu aselole",
            "pic_phone_number": "081273637748",
            "pic_email": "bayu@mail.com",
            "type_scheme": "FULL SERVICE",
            "pricing_scheme": "TRANSACTION BASED",
            "price": "1250000",
            "max_transaction": 0,
            "period_at": "2022-11-30",
            "created_at": "2022-11-18 06:37:55",
            "updated_at": "2022-11-22 04:20:25"
        },
        {
            "id": 11,
            "pks_number": "0002",
            "type": "PT",
            "name": "Jaya raya 2",
            "region_id": 1,
            "city_id": 2,
            "postal_code": 10000,
            "address": "jl Merdeka cekidottttt",
            "npwp": "172847384883848",
            "npwp_address": "JL. kebayoran lamaa cek",
            "pic_name": "tester fe",
            "pic_phone_number": "089656526516",
            "pic_email": "fetest@gmail.com",
            "type_scheme": "SAAS",
            "pricing_scheme": "TRANSACTION BASED",
            "price": "1000000",
            "max_transaction": 0,
            "period_at": "2023-01-12",
            "created_at": "2022-11-17 10:00:51",
            "updated_at": "2022-11-23 04:26:45"
        },
        {
            "id": 2,
            "pks_number": "00001",
            "type": "PT",
            "name": "IBID",
            "region_id": 1,
            "city_id": 1,
            "postal_code": 13930,
            "address": "Jl. Pulogadung No.35, RW.9, Jatinegara, Kec. Cakung, Kota Jakarta Timur, Daerah Khusus Ibukota Jakarta 13930",
            "npwp": "123456789101112",
            "npwp_address": "Jl. Pulogadung No.35, RW.9, Jatinegara, Kec. Cakung, Kota Jakarta Timur, Daerah Khusus Ibukota Jakarta 13930",
            "pic_name": "Dennis Mas Ramli",
            "pic_phone_number": "123456789",
            "pic_email": "dennis.mas.ramli@sera.astra.co.id",
            "type_scheme": "FULL SERVICE",
            "pricing_scheme": "TRANSACTION BASED",
            "price": "100",
            "max_transaction": 500,
            "period_at": "2025-12-31",
            "created_at": "2022-11-02 10:47:43",
            "updated_at": "2022-11-22 04:14:16"
        }
    ],
    "page": {
        "total": 10,
        "from": 1,
        "to": 10,
        "per_page": 10,
        "total_page": 1,
        "current_page": 1,
        "last_page": 1
    },
    "code": 200,
    "status": "OK"
}
```

#### 6.1.3. Status Code
| HTTP Code | Description |
| :--- | :--- |
| 200 | OK |

---

### 6.2. GET Company by ID

#### 6.2.1. Specification
| Field | Value |
| :--- | :--- |
| **URL** | `https://acv-svc-account.acv.astra.co.id` |
| **Endpoint** | `v3/company/2` |
| **Description** | - |
| **Transport Protocol** | HTTP(S) |
| **Method** | `GET` |

#### 6.2.2. Request & Response

**Request Headers**
| Header Field Name | Acceptable Value |
| :--- | :--- |
| `Authorization` | `Bearer {token}` |
| `Content-Type` | `Application/json` |

**Request Body**
`-`

**Sample Request**
`-`

**Response Body Success Example**
```json
{
    "data": {
        "id": 2,
        "pks_number": "00001",
        "type": "PT",
        "name": "IBID",
        "region_id": 1,
        "city_id": 1,
        "postal_code": 13930,
        "address": "Jl. Pulogadung No.35, RW.9, Jatinegara, Kec. Cakung, Kota Jakarta Timur, Daerah Khusus Ibukota Jakarta 13930",
        "npwp": "123456789101112",
        "npwp_address": "Jl. Pulogadung No.35, RW.9, Jatinegara, Kec. Cakung, Kota Jakarta Timur, Daerah Khusus Ibukota Jakarta 13930",
        "pic_name": "Dennis Mas Ramli",
        "pic_phone_number": "123456789",
        "pic_email": "dennis.mas.ramli@sera.astra.co.id",
        "type_scheme": "FULL SERVICE",
        "pricing_scheme": "TRANSACTION BASED",
        "price": "100",
        "max_transaction": 500,
        "period_at": "2025-12-31",
        "created_at": "2022-11-02 10:47:43",
        "updated_at": "2022-11-22 04:14:16"
    },
    "code": 200,
    "status": "OK"
}
```

#### 6.2.3. Status Code
| HTTP Code | Description |
| :--- | :--- |
| 200 | OK |

---

### 6.3. POST Company Store

#### 6.3.1. Specification
| Field | Value |
| :--- | :--- |
| **URL** | `https://acv-svc-account.acv.astra.co.id` |
| **Endpoint** | `v3/company/2` |
| **Description** | - |
| **Transport Protocol** | HTTP(S) |
| **Method** | `POST` |

#### 6.3.2. Request & Response

**Request Headers**
| Header Field Name | Acceptable Value |
| :--- | :--- |
| `Authorization` | `Bearer {token}` |
| `Content-Type` | `Application/json` |

**Request Body**
| Element Name | Data Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| `pks_number` | Integer | - | - |
| `type` | String | - | - |
| `name` | String | - | - |
| `addres` | String | - | - |
| `npwp` | Integer | - | - |
| `npwp_address` | String | - | - |
| `pic_name` | String | - | - |
| `pic_phone_number` | Integer | - | - |
| `city_id` | Integer | - | - |
| `region_id` | Integer | - | - |
| `postal_code` | Integer | - | - |
| `pic_email` | String | - | - |
| `period_at` | Integer | - | - |
| `type_scheme` | Integer | - | - |
| `pricing_scheme` | String | - | - |
| `Price` | Integer | - | - |
| `max_transaction` | Integer | - | - |
| `Noted` | String | - | - |

**Sample Request**
```json
{
    "pks_number": "00001",
    "type": "PT",
    "name": "IBID",
    "address": "Jl. Pulogadung No.35, RW.9, Jatinegara, Kec. Cakung, Kota Jakarta Timur, Daerah Khusus Ibukota Jakarta 13930",
    "npwp": "123456789012345",
    "npwp_address": "Jl. Pulogadung No.35, RW.9, Jatinegara, Kec. Cakung, Kota Jakarta Timur, Daerah Khusus Ibukota Jakarta 13930",
    "pic_name": "Dennis Mas Ramli",
    "pic_phone_number": "08937774847",
    "city_id": 1,
    "region_id": 1,
    "postal_code": 13930,
    "pic_email": "dennis.mas.ramli@sera.astra.co.id",
    "period_at": "2025-12-31",
    "type_scheme": "SaaS",
    "pricing_scheme": "Monthly Braket Price",
    "price": 125000,
    "max_transaction": 500,
    "noted": null
}
```

**Response Body Elements**
| Element Name | Data Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| `code` | Integer | - | - |
| `Status` | String | - | - |
| `Eror` | - | - | - |
| `pic_email` | String | - | - |
| `type_scheme` | String | - | - |
| `pricing_scheme` | String | - | - |

**Response Body Success Example**
```json
{
    "data": {},
    "code": 201,
    "status": "CREATED"
}
```

**Response Body Error Example**
```json
{
    "code": 422,
    "status": "VALIDATION_ERRORS",
    "errors": {
        "identity_number": [
            "The identity number field is required."
        ],
        "start_at": [
            "The start at field is required."
        ],
        "end_at": [
            "The end at field is required."
        ],
        "type_scheme": [
            "The selected type scheme is invalid."
        ],
        "pricing_scheme": [
            "The selected pricing scheme is invalid."
        ],
        "province": [
            "The province field is required."
        ],
        "regency": [
            "The regency field is required."
        ],
        "business_type": [
            "The business type field is required."
        ]
    }
}
```

#### 6.3.3. Status Code
| HTTP Code | Description |
| :--- | :--- |
| 201 | Created |
| 422 | Unprocessable Entity |

---

### 6.4. PUT Company Update by ID

#### 6.4.1. Specification
| Field | Value |
| :--- | :--- |
| **URL** | `https://acv-svc-account.acv.astra.co.id` |
| **Endpoint** | `v3/company/57` |
| **Description** | - |
| **Transport Protocol** | HTTP(S) |
| **Method** | `PUT` |

#### 6.4.2. Request & Response

**Request Headers**
| Header Field Name | Acceptable Value |
| :--- | :--- |
| `Authorization` | `Bearer {token}` |
| `Content-Type` | `Application/json` |

**Request Body**
| Element Name | Data Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| `pks_number` | Integer | N | - |
| `type` | String | N | - |
| `name` | String | N | - |
| `addres` | Char | N | - |
| `npwp` | Integer | N | - |
| `Npwp_address` | Char | N | - |
| `pic_name` | String | N | - |
| `pic_phone_number` | Integer | N | - |
| `city_id` | Integer | N | - |
| `region_id` | Integer | N | - |
| `postal_code` | Integer | N | - |
| `pic_email` | String | N | - |
| `period_at` | Integer | N | - |
| `type_scheme` | Integer | N | - |
| `pricing_scheme` | String | N | - |
| `price` | Integer | N | - |
| `max_transaction` | Integer | N | - |
| `noted` | String | N | - |

**Sample Request**
```json
{
    "type": "Firma",
    "name": "jejaj",
    "address": "Jl harapan bunda",
    "npwp": "827262843736473",
    "npwp_address": "JL Kusuma wijaya",
    "pic_name": "tester fe",
    "identity_number": "2812838483848883",
    "pic_phone_number": "081273223748",
    "city_id": 1102,
    "region_id": 11,
    "pks_number": "testing/pks/number",
    "postal_code": 80000,
    "pic_email": "lock@mail.com",
    "start_at": "2022-12-13",
    "end_at": "2022-12-22",
    "business_type": "3",
    "province": 11,
    "regency": 1102,
    "type_scheme": "FULL SERVICE",
    "pricing_scheme": "TRANSACTION BASED",
    "price": "1000000",
    "max_transaction": 0
}
```

**Response Body Success Example**
`-`

**Response Body Error Example**
```json
{
    "code": 422,
    "status": "VALIDATION_ERRORS",
    "errors": {
        "type_scheme": [
            "The selected type scheme is invalid."
        ],
        "pricing_scheme": [
            "The selected pricing scheme is invalid."
        ]
    }
}
```

#### 6.4.3. Status Code
| HTTP Code | Description |
| :--- | :--- |
| 201 | Created |
| 422 | Unprocessable Entity |

---

### 6.5. DEL Company Delete by ID

#### 6.5.1. Specification
| Field | Value |
| :--- | :--- |
| **URL** | `https://acv-svc-account.acv.astra.co.id` |
| **Endpoint** | `v3/company/57` |
| **Description** | - |
| **Transport Protocol** | HTTP(S) |
| **Method** | `DEL` |

#### 6.5.2. Request & Response

**Request Headers**
| Header Field Name | Acceptable Value |
| :--- | :--- |
| `Authorization` | `Bearer {token}` |
| `Content-Type` | `Application/json` |

**Request Body**
`-`

**Sample Request**
`-`

**Response Body Success Example**
`-`

**Response Body Error Example**
```json
{
    "code": 404,
    "status": "NOT_FOUND",
    "errors": {}
}
```

#### 6.5.3. Status Code
| HTTP Code | Description |
| :--- | :--- |
| 201 | Created |
| 404 | Not Found |

---

## 7. API USER

### 7.1. GET User List

#### 7.1.1. Specification
| Field | Value |
| :--- | :--- |
| **URL** | `https://acv-svc-account.acv.astra.co.id` |
| **Endpoint** | `v3/users?page=2&per_page=10&order_by=UserIdasc&search=&RoleId=&CompanyId=` |
| **Description** | - |
| **Transport Protocol** | HTTP(S) |
| **Method** | `GET` |

#### 7.1.2. Request & Response

**Request Headers**
| Header Field Name | Acceptable Value |
| :--- | :--- |
| `Authorization` | `Bearer {token}` |
| `Content-Type` | `Application/json` |

**Request Parameters**
| Element Name | Data Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| `page` | Integer | Y | - |
| `per_page` | Integer | Y | - |
| `order_by` | String | Y | - |
| `search` | - | - | - |
| `RoleId` | - | - | - |
| `CompanyId` | - | - | - |

**Response Body Success Example**
```json
{
    "data": [
        {
            "UserId": 143,
            "FullName": "Wildan Fikri",
            "Email": "wildan.fikri@mobil88.astra.co.id",
            "Avatar": "",
            "PhoneNumber": "082301779812",
            "Provider": "",
            "IsActive": 1,
            "role": {
                "RoleId": 3,
                "Name": "Inspector"
            },
            "company": {},
            "created_at": "2021-05-04 08:54:20",
            "updated_at": "2021-05-04 08:54:20"
        },
        {
            "UserId": 144,
            "FullName": "Lutfi Rizkyantono",
            "Email": "lutfi.rizkyantono@mobil88.astra.co.id",
            "Avatar": "",
            "PhoneNumber": "081286377636",
            "Provider": "",
            "IsActive": 1,
            "role": {
                "RoleId": 3,
                "Name": "Inspector"
            },
            "company": {},
            "created_at": "2021-05-04 08:56:07",
            "updated_at": "2021-05-04 08:56:07"
        },
        {
            "UserId": 145,
            "FullName": "Moch Dimas Supriansyah",
            "Email": "dimas.supriyansyah@mobil88.astra.co.id",
            "Avatar": "",
            "PhoneNumber": "081380802221",
            "Provider": "",
            "IsActive": 1,
            "role": {
                "RoleId": 3,
                "Name": "Inspector"
            },
            "company": {},
            "created_at": "2021-05-04 08:57:10",
            "updated_at": "2021-05-04 08:57:10"
        },
        {
            "UserId": 146,
            "FullName": "Lutfansyah",
            "Email": "lutfansyah@mobil88.astra.co.id",
            "Avatar": "",
            "PhoneNumber": "081262971808",
            "Provider": "",
            "IsActive": 1,
            "role": {
                "RoleId": 3,
                "Name": "Inspector"
            },
            "company": {},
            "created_at": "2021-05-04 08:58:01",
            "updated_at": "2021-05-04 08:58:01"
        },
        {
            "UserId": 147,
            "FullName": "Muhammad Noufal Najib",
            "Email": "muhammad.noufal@mobil88.astra.co.id",
            "Avatar": "",
            "PhoneNumber": "08788287313",
            "Provider": "",
            "IsActive": 1,
            "role": {
                "RoleId": 3,
                "Name": "Inspector"
            },
            "company": {},
            "created_at": "2021-05-04 08:58:57",
            "updated_at": "2021-05-04 08:58:57"
        },
        {
            "UserId": 148,
            "FullName": "Irman Rahmanudin",
            "Email": "irman.rahmanudin@mobil88.astra.co.id",
            "Avatar": "",
            "PhoneNumber": "082298299905",
            "Provider": "",
            "IsActive": 1,
            "role": {
                "RoleId": 3,
                "Name": "Inspector"
            },
            "company": {},
            "created_at": "2021-05-04 08:59:58",
            "updated_at": "2021-05-04 08:59:58"
        },
        {
            "UserId": 149,
            "FullName": "Fajar",
            "Email": "fajar94@mobil88.astra.co.id",
            "Avatar": "",
            "PhoneNumber": "087887631717",
            "Provider": "",
            "IsActive": 1,
            "role": {
                "RoleId": 3,
                "Name": "Inspector"
            },
            "company": {},
            "created_at": "2021-05-04 09:00:41",
            "updated_at": "2021-05-04 09:00:41"
        },
        {
            "UserId": 150,
            "FullName": "Mohamad Saein",
            "Email": "mohamad.saein@mobil88.astra.co.id",
            "Avatar": "",
            "PhoneNumber": "081297860009",
            "Provider": "",
            "IsActive": 1,
            "role": {
                "RoleId": 3,
                "Name": "Inspector"
            },
            "company": {},
            "created_at": "2021-05-04 09:01:47",
            "updated_at": "2021-05-04 09:01:47"
        },
        {
            "UserId": 151,
            "FullName": "Yuri Novan Ahdiyansyah",
            "Email": "yuri.novan@mobil88.astra.co.id",
            "Avatar": "",
            "PhoneNumber": "08131682035",
            "Provider": "",
            "IsActive": 1,
            "role": {
                "RoleId": 3,
                "Name": "Inspector"
            },
            "company": {},
            "created_at": "2021-05-04 09:03:16",
            "updated_at": "2021-05-04 09:03:16"
        },
        {
            "UserId": 152,
            "FullName": "Angga Martaguntara",
            "Email": "angga.martaguntara@mobil88.astra.co.id",
            "Avatar": "",
            "PhoneNumber": "085212722962",
            "Provider": "",
            "IsActive": 1,
            "role": {
                "RoleId": 3,
                "Name": "Inspector"
            },
            "company": {},
            "created_at": "2021-05-04 09:04:30",
            "updated_at": "2021-05-04 09:04:30"
        }
    ],
    "page": {
        "total": 75,
        "from": 11,
        "to": 20,
        "per_page": 10,
        "total_page": 8,
        "current_page": 2,
        "last_page": 8
    },
    "code": 200,
    "status": "OK"
}
```

**Response Body Error Example**
```json
{
    "code": 500,
    "status": "SERVER_ERROR",
    "errors": {
        "message": "A non-numeric value encountered",
        "trace": ""
    }
}
```

#### 7.1.3. Status Code
| HTTP Code | Description |
| :--- | :--- |
| 200 | OK |
| 500 | Internal Server Error |

---

### 7.2. GET User Show by ID

#### 7.2.1. Specification
| Field | Value |
| :--- | :--- |
| **URL** | `https://acv-svc-account-qa.acv.astra.co.id` |
| **Endpoint** | `v3/user/147` |
| **Description** | - |
| **Transport Protocol** | HTTP(S) |
| **Method** | `GET` |

#### 7.2.2. Request & Response

**Request Headers**
| Header Field Name | Acceptable Value |
| :--- | :--- |
| `Authorization` | `Bearer {token}` |
| `Content-Type` | `Application/json` |

**Request Body**
`-`

**Response Body Success Example**
```json
{
    "data": {
        "UserId": 578,
        "FullName": "bot jejo",
        "Email": "crystal@maildrop.cc",
        "Avatar": "",
        "PhoneNumber": "",
        "Provider": "",
        "IsActive": 0,
        "role": {
            "RoleId": 9,
            "Name": "Customer"
        },
        "company": {},
        "created_at": "2022-08-24 09:01:51",
        "updated_at": ""
    },
    "code": 200,
    "status": "OK"
}
```

#### 7.2.3. Status Code
| HTTP Code | Description |
| :--- | :--- |
| 200 | OK |

---

### 7.3. POST User Store

#### 7.3.1. Specification
| Field | Value |
| :--- | :--- |
| **URL** | `https://acv-svc-account.acv.astra.co.id` |
| **Endpoint** | `v3/user` |
| **Description** | - |
| **Transport Protocol** | HTTP(S) |
| **Method** | `POST` |

#### 7.3.2. Request & Response

**Request Headers**
| Header Field Name | Acceptable Value |
| :--- | :--- |
| `Authorization` | `Bearer {token}` |
| `Content-Type` | `Application/json` |

**Request Body**
| Element Name | Data Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| `CompanyId` | - | N | - |
| `Avatar` | - | N | - |
| `RoleId` | Integer | N | - |
| `Password` | String | N | - |
| `FullName` | String | N | - |
| `PhoneNumber` | Integer | N | - |
| `Email` | String | N | - |
| `IsActive` | Integer | N | - |

**Sample Request**
```json
{
    "CompanyId": null,
    "Avatar": null,
    "RoleId": 3,
    "Password": "secret",
    "Password_confirmation": "secret",
    "FullName": "ika Fitriyanti",
    "PhoneNumber": "08963341355",
    "Email": " cobs@gmail.com",
    "IsActive": 1
}
```

**Response Body Success Example**
```json
{
    "data": {},
    "code": 201,
    "status": "CREATED"
}
```

**Response Body Error Example**
```json
{
    "code": 422,
    "status": "VALIDATION_ERRORS",
    "errors": {
        "PhoneNumber": [
            "The phone number field is required."
        ],
        "Email": [
            "Email already exists"
        ]
    }
}
```

#### 7.3.3. Status Code
| HTTP Code | Description |
| :--- | :--- |
| 201 | Created |
| 422 | Unprocessable Entity |

---

### 7.4. PUT User Update by ID

#### 7.4.1. Specification
| Field | Value |
| :--- | :--- |
| **URL** | `https://acv-svc-account.acv.astra.co.id` |
| **Endpoint** | `v3/user/579` |
| **Description** | - |
| **Transport Protocol** | HTTP(S) |
| **Method** | `PUT` |

#### 7.4.2. Request & Response

**Request Headers**
| Header Field Name | Acceptable Value |
| :--- | :--- |
| `Authorization` | `Bearer {token}` |
| `Content-Type` | `Application/json` |

**Request Body**
| Element Name | Data Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| `CompanyId` | - | - | - |
| `Avatar` | - | - | - |
| `RoleId` | Integer | N | - |
| `Password` | String | N | - |
| `FullName` | String | N | - |
| `PhoneNumber` | Integer | N | - |
| `Email` | String | N | - |
| `IsActive` | Integer | N | - |

**Sample Request**
```json
{
    "CompanyId": 34,
    "Avatar": "",
    "RoleId": 10,
    "Password": "Sera@123",
    "Password_confirmation": "Sera@123",
    "FullName": "pipit",
    "Email": "zaku@mail.com",
    "PhoneNumber": "08132384370",
    "IsActive": 1
}
```

**Response Body Success Example**
`-`

**Response Body Error Example (422)**
```json
{
    "code": 422,
    "status": "VALIDATION_ERRORS",
    "errors": {
        "Email": [
            "Email already exists"
        ]
    }
}
```

**Response Body Error Example (500)**
```json
{
    "code": 500,
    "status": "SERVER_ERROR",
    "errors": {
        "message": "Trying to get property 'UserId' of non-object",
        "trace": ""
    }
}
```

#### 7.4.3. Status Code
| Status / HTTP Code | Description |
| :--- | :--- |
| 201 | No Content |
| 404 | Not Found |
| 422 | Unprocessable Entity / VALIDATION_ERRORS |
| 500 | Internal Server Error |

---

### 7.5. DEL User Delete by ID

#### 7.5.1. Specification
| Field | Value |
| :--- | :--- |
| **URL** | `https://acv-svc-account.acv.astra.co.id/v3/user/578` |
| **Endpoint** | `v3/user/620` |
| **Description** | - |
| **Transport Protocol** | HTTP(S) |
| **Method** | `DEL` |

#### 7.5.2. Request & Response

**Request Headers**
| Header Field Name | Acceptable Value |
| :--- | :--- |
| `Authorization` | `Bearer {token}` |
| `Content-Type` | `Application/json` |

**Request Body**
| Element Name | Data Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| `CompanyId` | - | - | - |
| `Avatar` | - | - | - |
| `RoleId` | Integer | N | - |
| `Password` | String | N | - |
| `FullName` | String | N | - |
| `PhoneNumber` | Integer | N | - |
| `Email` | String | N | - |
| `IsActive` | Integer | N | - |

**Sample Request**
`-`

**Response Body Elements**
| Element Name | Data Type | Mandatory | Description |
| :--- | :--- | :--- | :--- |
| `code` | Integer | - | - |
| `status` | String | - | - |
| `errors` | - | - | - |

**Response Body Error Example**
```json
{
    "code": 404,
    "status": "NOT_FOUND",
    "errors": {}
}
```

#### 7.5.3. Status Code
| HTTP Code | Description |
| :--- | :--- |
| 204 | No Content |
| 422 | Unprocessable Entity |