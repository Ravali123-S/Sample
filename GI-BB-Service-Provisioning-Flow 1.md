# 5. GI-BB Service Provisioning Flow
**(GI-BB-NOKIA-SINGLE-ASR920 | Sub-Service ID: 9.5.2.1)**

## 5.1 Overview

This service use case provisions a GI-BB Broadband service using:

| Component | Value |
|---|---|
| Service Type | GI-BB |
| Sub Service ID | 9.5.2.1 |
| OLT Vendor | Nokia |
| PE Router | ASR920 (NOCTESTGAC001) |
| Provisioning Mode | GPON Broadband |
| NSO Service APIs | MPLS-L3VPN-CFS, Nokia-APC-CFS |
| OLT Interface | Nokia AMS SOAP |
| Router Interface | NETCONF |

The provisioning workflow begins in BSS, passes through SCCM, creates NSO service models, provisions the Router and OLT, and finally activates the customer service.

---

## 5.2 Step 1 – Service Initiation

**API:** `POST /sccm/sccm_api/web/api/v1/servicedeploy/step1`

**Purpose:** Creates a service transaction and generates the Service ID.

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

**Output**

| Parameter | Value |
|---|---|
| Transaction ID | 5885 |
| Service ID | S109082026-09050201-010138 |

---

## 5.3 Step 2 – Device and QoS Parameters

**API:** `POST /sccm/sccm_api/web/api/v1/servicedeploy/step2`

**Purpose:** Collects customer access and network device information.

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

**Output — SCCM stores:**
- ONT Details
- OLT Information
- Router Information
- Bandwidth Profiles
- Customer Circuit ID

---

## 5.4 Step 3 – Commit Request

**API:** `POST /sccm/sccm_api/web/api/v1/servicedeploy/step3`

**Purpose:** Triggers the provisioning workflow.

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

**Output — Generated Circuit ID:**
```
AC00006660-01-04-000518-TL0001
```

---

## 5.5 SCCM Service Processing

After Step 3, SCCM performs:
- Service Validation
- VLAN Allocation
- IP Allocation
- Circuit Creation
- QoS Mapping
- Service Resource Assignment

**Generated Resources**

| Resource | Value |
|---|---|
| VPN ID | 20483 |
| CVLAN | 2537 |
| SVLAN | 3301 |
| WAN Gateway | 10.11.185.209 |
| WAN Subnet | 10.11.185.208/28 |

---

## 5.6 NSO YANG Service Model Generation

SCCM generates two NSO Service Models:

- **MPLS Model:** `mpls-l3vpn-cfs`
- **GPON Model:** `nokia-apc-cfs`

These models are sent to NSO through RESTCONF.

---

## 5.7 Playbook Pre-Check

**API:** `https://172.28.2.108/playbook/backend/web/api/run-playbook-api`

**Purpose:** Performs pre-deployment validation.

**Validations**
- Router Reachability
- OLT Reachability
- Circuit Availability
- VLAN Availability
- NSO Payload Verification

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

Prechecks successful.

---

## 5.8 MPLS-L3VPN Service Creation

**NSO RESTCONF API:** `http://172.28.2.26:8080/restconf/data/tailf-ncs:services/mpls-l3vpn-cfs:mpls-l3vpn-cfs`

**Method:** `PATCH`

**Purpose:** Creates Router/MPLS service configuration.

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

*Service Interface*
```
Port-channel21
Service Instance 3301
VLAN 3301
```

*BDI Interface*
```
BDI3301
IP 10.11.185.209/28
```

*VRF*
```
GI_BB_SERVICES_NSO
```

*QoS*
```
Policy : Ingress-policy-GI
Class : GI_VLAN_3301
QoS Group : 1
```

**Output:** NSO creates the MPLS Router Service Model.

---

## 5.9 Nokia GPON Service Creation

**NSO RESTCONF API:** `http://172.28.2.26:8080/restconf/data/tailf-ncs:services/nokia-apc-cfs:nokia-apc-cfs`

**Method:** `PATCH`

**Purpose:** Creates the GPON Access Service Model.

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

**Nokia Template**
```
ORG_SERV_U_D_CVLAN
Version 2
```

**Service Created**
```
GI-Internet_S3301
S109082026-09050201-010138-GIBB_2537-50Mbps
```

**Output:** NSO creates the Nokia GPON Service Model.

---

## 5.10 Southbound Device Provisioning

### Router Provisioning
**Protocol:** NETCONF

**Target Device:** `NOCTESTGAC001 (ASR920)`

**Configuration Applied**
- VRF
- Service Instance
- Bridge Domain
- BDI Interface
- MPLS VPN
- QoS Policies

### Nokia OLT Provisioning
**SOAP API:** `http://172.28.39.12:8080/soap/services/ApcRemotePort/9.7`

**Parameters Sent**

| Parameter | Value |
|---|---|
| ONT Serial | ALCLFBDE3F39 |
| CVLAN | 2537 |
| SVLAN | 3301 |
| Upload QoS | UP_TNET_GI_50M |
| Download QoS | DN_TNET_GI_50M |

**OLT Actions**
- Register ONT
- Configure Subscriber Port
- Configure CVLAN
- Associate SVLAN
- Apply Upload Bandwidth Profile
- Apply Download Shaper Profile

---

## 5.11 Provisioning Success

After successful device provisioning, NSO reports status back to SCCM.

**Provisioned Components**
- ✅ Router Configuration
- ✅ VRF Creation
- ✅ MPLS L3VPN
- ✅ Service Instance
- ✅ Nokia ONT Registration
- ✅ VLAN Mapping
- ✅ QoS Profiles Applied

---

## 5.12 Service Completion Callback

**Callback API:** `https://172.28.10.9:30098/rest/thirdparty/notification/servicecompletion`

**Purpose:** Informs BSS that provisioning has successfully completed.

**Example Payload**
```json
{
  "service_order_id": "O1010826010138",
  "unique_id": "AC00006660-01-04-000518-TL0001",
  "status_code": 2000
}
```

---

## 5.13 Service Activation

**Activation API:** Service Activation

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

---

## 5.14 Service Active State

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

## End-to-End Flow Summary

```
Step1 Service Initiation
        ↓
Step2 Device Parameters
        ↓
Step3 Commit
        ↓
SCCM Processing
        ↓
Generate MPLS-L3VPN-CFS Model
        ↓
Generate Nokia-APC-CFS Model
        ↓
Playbook Precheck
        ↓
NETCONF → ASR920
SOAP    → Nokia OLT
        ↓
Provisioning Success
        ↓
Service Completion Callback
        ↓
Service Activation
        ↓
Service ACTIVE
```
