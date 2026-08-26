# Low Level Design (LLD)
## Broadband Service Provisioning – GI-BB & TDIA Automation Flow

---

### Document Control

| Field | Detail |
|---|---|
| Document Title | LLD – GI-BB / TDIA Service Provisioning via SCCM & NSO |
| Document Type | Low Level Design (LLD) |
| Version | 1.0 |
| Status | Draft |
| Prepared For | Network Automation / OSS Integration |
| Scope Covered | GI-BB (Nokia OLT, ASR920) & TDIA (Tejas OLT, ASR907) |

| Version | Date | Description | Author |
|---|---|---|---|
| 1.0 | 26-Aug-2026 | Initial LLD consolidating GI-BB and TDIA provisioning flows | — |

---

## 1. Introduction

### 1.1 Purpose
This document provides the Low Level Design for automated broadband service provisioning across two service variants:

1. **GI-BB** — Nokia GPON OLT with Cisco ASR920 PE router.
2. **TDIA** — Tejas GPON OLT with Cisco ASR907 PE router.

It describes the end-to-end flow from order intake in BSS through SCCM orchestration, NSO service modeling, and southbound device provisioning, down to service activation.

### 1.2 Scope
This LLD covers:
- API contracts (request/response) exposed by SCCM for service deployment (Step 1–3)
- SCCM internal processing and resource allocation
- NSO YANG service models invoked via RESTCONF
- Southbound provisioning protocols (NETCONF, REST, SOAP) to routers and OLTs
- Service completion callback to BSS
- Service activation and final state validation

### 1.3 Out of Scope
- BSS order capture UI/UX
- NSO YANG model internal schema definitions
- Device-level CLI command generation logic
- Fault/assurance monitoring post-activation

### 1.4 Definitions and Abbreviations

| Term | Description |
|---|---|
| BSS | Business Support System |
| SCCM | Service Creation & Configuration Manager |
| NSO | Network Services Orchestrator (Cisco) |
| CFS | Customer Facing Service (NSO service model) |
| OLT | Optical Line Terminal |
| ONT | Optical Network Terminal |
| PE | Provider Edge (router) |
| VRF | Virtual Routing and Forwarding |
| BDI | Bridge Domain Interface |
| CVLAN / SVLAN | Customer VLAN / Service VLAN |
| GI-BB | GPON Internet Broadband service |
| TDIA | Dedicated Internet Access service (Tejas variant) |

---

## 2. System Architecture Overview

### 2.1 High-Level Component Interaction

```
Customer
   │
   ▼
BSS  ──────────────►  SCCM  ──────────────►  NSO  ──────────────►  Network Devices
(Order Capture)   (Orchestration &        (Service Modeling &     (Router / OLT)
                   Resource Allocation)     RESTCONF Invocation)
```

### 2.2 Common Provisioning Sequence (Both Service Types)

```
Step1 – Service Initiation
        ↓
Step2 – Device & Service Parameters
        ↓
Step3 – Commit
        ↓
SCCM Processing (Validation, Resource Allocation, Circuit ID Generation)
        ↓
NSO YANG Service Model Generation
        ↓
Playbook Precheck (Router / OLT Reachability, Resource Validation)
        ↓
NSO RESTCONF → MPLS-L3VPN-CFS
NSO RESTCONF → OLT-specific CFS (Nokia-APC-CFS / Tejas-NMS-CFS)
        ↓
Southbound Provisioning
   ├─ NETCONF → PE Router
   ├─ SOAP    → Nokia OLT   (GI-BB variant)
   └─ REST    → Tejas OLT   (TDIA variant)
        ↓
Provisioning Success
        ↓
Service Completion Callback → BSS
        ↓
Service Activation
        ↓
Service ACTIVE
```

### 2.3 Variant Comparison

| Attribute | GI-BB (Section 3) | TDIA (Section 4) |
|---|---|---|
| Sub-Service ID | 9.5.2.1 | 11.4.2.2 |
| OLT Vendor | Nokia | Tejas |
| PE Router Platform | ASR920 | ASR907 |
| OLT Interface Protocol | SOAP (Nokia AMS) | REST (Tejas NMS NBI) |
| Router Interface Protocol | NETCONF | NETCONF |
| NSO Access CFS Model | nokia-apc-cfs | tejas-nms-nso-cfs |
| NSO Core CFS Model | mpls-l3vpn-cfs | mpls-l3vpn-cfs |
| Routing in Core Model | Static / VLAN-mapped | BGP |

---

## 3. Detailed Design — GI-BB (Nokia OLT, ASR920)

### 3.1 Service Identification

| Component | Value |
|---|---|
| Service Type | GI-BB |
| Sub-Service ID | 9.5.2.1 |
| OLT Vendor | Nokia |
| PE Router | ASR920 (NOCTESTGAC001) |
| Provisioning Mode | GPON Broadband |
| NSO Service APIs | MPLS-L3VPN-CFS, Nokia-APC-CFS |
| OLT Interface | Nokia AMS SOAP |
| Router Interface | NETCONF |

### 3.2 API Design

#### 3.2.1 Step 1 – Service Initiation

| Attribute | Detail |
|---|---|
| Method / Endpoint | `POST /sccm/sccm_api/web/api/v1/servicedeploy/step1` |
| Purpose | Creates the service transaction and generates the Service ID |

**Request**
```json
{
  "service_order_id": "O1010826010138",
  "customer_id": "GI00000065",
  "sub_service_id": "9.5.2.1",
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
    "transaction_id": 5885,
    "service_id": "S109082026-09050201-010138"
  }
}
```

| Output Parameter | Value |
|---|---|
| Transaction ID | 5885 |
| Service ID | S109082026-09050201-010138 |

#### 3.2.2 Step 2 – Device and QoS Parameters

| Attribute | Detail |
|---|---|
| Method / Endpoint | `POST /sccm/sccm_api/web/api/v1/servicedeploy/step2` |
| Purpose | Collects customer access and network device information |

**Request Parameters**

| Parameter | Value |
|---|---|
| Circuit ID | AC00006660-01-04-000518-TL0001 |
| OLT Host | nokia-ams-pkga |
| PE Router | NOCTESTGAC001 |
| PE Port | 0/0/0 |
| Upload Profile | UP_TNET_GI_50M |
| Download Profile | DN_TNET_GI_50M |
| OLT PON Port | NOCTESTOLTN001:1-1-1-1 |
| ONT Serial | ALCLFBDE3F39 |
| ONT Model | G-240G-E |

**Response**
```json
{
  "status_code": 2002,
  "transaction_id": 5885
}
```

**Data Persisted by SCCM:** ONT details, OLT information, router information, bandwidth profiles, customer circuit ID.

#### 3.2.3 Step 3 – Commit Request

| Attribute | Detail |
|---|---|
| Method / Endpoint | `POST /sccm/sccm_api/web/api/v1/servicedeploy/step3` |
| Purpose | Triggers the provisioning workflow |

**Request**
```json
{
  "transaction_id": 5885,
  "action": 1
}
```

**Response**
```json
{
  "status_code": 2000,
  "data": {
    "unique_id": "AC00006660-01-04-000518-TL0001"
  }
}
```

**Generated Circuit ID:** `AC00006660-01-04-000518-TL0001`

### 3.3 SCCM Service Processing

Following Step 3, SCCM performs: service validation, VLAN allocation, IP allocation, circuit creation, QoS mapping, and service resource assignment.

**Generated Resources**

| Resource | Value |
|---|---|
| VPN ID | 20483 |
| CVLAN | 2537 |
| SVLAN | 3301 |
| WAN Gateway | 10.11.185.209 |
| WAN Subnet | 10.11.185.208/28 |

### 3.4 NSO YANG Service Model Generation

SCCM generates two NSO service models and pushes them via RESTCONF:
- `mpls-l3vpn-cfs`
- `nokia-apc-cfs`

### 3.5 Playbook Pre-Check

| Attribute | Detail |
|---|---|
| Endpoint | `https://172.28.2.108/playbook/backend/web/api/run-playbook-api` |
| Purpose | Pre-deployment validation |
| Validations | Router reachability, OLT reachability, circuit availability, VLAN availability, NSO payload verification |

**Devices Validated**

| Device | Type |
|---|---|
| NOCTESTGAC001 | Cisco Router |
| nokia-ams-pkga | Nokia OLT |

**Result**
```json
{
  "serviceStatus": "up"
}
```

### 3.6 MPLS-L3VPN Service Creation

| Attribute | Detail |
|---|---|
| Endpoint | `http://172.28.2.26:8080/restconf/data/tailf-ncs:services/mpls-l3vpn-cfs:mpls-l3vpn-cfs` |
| Method | PATCH |
| Purpose | Creates router / MPLS service configuration |

**Key Service Parameters**

| Parameter | Value |
|---|---|
| VPN ID | 20483 |
| VRF | GI_BB_SERVICES_NSO |
| Router | NOCTESTGAC001 |
| Service VLAN | 3301 |
| WAN Gateway | 10.11.185.209 |
| Service Instance | 3301 |

**Router Configuration Generated**

```
Service Interface:   Port-channel21, Service Instance 3301, VLAN 3301
BDI Interface:       BDI3301, IP 10.11.185.209/28
VRF:                 GI_BB_SERVICES_NSO
QoS:                 Policy Ingress-policy-GI, Class GI_VLAN_3301, QoS Group 1
```

### 3.7 Nokia GPON Service Creation

| Attribute | Detail |
|---|---|
| Endpoint | `http://172.28.2.26:8080/restconf/data/tailf-ncs:services/nokia-apc-cfs:nokia-apc-cfs` |
| Method | PATCH |
| Purpose | Creates GPON access service model |

**Customer Access Details**

| Parameter | Value |
|---|---|
| OLT | NOCTESTOLTN001 |
| PON Port | 1-1-1-1 |
| ONT Serial | ALCLFBDE3F39 |
| CVLAN | 2537 |
| SVLAN | 3301 |
| Upload Profile | UP_TNET_GI_50M |
| Download Profile | DN_TNET_GI_50M |

**Nokia Template:** `ORG_SERV_U_D_CVLAN`, Version 2

**Service Created:** `GI-Internet_S3301` / `S109082026-09050201-010138-GIBB_2537-50Mbps`

### 3.8 Southbound Device Provisioning

**Router Provisioning (NETCONF → NOCTESTGAC001 / ASR920):** VRF, service instance, bridge domain, BDI interface, MPLS VPN, QoS policies.

**Nokia OLT Provisioning (SOAP):**

| Attribute | Detail |
|---|---|
| Endpoint | `http://172.28.39.12:8080/soap/services/ApcRemotePort/9.7` |
| Parameters | ONT Serial: ALCLFBDE3F39, CVLAN: 2537, SVLAN: 3301, Upload QoS: UP_TNET_GI_50M, Download QoS: DN_TNET_GI_50M |
| Actions | Register ONT, configure subscriber port, configure CVLAN, associate SVLAN, apply upload/download bandwidth profiles |

### 3.9 Provisioning Success

| Component | Status |
|---|---|
| Router Configuration | ✅ |
| VRF Creation | ✅ |
| MPLS L3VPN | ✅ |
| Service Instance | ✅ |
| Nokia ONT Registration | ✅ |
| VLAN Mapping | ✅ |
| QoS Profiles Applied | ✅ |

### 3.10 Service Completion Callback

| Attribute | Detail |
|---|---|
| Endpoint | `https://172.28.10.9:30098/rest/thirdparty/notification/servicecompletion` |
| Purpose | Informs BSS that provisioning has completed |

**Example Payload**
```json
{
  "service_order_id": "O1010826010138",
  "unique_id": "AC00006660-01-04-000518-TL0001",
  "status_code": 2000
}
```

### 3.11 Service Activation

**Request**
```json
{
  "statusCode": "200",
  "reqDtlID": "740",
  "statusMessage": "Success",
  "response": {
    "cvlan": "2537",
    "svlan": "3301",
    "ont_eth_port": "1",
    "ipv4_address": "10.11.185.220",
    "gateway_ipv4": "10.11.185.209",
    "subnet_mask_ipv4": "255.255.255.240"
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

**Attributes Activated**

| Parameter | Value |
|---|---|
| Customer IP | 10.11.185.220 |
| Gateway | 10.11.185.209 |
| CVLAN | 2537 |
| SVLAN | 3301 |
| ONT Port | 1 |

### 3.12 Final Service State

| Component | Status |
|---|---|
| SCCM | Completed |
| NSO | Provisioned |
| ASR920 | Active |
| Nokia OLT | Active |
| ONT | Active |
| MPLS VPN | Active |
| QoS Profiles | Applied |
| Customer IP | Assigned |
| **Service** | **ACTIVE** |

---

## 4. Detailed Design — TDIA (Tejas OLT, ASR907)

### 4.1 Service Identification

| Component | Value |
|---|---|
| Service Type | TDIA |
| Sub-Service ID | 11.4.2.2 |
| OLT Vendor | Tejas |
| PE Router | ASR907 (NOCTESTMAR001) |
| NSO Service APIs | MPLS-L3VPN-CFS, TEJAS-NMS-CFS |
| OLT Interface | Tejas NMS NBI (REST) |
| Router Interface | NETCONF |

### 4.2 API Design

#### 4.2.1 Step 1 – Service Initiation

| Attribute | Detail |
|---|---|
| Method / Endpoint | `POST /sccm/sccm_api/web/api/v1/servicedeploy/step1` |
| Purpose | Creates the provisioning transaction and returns the transaction identifier |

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

| Output Parameter | Value |
|---|---|
| Transaction ID | 5886 |
| Service ID | S111082026-11040202-010141 |

#### 4.2.2 Step 2 – Device and Service Parameters

| Attribute | Detail |
|---|---|
| Method / Endpoint | `POST /sccm/sccm_api/web/api/v1/servicedeploy/step2` |
| Purpose | Collects OLT, router, ONT, bandwidth, and routing configuration |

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

#### 4.2.3 Step 3 – Commit

| Attribute | Detail |
|---|---|
| Method / Endpoint | `POST /sccm/sccm_api/web/api/v1/servicedeploy/step3` |
| Purpose | Commits the transaction and initiates provisioning |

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

**Generated Circuit ID:** `AC00006663-05-04-000518-TL0005`

### 4.3 SCCM Service Processing

SCCM validates provisioning data, generates the Circuit ID, allocates VLAN and WAN resources, generates the NSO payload, and builds the YANG service models:
- MPLS-L3VPN-CFS Model
- TEJAS-NMS-CFS Model

### 4.4 MPLS-L3VPN-CFS Service Creation

| Attribute | Detail |
|---|---|
| Endpoint | `http://172.28.2.26:8080/restconf/data/tailf-ncs:services/mpls-l3vpn-cfs:mpls-l3vpn-cfs` |
| Method | PATCH |
| Purpose | Creates MPLS service on the router side |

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

### 4.5 TEJAS-NMS-CFS Service Creation

| Attribute | Detail |
|---|---|
| Endpoint | `http://172.28.2.26:8080/restconf/data/tailf-ncs:services/tejas-nms-nso-cfs:tejas-nms-nso-cfs` |
| Method | PATCH |
| Purpose | Creates the GPON access service model for the Tejas OLT |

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

**Output:** ONT service, VLAN mapping, GPON QoS profiles, service association.

### 4.6 Playbook Validation (Precheck)

| Attribute | Detail |
|---|---|
| Endpoint | `POST https://172.28.2.108/playbook/backend/web/api/run-playbook-api` |
| Action | `actionType = precheck` |
| Validations | Router reachability, OLT reachability, service parameters, resource availability |
| Output | Playbook execution result and report URL |

### 4.7 NSO Southbound Provisioning

**Router Provisioning (NETCONF → NOCTESTMAR001):** VRF, BGP, QoS, bridge domain, service instance, WAN interface.

**Tejas OLT Provisioning (REST):**

| Attribute | Detail |
|---|---|
| Endpoint | `https://172.28.7.85:446/nmsnbi-rest/tapi/data/` |
| Operations | ONT validation, add ONT, admin up, create UNI, VLAN mapping, apply QoS profiles, activate service |

**Nokia OLT Provisioning (if applicable — SOAP):**

| Attribute | Detail |
|---|---|
| Endpoint | `http://172.28.39.12:8080/soap/services/ApcRemotePort/9.7` |
| Operations | ONT registration, VLAN mapping, upload/download profile assignment, UNI activation |

### 4.8 Service Completion Callback

| Attribute | Detail |
|---|---|
| Endpoint | `POST https://172.28.10.9:30098/rest/thirdparty/notification/servicecompletion` |
| Purpose | SCCM notifies BSS that provisioning completed successfully |

**Example Payload**
```json
{
  "service_order_id": "O1050826010141",
  "unique_id": "AC00006663-05-04-000518-TL0005",
  "status_code": 2000
}
```

### 4.9 Service Activation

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

**Updates:** Customer WAN IP, gateway, subnet mask, C-VLAN, S-VLAN.

### 4.10 Final Service State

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

## 5. Non-Functional Considerations

| Aspect | Design Consideration |
|---|---|
| Idempotency | Each transaction is tracked by a unique `transaction_id`; retries of Step1–Step3 should reference the same transaction to avoid duplicate resource allocation. |
| Error Handling | Non-2000/2001/2002 status codes from SCCM should halt the workflow and surface the failure reason to BSS before any NSO invocation. |
| Rollback | If playbook precheck fails, no NSO RESTCONF calls are triggered; if NSO/device provisioning fails post-precheck, allocated VLAN/IP/VRF resources must be released by SCCM. |
| Security | RESTCONF, REST, and SOAP endpoints are reachable only over the internal OSS management network; credentials are not shown in this document and are managed via NSO/SCCM secure vaults. |
| Auditability | Every step (Step1–Step3, NSO PATCH calls, southbound provisioning, activation) should be logged against the `transaction_id` / `unique_id` (Circuit ID) for traceability. |

---

## 6. Assumptions and Dependencies

- BSS has already completed customer eligibility and address serviceability checks prior to invoking Step 1.
- NSO device instances for the target router and OLT are already onboarded (NED/device templates in place).
- IP address pools, VLAN pools, and VRF naming conventions are pre-provisioned in SCCM's resource inventory.
- Network reachability between SCCM, NSO, Playbook engine, and target devices is already established (no firewall changes in scope of this LLD).

---

## 7. Consolidated End-to-End Flow (Both Variants)

```
Step1 Service Initiation
        ↓
Step2 Device / Service Parameters
        ↓
Step3 Commit  →  Circuit ID Generated
        ↓
SCCM Processing (Validation, VLAN/IP Allocation, Resource Assignment)
        ↓
NSO YANG Model Generation
   ├─ MPLS-L3VPN-CFS               (common to GI-BB & TDIA)
   └─ Nokia-APC-CFS / TEJAS-NMS-CFS (variant-specific)
        ↓
Playbook Precheck (Router & OLT Reachability, Resource Validation)
        ↓
Southbound Provisioning
   ├─ NETCONF → PE Router (ASR920 / ASR907)
   ├─ SOAP    → Nokia OLT   (GI-BB)
   └─ REST    → Tejas OLT   (TDIA)
        ↓
Provisioning Success
        ↓
Service Completion Callback → BSS
        ↓
Service Activation
        ↓
SERVICE ACTIVE
```

---

## 8. Appendix — API Reference Summary

| # | Step | Method | Endpoint |
|---|---|---|---|
| 1 | Service Initiation | POST | `/sccm/sccm_api/web/api/v1/servicedeploy/step1` |
| 2 | Device / Service Parameters | POST | `/sccm/sccm_api/web/api/v1/servicedeploy/step2` |
| 3 | Commit | POST | `/sccm/sccm_api/web/api/v1/servicedeploy/step3` |
| 4 | Playbook Precheck | POST | `https://172.28.2.108/playbook/backend/web/api/run-playbook-api` |
| 5 | MPLS-L3VPN-CFS | PATCH | `http://172.28.2.26:8080/restconf/data/tailf-ncs:services/mpls-l3vpn-cfs:mpls-l3vpn-cfs` |
| 6 | Nokia-APC-CFS (GI-BB) | PATCH | `http://172.28.2.26:8080/restconf/data/tailf-ncs:services/nokia-apc-cfs:nokia-apc-cfs` |
| 7 | TEJAS-NMS-CFS (TDIA) | PATCH | `http://172.28.2.26:8080/restconf/data/tailf-ncs:services/tejas-nms-nso-cfs:tejas-nms-nso-cfs` |
| 8 | Nokia OLT Provisioning | SOAP | `http://172.28.39.12:8080/soap/services/ApcRemotePort/9.7` |
| 9 | Tejas OLT Provisioning | REST | `https://172.28.7.85:446/nmsnbi-rest/tapi/data/` |
| 10 | Service Completion Callback | POST | `https://172.28.10.9:30098/rest/thirdparty/notification/servicecompletion` |
| 11 | Service Activation | POST | Service Activation API (internal) |

---

*End of Document*
