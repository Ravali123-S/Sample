# 5. GI-BB / TDIA Service Provisioning Flow
**(TDIA-TEJAS-SINGLE-ASR907 | Sub-Service ID: 11.4.2.2)**

## 5.1 Overview

The service provisioning workflow starts from BSS, flows through SCCM, and is orchestrated by NSO. SCCM collects service parameters, builds the NSO YANG model, invokes NSO service APIs, and triggers provisioning on routers and OLTs. After successful provisioning, SCCM notifies BSS and updates activation details.

---

## 5.2 End-to-End Provisioning Flow

```
Customer
   │
   ▼
BSS
   │
   ├─ Step1 (Service Initiation)
   ├─ Step2 (Device & Service Parameters)
   └─ Step3 (Commit)
   │
   ▼
SCCM
   │
   ├─ Validate Request
   ├─ Resource Allocation
   ├─ Generate Circuit ID
   └─ Build NSO YANG Service Model
   │
   ▼
NSO RESTCONF APIs
   │
   ├─ MPLS-L3VPN-CFS
   └─ Tejas-NMS-CFS
   │
   ▼
NSO
   │
   ├─ NETCONF → ASR Router
   ├─ REST → Tejas EMS
   └─ SOAP → Nokia AMS (if Nokia OLT)
   │
   ▼
Provisioning Success
   │
   ▼
Service Completion Callback
   │
   ▼
Service Activation
   │
   ▼
Service ACTIVE
```

---

## 5.3 Step 1 – Service Initiation

**API:** `POST /sccm/sccm_api/web/api/v1/servicedeploy/step1`

**Purpose:** Creates the provisioning transaction and returns the transaction identifier used throughout the workflow.

**Request**
```json
{
  "service_order_id": "O1050826010141",
  "customer_id": "GI00000067",
  "sub_service_id": "11.4.2.2",
  "endpoint_device_count": 1,
  "qos": false,
  "topology": 5,
  "adl_type": "no",
  "portUD": "no",
  "location_id": "RANGAREDDY",
  "service_vlan_id": "9"
}
```

**Response**
```json
{
  "status_code": 2001,
  "message": "Service Invoke Create Step1 Success",
  "data": {
    "transaction_id": 5886,
    "service_id": "S111082026-11040202-010141",
    "service_order_id": "S111082026-11040202-010141"
  }
}
```

**Output**

| Parameter | Value |
|---|---|
| Transaction ID | 5886 |
| Service ID | S111082026-11040202-010141 |

---

## 5.4 Step 2 – Device and Service Parameters

**API:** `POST /sccm/sccm_api/web/api/v1/servicedeploy/step2`

**Purpose:** Collects service-specific provisioning information including OLT details, router details, ONT information, bandwidth profiles, and routing configuration.

**Key Parameters**

| Parameter | Value |
|---|---|
| OLT IP | 172.17.224.102 |
| ONT Serial | ALCLB2BE418B |
| OLT PON Port | NOCTESTOLTT005:1-2-1 |
| PE Router | NOCTESTMAR001 |
| Upload Profile | UP_TDIA_4M |
| Download Profile | DN_TDIA_4M |
| Routing Protocol | BGP |
| Interface Type | GPON |

**Response**
```json
{
  "status_code": 2002,
  "message": "Service Invoke Create Step2 Success",
  "data": {
    "transaction_id": 5886
  }
}
```

**Output:** All provisioning parameters are stored and prepared for service creation.

---

## 5.5 Step 3 – Commit

**API:** `POST /sccm/sccm_api/web/api/v1/servicedeploy/step3`

**Purpose:** Commits the transaction and initiates provisioning.

**Request**
```json
{
  "transaction_id": 5886,
  "action": 1
}
```

**Response**
```json
{
  "status_code": 2000,
  "message": "Service Invoke Create Step3 Success",
  "data": {
    "unique_id": "AC00006663-05-04-000518-TL0005"
  }
}
```

**Output — Generated Circuit ID:**
```
AC00006663-05-04-000518-TL0005
```

---

## 5.6 SCCM Service Processing

After Step 3, SCCM:
- Validates provisioning data
- Generates Circuit ID
- Allocates VLAN resources
- Allocates WAN address
- Generates NSO payload
- Builds YANG Service Models

**Generated Models**
- MPLS-L3VPN-CFS Model
- TEJAS-NMS-CFS Model

---

## 5.7 MPLS-L3VPN-CFS Service Creation

**RESTCONF API:** `http://172.28.2.26:8080/restconf/data/tailf-ncs:services/mpls-l3vpn-cfs:mpls-l3vpn-cfs`

**Method:** `PATCH`

**Purpose:** Creates the MPLS service on the router side.

**Service Components Created**

| Component | Value |
|---|---|
| VRF | TDIA-ILL-SPOKE-GI00000067-5886 |
| VPN ID | 20485 |
| Route Target (Import) | 141688:32 |
| Route Target (Export) | 141688:31 |
| Router Interface | Port-channel22 |
| Dot1Q | 3000 |
| Bridge Domain | 3000 |
| BDI Interface | BDI3000 |
| IP Address | 10.19.255.17/30 |
| QoS Policy | GI00000067-5886 |
| QoS Group | 2 |
| QoS Name | COS_BRONZE |

**Output:** NSO creates the MPLS router service model and prepares the NETCONF configuration.

---

## 5.8 TEJAS-NMS-CFS Service Creation

**RESTCONF API:** `http://172.28.2.26:8080/restconf/data/tailf-ncs:services/tejas-nms-nso-cfs:tejas-nms-nso-cfs`

**Method:** `PATCH`

**Purpose:** Creates the GPON access service model for the Tejas OLT.

**Key Parameters**

| Parameter | Value |
|---|---|
| OLT IP | 172.17.224.102 |
| PON Port | 1\|2\|1 |
| ONT Serial | ALCLB2BE418B |
| ONT Model | G-2425G-A |
| C-VLAN | 3000 |
| S-VLAN | 3000 |
| Upload Profile | UP_TDIA_4M |
| Download Profile | DN_TDIA_4M |
| Provisioning Mode | Bridge |
| VLAN Tagging | Untagged |

**Output — Creates:**
- ONT service
- VLAN mapping
- GPON QoS profiles
- Service association

---

## 5.9 Playbook Validation (Precheck)

**API:** `POST https://172.28.2.108/playbook/backend/web/api/run-playbook-api`

**Action:** `actionType = precheck`

**Purpose:** Validates:
- Router reachability
- OLT reachability
- Service parameters
- Resource availability

**Output:** Returns the playbook execution result and report URL.

---

## 5.10 NSO Southbound Provisioning

### Router Provisioning
**Protocol:** NETCONF

**Target:** `NOCTESTMAR001`

**Configuration Applied**
- VRF
- BGP
- QoS
- Bridge Domain
- Service Instance
- WAN Interface

### Tejas OLT Provisioning
**REST API:** `https://172.28.7.85:446/nmsnbi-rest/tapi/data/`

**Operations**
- ONT Validation
- Add ONT
- Admin UP
- Create UNI
- VLAN Mapping
- Apply QoS Profiles
- Activate Service

### Nokia OLT Provisioning (If Nokia OLT)
**SOAP API:** `http://172.28.39.12:8080/soap/services/ApcRemotePort/9.7`

**Operations**
- ONT Registration
- VLAN Mapping
- Upload Profile Assignment
- Download Profile Assignment
- UNI Activation

---

## 5.11 Service Completion Callback

**API:** `POST https://172.28.10.9:30098/rest/thirdparty/notification/servicecompletion`

**Purpose:** SCCM notifies BSS that provisioning completed successfully.

**Example Payload**
```json
{
  "service_order_id": "O1050826010141",
  "unique_id": "AC00006663-05-04-000518-TL0005",
  "status_code": 2000
}
```

---

## 5.12 Service Activation

**API:** `POST` — Service Activation API

**Request**
```json
{
  "statusCode": "200",
  "reqDtlID": "745",
  "statusMessage": "Success",
  "response": {
    "cvlan": "3000",
    "svlan": "3000",
    "ipv4_address": "10.19.255.18",
    "gateway_ipv4": "10.19.255.17",
    "subnet_mask_ipv4": "255.255.255.252"
  }
}
```

**Response**
```json
{
  "statusCode": "200",
  "statusMessage": "Request updated successfully."
}
```

**Purpose — Updates:**
- Customer WAN IP
- Gateway
- Subnet Mask
- C-VLAN
- S-VLAN

---

## 5.13 Active Service State

| Component | Status |
|---|---|
| SCCM | Completed |
| NSO | Provisioned |
| MPLS Router | Active |
| OLT | Active |
| ONT | Active |
| VLAN Mapping | Completed |
| QoS Profiles | Applied |
| WAN IP | Assigned |
| **Service** | **ACTIVE** |

---

## Final Flow Summary

```
Step1 → Step2 → Step3
      ↓
SCCM Processing
      ↓
Build YANG Models
      ↓
MPLS-L3VPN-CFS
      ↓
TEJAS-NMS-CFS
      ↓
Playbook Precheck
      ↓
NETCONF / REST / SOAP Provisioning
      ↓
Service Completion Callback
      ↓
Service Activation
      ↓
SERVICE ACTIVE
```

---

*This version reflects the latest TDIA provisioning payloads, Playbook API, MPLS-L3VPN-CFS, TEJAS-NMS-CFS, Service Completion Callback, and Service Activation API.*
