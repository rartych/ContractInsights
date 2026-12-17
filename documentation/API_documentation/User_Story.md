# ContractInsights User Stories

These user stories follow the CAMARA [User Story Template](https://github.com/camaraproject/Commonalities/blob/main/documentation/Userstory-template.md).

The stories describe the current ContractInsights API, which exposes `POST /contract-insights` and returns contract type, line type, primary-line/device indicators, and contract restrictions for an identified device.

## User Story 1: Determine Service Eligibility

| Item | Description | Support Qualifier |
|---|---|---|
| **Summary** | **As a** customer-facing application, **I want** to retrieve contract and service restriction insights for a device, **so that** I can determine whether a requested service can be offered to the customer. | M |
| **Roles, Actor(s) and scope** | **Role:** `customer:user` or `customer:business manager`<br>**Actor:** Application service provider, digital-service provider, or enterprise application<br>**Scope:** Prospect to Order (P2O); Usage to Cash (U2C) | M |
| **NF Requirements** | The response should support an interactive customer journey. Contract information must be protected as personal or subscription-related data. | O |
| **Pre-conditions** | The API consumer is onboarded, has an access token with `contract-insights:read`, and can identify the device from the access token or a supplied `device` object. | M |
| **Begins when** | The application needs to determine whether the device's contract supports a requested service or feature. | M |
| **Step 1** | The application obtains an access token with the required scope. | M |
| **Step 2** | The application sends `POST /contract-insights`, supplying `device` when required by the access-token flow. | M |
| **Step 3** | The API provider identifies the device and retrieves the available contract insights. | M |
| **Step 4** | The API provider returns contract type, line type, SIM status, primary indicators, and applicable restrictions. | M |
| **Ends when** | The application receives a successful response or an error response. | M |
| **Post-conditions** | The application can make a service-eligibility decision based on the returned information. | M |
| **Exceptions** | The API may return `400 INVALID_ARGUMENT`, `401 UNAUTHENTICATED`, `403 PERMISSION_DENIED`, `404 IDENTIFIER_NOT_FOUND`, `422` identifier errors, or `429 TOO_MANY_REQUESTS`. Individual insight values may be `UNAVAILABLE`. | M |

## User Story 2: Select a Compatible Offer

| Item | Description | Support Qualifier |
|---|---|---|
| **Summary** | **As a** digital-service provider, **I want** to know the customer's contract type and line configuration, **so that** I can present only products or service options compatible with that contract. | M |
| **Roles, Actor(s) and scope** | **Role:** `customer:user` or `customer:business manager`<br>**Actor:** Application service provider, marketplace, or service orchestrator<br>**Scope:** Prospect to Order (P2O); Design time | M |
| **NF Requirements** | The API should provide stable machine-readable enum values for deterministic eligibility rules. | O |
| **Pre-conditions** | The customer has started a product-selection or service-enrollment journey, the application has permission to retrieve insights, and a device subject is available. | M |
| **Begins when** | The application prepares product or service options for the customer. | M |
| **Step 1** | The application requests ContractInsights for the identified device. | M |
| **Step 2** | The API returns `contractType`: `PAYG`, `PAYM`, `Business`, or `UNAVAILABLE`. | M |
| **Step 3** | The API returns `lineType`: `SINGLE_LINE`, `MULTI_LINE`, or `UNAVAILABLE`, and `isPrimaryLine` when the line type is `MULTI_LINE`. | M |
| **Step 4** | The application filters or prioritizes offers using the returned values. | M |
| **Ends when** | The customer is shown compatible offers. | M |
| **Post-conditions** | The application does not propose products known to be incompatible with the contract structure. | M |
| **Exceptions** | If a field is `UNAVAILABLE`, the application must avoid unsafe assumptions and may show a generic offer or request additional information. | M |

## User Story 3: Enforce Contract Restrictions

| Item | Description | Support Qualifier |
|---|---|---|
| **Summary** | **As a** service provider, **I want** to retrieve restrictions associated with a device's contract, **so that** I can prevent unsupported service usage or explain limitations to the customer. | M |
| **Roles, Actor(s) and scope** | **Role:** `customer:user` or `customer:administrator`<br>**Actor:** Application service provider, service platform, or network-integrated application<br>**Scope:** Usage to Cash (U2C); Trouble to Resolution (T2R) | M |
| **NF Requirements** | Restrictions should be represented with stable enum values and only the information necessary for the service decision should be exposed. | O |
| **Pre-conditions** | The application has a valid access token, the device can be identified, and the application has a policy for interpreting the supported restriction values. | M |
| **Begins when** | The application is about to activate, authorize, or troubleshoot a service feature. | M |
| **Step 1** | The application invokes `POST /contract-insights`. | M |
| **Step 2** | The API returns `contractRestrictions`. | M |
| **Step 3** | The application evaluates values such as `DATA_ONLY`, `ROUTER_NOT_ALLOWED`, `TETHERING_NOT_ALLOWED`, `TETHERING_CAP`, `GEO_LOCKED`, `RESOLUTION_CAPPED`, or `SERVICE_TIER_RESTRICTED`. | M |
| **Step 4** | The application allows, limits, or rejects the requested feature according to its policy. | M |
| **Ends when** | The requested service behavior is selected and communicated to the customer or downstream system. | M |
| **Post-conditions** | The application does not knowingly enable a feature prohibited or limited by the contract. | M |
| **Exceptions** | An empty restriction array means no listed restriction applies. `[UNAVAILABLE]` means restriction data could not be determined and must not be interpreted as no restrictions. `UNAVAILABLE` must not be combined with concrete restriction values. | M |

## User Story 4: Identify Primary Line and Device

| Item | Description | Support Qualifier |
|---|---|---|
| **Summary** | **As a** multi-line or multi-SIM service application, **I want** to identify whether the subscription is the primary line and whether the device is the primary device, **so that** I can apply the correct service, communication, or account-management behavior. | M |
| **Roles, Actor(s) and scope** | **Role:** `customer:user`, `customer:administrator`, or `customer:business manager`<br>**Actor:** Application service provider, family-account application, or enterprise device-management platform<br>**Scope:** Usage to Cash (U2C); Trouble to Resolution (T2R) | M |
| **NF Requirements** | The API should distinguish line-level primary status from device-level primary status. | O |
| **Pre-conditions** | The device is identified, the application has access to ContractInsights, and the application understands that `isPrimaryLine` and `isPrimaryDevice` are independent indicators. | M |
| **Begins when** | The application needs to determine whether the subject is primary in a shared line or SIM arrangement. | M |
| **Step 1** | The application requests ContractInsights. | M |
| **Step 2** | The API returns `lineType` and `isPrimaryLine` when `lineType` is `MULTI_LINE`. | M |
| **Step 3** | The API returns `multiSimStatus` and `isPrimaryDevice` when `multiSimStatus` is `MULTISIM`. | M |
| **Step 4** | The application applies line-level and device-level rules independently. | M |
| **Ends when** | The application determines the appropriate behavior for the identified line and device. | M |
| **Post-conditions** | The application does not infer device primacy from line primacy, or vice versa. | M |
| **Exceptions** | `isPrimaryLine` is omitted for `SINGLE_LINE` or unavailable `lineType`. `isPrimaryDevice` is omitted for `SINGLE_SIM` or unavailable `multiSimStatus`. | M |

## User Story 5: Support a Customer Incident

| Item | Description | Support Qualifier |
|---|---|---|
| **Summary** | **As a** customer-support application, **I want** to retrieve contract restrictions for a customer's device, **so that** I can explain service limitations and route the issue to the correct resolution process. | M |
| **Roles, Actor(s) and scope** | **Role:** `customer:administrator` or `customer:business manager`<br>**Actor:** Customer-support application, service desk, or technical-support platform<br>**Scope:** Trouble to Resolution (T2R) | M |
| **NF Requirements** | Access must be authorized, auditable, and limited to the device relevant to the support case. | O |
| **Pre-conditions** | A support case exists, the support application is authorized to access the device subject, and consent requirements are satisfied where applicable. | M |
| **Begins when** | A customer reports that a service feature is unavailable or behaves differently from expected. | M |
| **Step 1** | The support application identifies the device using the access token or `device` object. | M |
| **Step 2** | The support application requests ContractInsights. | M |
| **Step 3** | The API returns contract type, line type, SIM status, and restrictions. | M |
| **Step 4** | The support application explains the relevant restriction or escalates the issue if no restriction explains the behavior. | M |
| **Ends when** | The issue is explained, correctly classified, or escalated to another resolution process. | M |
| **Post-conditions** | The support case contains only the information necessary for resolution and does not treat unavailable data as confirmed absence of restrictions. | M |
| **Exceptions** | If the device cannot be identified, the API returns an identifier error. If insight data is unavailable, the support application must not claim that the customer has no restrictions. | M |

## Initial Scope

The initial ContractInsights scope is covered by User Stories 1 through 4. User Story 5 is a secondary use case using the same read-only operation and does not require additional API fields or operations.
