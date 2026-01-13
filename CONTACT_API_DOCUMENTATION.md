# Legodesk Contact Management API Documentation

**Version:** 1.0
**Base URL:** `https://api.legodesk.com`
**Last Updated:** January 2026

---

## Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [Authentication](#2-authentication)
3. [Contact APIs](#3-contact-apis)
4. [Custom Field APIs](#4-custom-field-apis)
5. [Custom Field Group APIs](#5-custom-field-group-apis)
6. [Case Stage & SubStage APIs](#6-case-stage--substage-apis)
7. [Bulk Upload APIs](#7-bulk-upload-apis)
8. [Error Codes](#8-error-codes)
9. [Mobile App - Login APIs](#9-mobile-app---login-apis)
10. [Mobile App - Agent Contact/Case APIs](#10-mobile-app---agent-contactcase-apis)
11. [Postman Collection](#11-postman-collection)

---

## 1. Prerequisites

Before using the APIs, ensure you have:

| Requirement | Description |
|-------------|-------------|
| **API Access** | Valid Legodesk account with API access enabled |
| **Authentication Token** | JWT Bearer token obtained via login API |
| **User Role** | ADMIN_USER or SUB_USER with appropriate permissions |
| **Content-Type** | All requests must use `application/json` |

### Required Permissions by Role

| Role | Permissions |
|------|-------------|
| **SUPER_USER** | Full access to all APIs |
| **ADMIN_USER** | Full access to Contact, Custom Fields, Groups, and Case Stage APIs |
| **SUB_USER** | Requires specific permissions: `READ_CONTACT`, `WRITE_CONTACT`, `DELETE_CONTACT` |

---

## 2. Authentication

### Request Headers

All API requests must include the following headers:

```
Authorization: Bearer <jwt_token>
Content-Type: application/json
```

### Example Header

```json
{
  "Authorization": "Bearer eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJhZG1pbkBleGFtcGxlLmNvbSIsIm...",
  "Content-Type": "application/json"
}
```

---

## 3. Contact APIs

### 3.1 Create/Update Contact

Creates a new contact or updates an existing one.

**Endpoint:** `POST https://api.legodesk.com/case/rest/contact/save`

**Authorization:** ADMIN_USER or SUB_USER with WRITE_CONTACT permission

**cURL:**

```bash
curl -X POST 'https://api.legodesk.com/case/rest/contact/save' \
  -H 'Authorization: Bearer <jwt_token>' \
  -H 'Content-Type: application/json' \
  -d '{
    "firstName": "John",
    "lastName": "Doe",
    "email": "john.doe@example.com",
    "phone": "9876543210",
    "loanAccNumber": "LN-2024-001234",
    "outstanding": 175000.00
  }'
```

**Request Body:**

```json
{
  "id": null,
  "firstName": "John",
  "lastName": "Doe",
  "email": "john.doe@example.com",
  "gender": "Male",
  "phone": "9876543210",
  "loanAccNumber": "LN-2024-001234",
  "uniqueIdentityNumber": "UID123456",
  "loanAmount": 200000.00,
  "outstanding": 175000.00,
  "emiAmount": 15000.00,
  "interestOutstanding": 25000.00,
  "dpd": 90,
  "disbursedDate": "01-01-2025",
  "agreementDate": "01-01-2025",
  "maturityDate": "01-01-2027",
  "emiBounceDate": "15-12-2025",
  "address": "123 Main Street",
  "district": "Central Delhi",
  "city": "New Delhi",
  "state": "Delhi",
  "pin": 110001,
  "caseStage": "Pre-Litigation",
  "caseCategory": "Soft Notice",
  "steps": "Email Sent",
  "caseStatus": "Active",
  "status": "PENDING",
  "referenceId": "REF-2024-001234",
  "nameOftheBank": "State Bank of India",
  "customField": {
    "cf_custom_field_1": "Value 1",
    "cf_custom_field_2": "Value 2"
  },
  "tags": ["Priority", "VIP"]
}
```

**Response (200 OK):**

```json
{
  "id": "65a1b2c3d4e5f6g7h8i9j0k1",
  "firstName": "John",
  "lastName": "Doe",
  "email": "john.doe@example.com",
  "phone": "9876543210",
  "loanAccNumber": "LN-2024-001234",
  "loanAmount": 200000.00,
  "outstanding": 175000.00,
  "emiAmount": 15000.00,
  "dpd": 90,
  "caseStage": "Pre-Litigation",
  "caseCategory": "Soft Notice",
  "caseStatus": "Active",
  "createdAt": "2026-01-13T10:30:00.000Z",
  "updatedAt": "2026-01-13T10:30:00.000Z",
  "createdBy": 1001
}
```

**Field Descriptions:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | String | No | Contact ID (null for create, provide for update) |
| `firstName` | String | Yes | Contact's first name (3-50 alphabets only) |
| `lastName` | String | No | Contact's last name (1-50 alphabets only) |
| `name` | String | No | Full name |
| `email` | String | No | Valid email address |
| `gender` | String | No | Gender (Male, Female, Others) |
| `phone` | String | No | 10-digit phone number only |
| `loanAccNumber` | String | Yes | Unique loan account number |
| `uniqueIdentityNumber` | String | No | Unique identity number |
| `loanAmount` | Double | No | Total loan amount |
| `outstanding` | Double | No | Outstanding amount |
| `emiAmount` | Double | No | EMI amount |
| `interestOutstanding` | Double | No | Interest outstanding amount |
| `dpd` | Integer | No | Days past due |
| `disbursedDate` | Date | No | Loan disbursed date |
| `agreementDate` | Date | No | Agreement date |
| `maturityDate` | Date | No | Maturity date |
| `emiBounceDate` | Date | No | EMI bounce date |
| `address` | String | No | Contact address |
| `district` | String | No | District (3-50 alphabets only) |
| `city` | String | No | City (3-50 alphabets only) |
| `state` | String | No | State |
| `pin` | Integer | No | 6-digit PIN code |
| `caseStage` | String | No | Case stage name (e.g., Pre-Litigation, Litigation) |
| `caseCategory` | String | No | Case category/sub-stage name |
| `steps` | String | No | Engagement steps |
| `caseStatus` | String | No | Case status |
| `status` | String | No | Contact status |
| `referenceId` | String | No | Reference ID |
| `nameOftheBank` | String | No | Name of the bank |
| `modeOfDispatch` | String | No | Mode of dispatch |
| `panNo` | String | No | PAN number |
| `aadharNo` | String | No | Aadhaar number |
| `bankAccountNo` | String | No | Bank account number |
| `consignmentNo` | String | No | Consignment number |
| `agentUser` | String | No | Assigned agent user |
| `orgUser` | String | No | Organization user |
| `customField` | Object | No | Custom fields key-value pairs |
| `tags` | Array | No | List of tag names |
| `consignmentNos` | Array | No | List of consignment numbers |

---

### 3.2 Get Contact by ID

Retrieves a single contact by its ID.

**Endpoint:** `GET https://api.legodesk.com/case/rest/contact/get/{contactId}`

**Authorization:** ADMIN_USER or SUB_USER with READ_CONTACT permission

**cURL:**

```bash
curl -X GET 'https://api.legodesk.com/case/rest/contact/get/65a1b2c3d4e5f6g7h8i9j0k1' \
  -H 'Authorization: Bearer <jwt_token>'
```

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `contactId` | String | Yes | MongoDB ObjectId of the contact |

**Response (200 OK):**

```json
{
  "id": "65a1b2c3d4e5f6g7h8i9j0k1",
  "firstName": "John",
  "lastName": "Doe",
  "name": "John Doe",
  "email": "john.doe@example.com",
  "gender": "Male",
  "phone": "9876543210",
  "loanAccNumber": "LN-2024-001234",
  "uniqueIdentityNumber": "UID123456",
  "loanAmount": 200000.00,
  "outstanding": 175000.00,
  "emiAmount": 15000.00,
  "interestOutstanding": 25000.00,
  "dpd": 90,
  "disbursedDate": "2025-01-01T00:00:00.000Z",
  "agreementDate": "2025-01-01T00:00:00.000Z",
  "maturityDate": "2027-01-01T00:00:00.000Z",
  "emiBounceDate": "2025-12-15T00:00:00.000Z",
  "address": "123 Main Street",
  "district": "Central Delhi",
  "city": "New Delhi",
  "state": "Delhi",
  "pin": 110001,
  "caseStage": "Pre-Litigation",
  "caseCategory": "Soft Notice",
  "steps": "Email Sent",
  "caseStatus": "Active",
  "status": "PENDING",
  "referenceId": "REF-2024-001234",
  "nameOftheBank": "State Bank of India",
  "customField": {
    "cf_custom_field_1": "Value 1",
    "cf_custom_field_2": "Value 2"
  },
  "tags": ["Priority", "VIP"],
  "createdAt": "2026-01-13T10:30:00.000Z",
  "updatedAt": "2026-01-13T10:30:00.000Z",
  "userId": 1001,
  "createdBy": 1001,
  "softDelete": false
}
```

---

### 3.3 Delete Contact

Deletes a contact by its ID.

**Endpoint:** `DELETE https://api.legodesk.com/case/rest/contact/delete/{contactId}`

**Authorization:** ADMIN_USER or SUB_USER with DELETE_CONTACT permission

**cURL:**

```bash
curl -X DELETE 'https://api.legodesk.com/case/rest/contact/delete/65a1b2c3d4e5f6g7h8i9j0k1' \
  -H 'Authorization: Bearer <jwt_token>'
```

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `contactId` | String | Yes | MongoDB ObjectId of the contact |

**Response (200 OK):**

```json
{
  "status": "success",
  "message": "Contact deleted successfully",
  "id": "65a1b2c3d4e5f6g7h8i9j0k1"
}
```

---

### 3.4 Get All Contacts (Paginated)

Retrieves a paginated list of contacts.

**Endpoint:** `POST https://api.legodesk.com/case/rest/contact/get/all`

**Authorization:** ADMIN_USER or SUB_USER with READ_CONTACT permission

**cURL:**

```bash
curl -X POST 'https://api.legodesk.com/case/rest/contact/get/all?page=0&size=20' \
  -H 'Authorization: Bearer <jwt_token>' \
  -H 'Content-Type: application/json' \
  -d '{
    "searchText": "John",
    "caseStage": "Pre-Litigation"
  }'
```

**Query Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `page` | Integer | No | 0 | Page number (0-indexed) |
| `size` | Integer | No | 20 | Number of records per page |

**Request Body (Filter):**

```json
{
  "searchText": "John",
  "tags": ["Priority"],
  "dpdFrom": 30,
  "dpdTo": 120,
  "outstandingFrom": 100000,
  "outstandingTo": 500000
}
```

**Response (200 OK):**

```json
{
  "content": [
    {
      "id": "65a1b2c3d4e5f6g7h8i9j0k1",
      "firstName": "John",
      "lastName": "Doe",
      "phone": "9876543210",
      "loanAccNumber": "LN-2024-001234",
      "loanAmount": 200000.00,
      "outstanding": 175000.00,
      "dpd": 90
    }
  ],
  "totalElements": 150,
  "totalPages": 8,
  "number": 0,
  "size": 20,
  "first": true,
  "last": false
}
```

---

### 3.5 Add/Update Tags

Updates tags for a contact.

**Endpoint:** `PUT https://api.legodesk.com/case/rest/contact/add/update/tags`

**Authorization:** ADMIN_USER or SUB_USER with WRITE_CONTACT permission

**cURL:**

```bash
curl -X PUT 'https://api.legodesk.com/case/rest/contact/add/update/tags' \
  -H 'Authorization: Bearer <jwt_token>' \
  -H 'Content-Type: application/json' \
  -d '{
    "contactId": "65a1b2c3d4e5f6g7h8i9j0k1",
    "tags": ["Priority", "VIP", "Follow-up"]
  }'
```

**Request Body:**

```json
{
  "contactId": "65a1b2c3d4e5f6g7h8i9j0k1",
  "tags": ["Priority", "VIP", "Follow-up"]
}
```

**Response (200 OK):**

```json
{
  "status": "success",
  "message": "Tags updated successfully",
  "tags": ["Priority", "VIP", "Follow-up"]
}
```

---

### 3.6 Add/Update Segment

Updates segment for a contact.

**Endpoint:** `PUT https://api.legodesk.com/case/rest/contact/add/update/segment`

**Authorization:** ADMIN_USER or SUB_USER with WRITE_CONTACT permission

**cURL:**

```bash
curl -X PUT 'https://api.legodesk.com/case/rest/contact/add/update/segment' \
  -H 'Authorization: Bearer <jwt_token>' \
  -H 'Content-Type: application/json' \
  -d '{
    "contactId": "65a1b2c3d4e5f6g7h8i9j0k1",
    "segment": "High Value"
  }'
```

**Request Body:**

```json
{
  "contactId": "65a1b2c3d4e5f6g7h8i9j0k1",
  "segment": "High Value"
}
```

**Response (200 OK):**

```json
{
  "status": "success",
  "message": "Segment updated successfully",
  "segment": "High Value"
}
```

---

## 4. Custom Field APIs

Custom fields allow you to add dynamic fields to contacts based on your business requirements.

### 4.1 Create Custom Field

Creates a new custom field.

**Endpoint:** `POST https://api.legodesk.com/case/rest/contact/custom/generate/field`

**Authorization:** ADMIN_USER only

**cURL:**

```bash
curl -X POST 'https://api.legodesk.com/case/rest/contact/custom/generate/field' \
  -H 'Authorization: Bearer <jwt_token>' \
  -H 'Content-Type: application/json' \
  -d '{
    "label": "Property Address",
    "field": "cf_property_address",
    "type": "text",
    "groupId": "65b2c3d4e5f6g7h8i9j0k1l2",
    "required": false,
    "visible": true,
    "position": 1
  }'
```

**Request Body:**

```json
{
  "label": "Property Address",
  "field": "cf_property_address",
  "type": "text",
  "groupId": "65b2c3d4e5f6g7h8i9j0k1l2",
  "required": false,
  "visible": true,
  "position": 1,
  "placeholder": "Enter property address",
  "helpText": "Full address of the collateral property",
  "option": []
}
```

**Field Types:**

| Type | Description | Option Required |
|------|-------------|-----------------|
| `text` | Single line text input | No |
| `textarea` | Multi-line text input | No |
| `number` | Numeric input | No |
| `date` | Date picker | No |
| `select` | Dropdown selection | Yes |
| `multiselect` | Multiple selection | Yes |
| `checkbox` | Boolean checkbox | No |

**Request Body with Dropdown Options:**

```json
{
  "label": "Property Type",
  "field": "cf_property_type",
  "type": "select",
  "groupId": "65b2c3d4e5f6g7h8i9j0k1l2",
  "required": true,
  "visible": true,
  "position": 2,
  "placeholder": "Select property type",
  "helpText": "Type of collateral property",
  "option": [
    {"label": "Residential", "value": "residential"},
    {"label": "Commercial", "value": "commercial"},
    {"label": "Industrial", "value": "industrial"},
    {"label": "Land", "value": "land"}
  ]
}
```

**Response (200 OK):**

```json
{
  "id": "65c3d4e5f6g7h8i9j0k1l2m3",
  "label": "Property Type",
  "field": "cf_property_type",
  "type": "select",
  "groupId": "65b2c3d4e5f6g7h8i9j0k1l2",
  "required": true,
  "visible": true,
  "position": 2,
  "createdAt": "2026-01-13T10:30:00.000Z",
  "updatedAt": "2026-01-13T10:30:00.000Z",
  "createdBy": 1001
}
```

---

### 4.2 Update Custom Field

Updates an existing custom field.

**Endpoint:** `PUT https://api.legodesk.com/case/rest/contact/custom/update/field/{customFieldId}`

**Authorization:** ADMIN_USER only

**cURL:**

```bash
curl -X PUT 'https://api.legodesk.com/case/rest/contact/custom/update/field/65c3d4e5f6g7h8i9j0k1l2m3' \
  -H 'Authorization: Bearer <jwt_token>' \
  -H 'Content-Type: application/json' \
  -d '{
    "label": "Property Address (Updated)",
    "type": "textarea",
    "required": true,
    "visible": true,
    "position": 1,
    "placeholder": "Enter complete property address",
    "helpText": "Full address including landmark"
  }'
```

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `customFieldId` | String | Yes | ID of the custom field to update |

**Request Body:**

```json
{
  "label": "Property Address (Updated)",
  "type": "textarea",
  "required": true,
  "visible": true,
  "position": 1,
  "placeholder": "Enter complete property address",
  "helpText": "Full address including landmark"
}
```

**Response (200 OK):**

```json
{
  "id": "65c3d4e5f6g7h8i9j0k1l2m3",
  "label": "Property Address (Updated)",
  "field": "cf_property_address",
  "type": "textarea",
  "required": true,
  "visible": true,
  "position": 1,
  "updatedAt": "2026-01-13T11:00:00.000Z",
  "lastModifyBy": 1001
}
```

---

### 4.3 Get All Custom Fields

Retrieves all custom fields for the organization.

**Endpoint:** `GET https://api.legodesk.com/case/rest/contact/custom/get/fields`

**Authorization:** ADMIN_USER only

**cURL:**

```bash
curl -X GET 'https://api.legodesk.com/case/rest/contact/custom/get/fields' \
  -H 'Authorization: Bearer <jwt_token>'
```

**Response (200 OK):**

```json
[
  {
    "id": "65c3d4e5f6g7h8i9j0k1l2m3",
    "label": "Property Address",
    "field": "cf_property_address",
    "type": "text",
    "groupId": "65b2c3d4e5f6g7h8i9j0k1l2",
    "required": false,
    "visible": true,
    "position": 1,
    "createdAt": "2026-01-13T10:30:00.000Z"
  },
  {
    "id": "65c3d4e5f6g7h8i9j0k1l2m4",
    "label": "Property Type",
    "field": "cf_property_type",
    "type": "select",
    "groupId": "65b2c3d4e5f6g7h8i9j0k1l2",
    "required": true,
    "visible": true,
    "position": 2,
    "option": [
      {"label": "Residential", "value": "residential"},
      {"label": "Commercial", "value": "commercial"}
    ],
    "createdAt": "2026-01-13T10:35:00.000Z"
  }
]
```

---

### 4.4 Get Custom Field by ID

Retrieves a specific custom field by ID.

**Endpoint:** `GET https://api.legodesk.com/case/rest/contact/custom/get/field/by/{id}`

**Authorization:** ADMIN_USER only

**cURL:**

```bash
curl -X GET 'https://api.legodesk.com/case/rest/contact/custom/get/field/by/65c3d4e5f6g7h8i9j0k1l2m3' \
  -H 'Authorization: Bearer <jwt_token>'
```

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | String | Yes | Custom field ID |

**Response (200 OK):**

```json
{
  "id": "65c3d4e5f6g7h8i9j0k1l2m3",
  "label": "Property Address",
  "field": "cf_property_address",
  "type": "text",
  "groupId": "65b2c3d4e5f6g7h8i9j0k1l2",
  "groupInfo": {
    "id": "65b2c3d4e5f6g7h8i9j0k1l2",
    "name": "Property Details",
    "description": "Collateral property information"
  },
  "required": false,
  "visible": true,
  "position": 1
}
```

---

### 4.5 Delete Custom Field

Deletes a custom field.

**Endpoint:** `DELETE https://api.legodesk.com/case/rest/contact/custom/delete/field/{customFieldId}`

**Authorization:** ADMIN_USER only

**cURL:**

```bash
curl -X DELETE 'https://api.legodesk.com/case/rest/contact/custom/delete/field/65c3d4e5f6g7h8i9j0k1l2m3' \
  -H 'Authorization: Bearer <jwt_token>'
```

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `customFieldId` | String | Yes | ID of the custom field to delete |

**Response (200 OK):**

```json
true
```

---

### 4.6 Save Multiple Custom Fields

Saves multiple custom fields at once.

**Endpoint:** `POST https://api.legodesk.com/case/rest/contact/custom/save/fields`

**Authorization:** ADMIN_USER only

**cURL:**

```bash
curl -X POST 'https://api.legodesk.com/case/rest/contact/custom/save/fields' \
  -H 'Authorization: Bearer <jwt_token>' \
  -H 'Content-Type: application/json' \
  -d '[
    {"id": "65c3d4e5f6g7h8i9j0k1l2m3", "label": "Property Address", "position": 1},
    {"id": "65c3d4e5f6g7h8i9j0k1l2m4", "label": "Property Type", "position": 2}
  ]'
```

**Request Body:**

```json
[
  {
    "id": "65c3d4e5f6g7h8i9j0k1l2m3",
    "label": "Property Address",
    "field": "cf_property_address",
    "type": "text",
    "groupId": "65b2c3d4e5f6g7h8i9j0k1l2",
    "position": 1
  },
  {
    "id": "65c3d4e5f6g7h8i9j0k1l2m4",
    "label": "Property Type",
    "field": "cf_property_type",
    "type": "select",
    "groupId": "65b2c3d4e5f6g7h8i9j0k1l2",
    "position": 2
  }
]
```

**Response (200 OK):**

```
(No content - HTTP 200)
```

---

## 5. Custom Field Group APIs

Groups help organize custom fields into logical sections.

### 5.1 Create/Update Custom Field Group

Creates a new group or updates an existing one.

**Endpoint:** `POST https://api.legodesk.com/case/rest/contact/custom/generate/groups`

**Authorization:** ADMIN_USER only

**cURL:**

```bash
curl -X POST 'https://api.legodesk.com/case/rest/contact/custom/generate/groups' \
  -H 'Authorization: Bearer <jwt_token>' \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "Property Details",
    "description": "Collateral property information",
    "caseStageId": "65a1b2c3d4e5f6g7h8i9j0k1"
  }'
```

**Request Body:**

```json
{
  "id": null,
  "name": "Property Details",
  "description": "Collateral property information",
  "caseStageId": "65a1b2c3d4e5f6g7h8i9j0k1",
  "subStageId": "65a1b2c3d4e5f6g7h8i9j0k2"
}
```

**Field Descriptions:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | String | No | Group ID (null for create, provide for update) |
| `name` | String | Yes | Display name of the group |
| `description` | String | No | Description of the group |
| `caseStageId` | String | No | Link group to specific case stage |
| `subStageId` | String | No | Link group to specific sub-stage |

**Response (200 OK):**

```json
{
  "id": "65b2c3d4e5f6g7h8i9j0k1l2",
  "name": "Property Details",
  "description": "Collateral property information",
  "caseStageId": "65a1b2c3d4e5f6g7h8i9j0k1",
  "subStageId": "65a1b2c3d4e5f6g7h8i9j0k2",
  "createdAt": "2026-01-13T10:30:00.000Z",
  "updatedAt": "2026-01-13T10:30:00.000Z"
}
```

---

### 5.2 Get All Groups

Retrieves all custom field groups.

**Endpoint:** `GET https://api.legodesk.com/case/rest/contact/custom/get/groups`

**Authorization:** ADMIN_USER only

**cURL:**

```bash
curl -X GET 'https://api.legodesk.com/case/rest/contact/custom/get/groups' \
  -H 'Authorization: Bearer <jwt_token>'
```

**Response (200 OK):**

```json
[
  {
    "id": "65b2c3d4e5f6g7h8i9j0k1l2",
    "name": "Property Details",
    "description": "Collateral property information",
    "caseStageId": "65a1b2c3d4e5f6g7h8i9j0k1",
    "subStageId": null,
    "createdAt": "2026-01-13T10:30:00.000Z"
  },
  {
    "id": "65b2c3d4e5f6g7h8i9j0k1l3",
    "name": "Guarantor Details",
    "description": "Guarantor and co-applicant information",
    "caseStageId": null,
    "subStageId": null,
    "createdAt": "2026-01-13T10:35:00.000Z"
  }
]
```

---

### 5.3 Get Group by ID

Retrieves a specific group by ID.

**Endpoint:** `GET https://api.legodesk.com/case/rest/contact/custom/get/groups/{groupId}`

**Authorization:** ADMIN_USER only

**cURL:**

```bash
curl -X GET 'https://api.legodesk.com/case/rest/contact/custom/get/groups/65b2c3d4e5f6g7h8i9j0k1l2' \
  -H 'Authorization: Bearer <jwt_token>'
```

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `groupId` | String | Yes | Group ID |

**Response (200 OK):**

```json
{
  "id": "65b2c3d4e5f6g7h8i9j0k1l2",
  "name": "Property Details",
  "description": "Collateral property information",
  "caseStageId": "65a1b2c3d4e5f6g7h8i9j0k1",
  "subStageId": null,
  "createdAt": "2026-01-13T10:30:00.000Z",
  "updatedAt": "2026-01-13T10:30:00.000Z"
}
```

---

### 5.4 Get Groups with Fields

Retrieves all groups along with their associated custom fields.

**Endpoint:** `GET https://api.legodesk.com/case/rest/contact/custom/fields/with/groups`

**Authorization:** ADMIN_USER or SUB_USER with READ_CONTACT permission

**cURL:**

```bash
curl -X GET 'https://api.legodesk.com/case/rest/contact/custom/fields/with/groups' \
  -H 'Authorization: Bearer <jwt_token>'
```

**Response (200 OK):**

```json
[
  {
    "id": "65b2c3d4e5f6g7h8i9j0k1l2",
    "name": "Property Details",
    "description": "Collateral property information",
    "fields": [
      {
        "id": "65c3d4e5f6g7h8i9j0k1l2m3",
        "label": "Property Address",
        "field": "cf_property_address",
        "type": "text",
        "required": false,
        "visible": true,
        "position": 1
      },
      {
        "id": "65c3d4e5f6g7h8i9j0k1l2m4",
        "label": "Property Type",
        "field": "cf_property_type",
        "type": "select",
        "required": true,
        "visible": true,
        "position": 2,
        "option": [
          {"label": "Residential", "value": "residential"},
          {"label": "Commercial", "value": "commercial"}
        ]
      }
    ]
  },
  {
    "id": "65b2c3d4e5f6g7h8i9j0k1l3",
    "name": "Guarantor Details",
    "description": "Guarantor and co-applicant information",
    "fields": [
      {
        "id": "65c3d4e5f6g7h8i9j0k1l2m5",
        "label": "Guarantor Name",
        "field": "cf_guarantor_name",
        "type": "text",
        "required": true,
        "visible": true,
        "position": 1
      }
    ]
  }
]
```

---

### 5.5 Delete Group

Deletes a custom field group.

**Endpoint:** `DELETE https://api.legodesk.com/case/rest/contact/custom/delete/group/{groupId}`

**Authorization:** ADMIN_USER only

**cURL:**

```bash
curl -X DELETE 'https://api.legodesk.com/case/rest/contact/custom/delete/group/65b2c3d4e5f6g7h8i9j0k1l2' \
  -H 'Authorization: Bearer <jwt_token>'
```

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `groupId` | String | Yes | ID of the group to delete |

**Response (200 OK):**

```json
{
  "status": "success",
  "message": "Group deleted successfully",
  "deletedFieldsCount": 5
}
```

> **Note:** Deleting a group will also delete all custom fields associated with it.

---

## 6. Case Stage & SubStage APIs

Case stages represent the lifecycle phases of a contact/case, while sub-stages provide granular tracking within each stage.

### 6.1 Get All Stages with SubStages (V2)

Retrieves all case stages along with their sub-stages and engagement steps.

**Endpoint:** `GET https://api.legodesk.com/case/rest/contact/case/setting/get/v2/caseStage/with/substage`

**Authorization:** All authenticated users

**cURL:**

```bash
curl -X GET 'https://api.legodesk.com/case/rest/contact/case/setting/get/v2/caseStage/with/substage' \
  -H 'Authorization: Bearer <jwt_token>'
```

**Response (200 OK):**

```json
[
  {
    "id": "65a1b2c3d4e5f6g7h8i9j0k1",
    "caseStage": "Pre-Litigation",
    "internalName": "pre_litigation",
    "description": "Early stage collection activities",
    "visible": true,
    "subStages": [
      {
        "id": "65a1b2c3d4e5f6g7h8i9j0k2",
        "caseSubStage": "Soft Notice",
        "internalName": "soft_notice",
        "caseStageId": "65a1b2c3d4e5f6g7h8i9j0k1",
        "caseStageName": "Pre-Litigation",
        "visible": true,
        "type": "notice",
        "engagementStepsList": [
          {
            "id": "65d4e5f6g7h8i9j0k1l2m3n4",
            "engagementSteps": "Email Sent",
            "internalName": "email_sent",
            "visible": true
          },
          {
            "id": "65d4e5f6g7h8i9j0k1l2m3n5",
            "engagementSteps": "SMS Sent",
            "internalName": "sms_sent",
            "visible": true
          }
        ]
      },
      {
        "id": "65a1b2c3d4e5f6g7h8i9j0k3",
        "caseSubStage": "Hard Notice",
        "internalName": "hard_notice",
        "caseStageId": "65a1b2c3d4e5f6g7h8i9j0k1",
        "caseStageName": "Pre-Litigation",
        "visible": true,
        "type": "notice",
        "engagementStepsList": []
      },
      {
        "id": "65a1b2c3d4e5f6g7h8i9j0k4",
        "caseSubStage": "Legal Notice",
        "internalName": "legal_notice",
        "caseStageId": "65a1b2c3d4e5f6g7h8i9j0k1",
        "caseStageName": "Pre-Litigation",
        "visible": true,
        "type": "notice",
        "engagementStepsList": []
      }
    ]
  },
  {
    "id": "65a1b2c3d4e5f6g7h8i9j0k5",
    "caseStage": "Litigation",
    "internalName": "litigation",
    "description": "Legal proceedings stage",
    "visible": true,
    "subStages": [
      {
        "id": "65a1b2c3d4e5f6g7h8i9j0k6",
        "caseSubStage": "Case Filed",
        "internalName": "case_filed",
        "caseStageId": "65a1b2c3d4e5f6g7h8i9j0k5",
        "caseStageName": "Litigation",
        "visible": true,
        "type": "court"
      }
    ]
  }
]
```

---

### 6.2 Get All Stages

Retrieves all case stages (without sub-stages).

**Endpoint:** `GET https://api.legodesk.com/case/rest/contact/case/setting/get/all/stages`

**Authorization:** All authenticated users

**cURL:**

```bash
curl -X GET 'https://api.legodesk.com/case/rest/contact/case/setting/get/all/stages' \
  -H 'Authorization: Bearer <jwt_token>'
```

**Response (200 OK):**

```json
[
  {
    "id": "65a1b2c3d4e5f6g7h8i9j0k1",
    "caseStage": "Pre-Litigation",
    "internalName": "pre_litigation",
    "description": "Early stage collection activities",
    "visible": true,
    "order": 1,
    "createdAt": "2026-01-01T00:00:00.000Z"
  },
  {
    "id": "65a1b2c3d4e5f6g7h8i9j0k5",
    "caseStage": "Litigation",
    "internalName": "litigation",
    "description": "Legal proceedings stage",
    "visible": true,
    "order": 2,
    "createdAt": "2026-01-01T00:00:00.000Z"
  },
  {
    "id": "65a1b2c3d4e5f6g7h8i9j0k7",
    "caseStage": "Closed",
    "internalName": "closed",
    "description": "Case completed or settled",
    "visible": true,
    "order": 3,
    "createdAt": "2026-01-01T00:00:00.000Z"
  }
]
```

---

### 6.3 Get SubStages by Stage ID

Retrieves all sub-stages for a specific case stage.

**Endpoint:** `GET https://api.legodesk.com/case/rest/contact/case/setting/get/all/sub-stages/{caseStageId}`

**Authorization:** All authenticated users

**cURL:**

```bash
curl -X GET 'https://api.legodesk.com/case/rest/contact/case/setting/get/all/sub-stages/65a1b2c3d4e5f6g7h8i9j0k1?searchText=notice' \
  -H 'Authorization: Bearer <jwt_token>'
```

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `caseStageId` | String | Yes | ID of the parent case stage |

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `searchText` | String | No | Filter sub-stages by name |

**Response (200 OK):**

```json
[
  {
    "id": "65a1b2c3d4e5f6g7h8i9j0k2",
    "caseSubStage": "Soft Notice",
    "internalName": "soft_notice",
    "caseStageId": "65a1b2c3d4e5f6g7h8i9j0k1",
    "caseStageName": "Pre-Litigation",
    "visible": true,
    "type": "notice",
    "createdAt": "2026-01-01T00:00:00.000Z"
  },
  {
    "id": "65a1b2c3d4e5f6g7h8i9j0k3",
    "caseSubStage": "Hard Notice",
    "internalName": "hard_notice",
    "caseStageId": "65a1b2c3d4e5f6g7h8i9j0k1",
    "caseStageName": "Pre-Litigation",
    "visible": true,
    "type": "notice",
    "createdAt": "2026-01-01T00:00:00.000Z"
  }
]
```

---

### 6.4 Create/Update SubStage

Creates a new sub-stage or updates an existing one.

**Endpoint:** `POST https://api.legodesk.com/case/rest/contact/case/setting/save/or/update/sub-stage`

**Authorization:** All authenticated users

**cURL:**

```bash
curl -X POST 'https://api.legodesk.com/case/rest/contact/case/setting/save/or/update/sub-stage' \
  -H 'Authorization: Bearer <jwt_token>' \
  -H 'Content-Type: application/json' \
  -d '{
    "id": null,
    "caseSubStage": "Legal Demand Notice",
    "internalName": "legal_demand_notice",
    "caseStageId": "65a1b2c3d4e5f6g7h8i9j0k1",
    "visible": true,
    "type": "notice"
  }'
```

**Request Body:**

```json
{
  "id": null,
  "caseSubStage": "Legal Demand Notice",
  "internalName": "legal_demand_notice",
  "caseStageId": "65a1b2c3d4e5f6g7h8i9j0k1",
  "visible": true,
  "type": "notice"
}
```

**Field Descriptions:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | String | No | SubStage ID (null for create, provide for update) |
| `caseSubStage` | String | Yes | Display name of the sub-stage |
| `internalName` | String | Yes | Internal identifier (snake_case) |
| `caseStageId` | String | Yes | Parent case stage ID |
| `visible` | Boolean | No | Whether sub-stage is visible (default: true) |
| `type` | String | No | Category type (e.g., "notice", "court", "settlement") |

**Response (200 OK):**

```json
{
  "id": "65a1b2c3d4e5f6g7h8i9j0k8",
  "caseSubStage": "Legal Demand Notice",
  "internalName": "legal_demand_notice",
  "caseStageId": "65a1b2c3d4e5f6g7h8i9j0k1",
  "caseStageName": "Pre-Litigation",
  "visible": true,
  "type": "notice",
  "createdAt": "2026-01-13T10:30:00.000Z"
}
```

---

### 6.5 Toggle SubStage Visibility

Toggles the enabled/visible status of a sub-stage.

**Endpoint:** `PUT https://api.legodesk.com/case/rest/contact/case/setting/sub-stage/toggle/{id}`

**Authorization:** All authenticated users

**cURL:**

```bash
curl -X PUT 'https://api.legodesk.com/case/rest/contact/case/setting/sub-stage/toggle/65a1b2c3d4e5f6g7h8i9j0k2' \
  -H 'Authorization: Bearer <jwt_token>'
```

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | String | Yes | SubStage ID |

**Response (200 OK):**

```json
{
  "id": "65a1b2c3d4e5f6g7h8i9j0k2",
  "caseSubStage": "Soft Notice",
  "visible": false,
  "updatedAt": "2026-01-13T11:00:00.000Z"
}
```

---

### 6.6 Delete SubStage

Deletes a sub-stage.

**Endpoint:** `DELETE https://api.legodesk.com/case/rest/contact/case/setting/delete/sub-stage/{id}`

**Authorization:** All authenticated users

**cURL:**

```bash
curl -X DELETE 'https://api.legodesk.com/case/rest/contact/case/setting/delete/sub-stage/65a1b2c3d4e5f6g7h8i9j0k2' \
  -H 'Authorization: Bearer <jwt_token>'
```

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | String | Yes | SubStage ID to delete |

**Response (200 OK):**

```json
{
  "status": "success",
  "message": "SubStage deleted successfully",
  "id": "65a1b2c3d4e5f6g7h8i9j0k2"
}
```

---

### 6.7 Delete SubStage V2

Enhanced delete with additional cleanup operations.

**Endpoint:** `DELETE https://api.legodesk.com/case/rest/contact/case/setting/delete/v2/sub-stage/{id}`

**Authorization:** All authenticated users

**cURL:**

```bash
curl -X DELETE 'https://api.legodesk.com/case/rest/contact/case/setting/delete/v2/sub-stage/65a1b2c3d4e5f6g7h8i9j0k2' \
  -H 'Authorization: Bearer <jwt_token>'
```

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | String | Yes | SubStage ID to delete |

**Response (200 OK):**

```json
{
  "status": "success",
  "message": "SubStage and related data deleted successfully",
  "id": "65a1b2c3d4e5f6g7h8i9j0k2",
  "relatedGroupsDeleted": 2,
  "relatedFieldsDeleted": 5
}
```

---

### 6.8 Toggle Engagement Step Visibility

Toggles the enabled/visible status of an engagement step.

**Endpoint:** `PUT https://api.legodesk.com/case/rest/contact/case/setting/engagement/step/toggle/{id}`

**Authorization:** All authenticated users

**cURL:**

```bash
curl -X PUT 'https://api.legodesk.com/case/rest/contact/case/setting/engagement/step/toggle/65d4e5f6g7h8i9j0k1l2m3n4' \
  -H 'Authorization: Bearer <jwt_token>'
```

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | String | Yes | Engagement step ID |

**Response (200 OK):**

```json
{
  "id": "65d4e5f6g7h8i9j0k1l2m3n4",
  "engagementSteps": "Email Sent",
  "internalName": "email_sent",
  "visible": false,
  "updatedAt": "2026-01-13T11:00:00.000Z"
}
```

---

## 7. Bulk Upload APIs

### 7.1 Bulk Upload Contacts

Uploads multiple contacts from a file.

**Endpoint:** `POST https://api.legodesk.com/case/rest/contact/save/bulk/{userId}`

**Authorization:** ADMIN_USER or SUB_USER with WRITE_CONTACT permission

**cURL:**

```bash
curl -X POST 'https://api.legodesk.com/case/rest/contact/save/bulk/1001' \
  -H 'Authorization: Bearer <jwt_token>' \
  -F 'file=@/path/to/contacts.xlsx' \
  -F 'fieldMapping={"A":"firstName","B":"lastName","C":"email","D":"phone","E":"loanAccNumber","F":"totalOutstanding","G":"dpd","H":"caseStage","I":"subStage"}'
```

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `userId` | Integer | Yes | User ID performing the upload |

**Content-Type:** `multipart/form-data`

**Form Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `file` | File | Yes | Excel/CSV file containing contacts |
| `fieldMapping` | JSON | Yes | Mapping of file columns to contact fields |

**Field Mapping Example:**

```json
{
  "A": "firstName",
  "B": "lastName",
  "C": "email",
  "D": "phone",
  "E": "loanAccNumber",
  "F": "totalOutstanding",
  "G": "dpd",
  "H": "caseStage",
  "I": "subStage",
  "J": "cf_property_address",
  "K": "cf_property_type"
}
```

**Response (200 OK):**

```json
{
  "status": "success",
  "message": "Bulk upload initiated",
  "sessionId": "upload_65e5f6g7h8i9j0k1l2m3n4o5",
  "totalRecords": 1500,
  "validRecords": 1485,
  "invalidRecords": 15,
  "estimatedTime": "2 minutes"
}
```

---

### 7.2 Save Custom Fields for Contact

Saves custom field values for a contact.

**Endpoint:** `POST https://api.legodesk.com/case/rest/contact/save/custom/field`

**Authorization:** ADMIN_USER or SUB_USER with WRITE_CONTACT permission

**cURL:**

```bash
curl -X POST 'https://api.legodesk.com/case/rest/contact/save/custom/field' \
  -H 'Authorization: Bearer <jwt_token>' \
  -H 'Content-Type: application/json' \
  -d '{
    "contactId": "65a1b2c3d4e5f6g7h8i9j0k1",
    "customField": {
      "cf_property_address": "123 Main Street, New Delhi",
      "cf_property_type": "residential",
      "cf_guarantor_name": "Jane Doe",
      "cf_guarantor_phone": "9876543211"
    }
  }'
```

**Request Body:**

```json
{
  "contactId": "65a1b2c3d4e5f6g7h8i9j0k1",
  "customField": {
    "cf_property_address": "123 Main Street, New Delhi",
    "cf_property_type": "residential",
    "cf_guarantor_name": "Jane Doe",
    "cf_guarantor_phone": "9876543211"
  }
}
```

**Response (200 OK):**

```json
{
  "status": "success",
  "message": "Custom fields saved successfully",
  "contactId": "65a1b2c3d4e5f6g7h8i9j0k1",
  "updatedFields": ["cf_property_address", "cf_property_type", "cf_guarantor_name", "cf_guarantor_phone"]
}
```

---

## 8. Error Codes

| HTTP Code | Error | Description |
|-----------|-------|-------------|
| 400 | Bad Request | Invalid request body or parameters |
| 401 | Unauthorized | Missing or invalid authentication token |
| 403 | Forbidden | User lacks required permissions |
| 404 | Not Found | Resource not found |
| 409 | Conflict | Duplicate resource (e.g., loan account number) |
| 422 | Unprocessable Entity | Validation error |
| 500 | Internal Server Error | Server-side error |

**Error Response Format:**

```json
{
  "timestamp": "2026-01-13T10:30:00.000Z",
  "status": 400,
  "error": "Bad Request",
  "message": "Loan account number is required",
  "path": "/rest/contact/save"
}
```

---

## 9. Mobile App - Login APIs

These APIs are used by the Legodesk Mobile App for agent/admin authentication using OTP-based login.

### 9.1 Request OTP

Sends an OTP to the registered phone number for authentication.

**Endpoint:** `POST https://api.legodesk.com/auth/public/otp`

**Authorization:** None (Public API)

**cURL:**

```bash
curl -X POST 'https://api.legodesk.com/auth/public/otp' \
  -H 'Content-Type: application/json' \
  -d '{
    "phone": "9876543210"
  }'
```

**Request Body:**

```json
{
  "phone": "9876543210"
}
```

**Field Descriptions:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `phone` | String | Yes | 10-digit registered phone number |

**Response (200 OK):**

```json
{
  "date": "Mon Jan 13 10:30:00 UTC 2026",
  "phone": "9876543210",
  "otp": "785862",
  "message": "OTP sent Successfully."
}
```

**Error Response (500 - User Not Found):**

```json
{
  "timestamp": "2026-01-13 10:30:00.000",
  "status": 500,
  "error": "User not available for your request, Please do Signup..",
  "message": "User not available for your request, Please do Signup..",
  "path": "/public/otp",
  "errorCode": "SYSTEM_ERROR"
}
```

---

### 9.2 Verify OTP and Login

Verifies the OTP and returns a JWT authentication token.

**Endpoint:** `POST https://api.legodesk.com/auth/public/login`

**Authorization:** None (Public API)

**cURL (OTP Login):**

```bash
curl -X POST 'https://api.legodesk.com/auth/public/login' \
  -H 'Content-Type: application/json' \
  -d '{
    "phone": "9876543210",
    "otp": "785862"
  }'
```

**cURL (Password Login):**

```bash
curl -X POST 'https://api.legodesk.com/auth/public/login' \
  -H 'Content-Type: application/json' \
  -d '{
    "userName": "user@example.com",
    "password": "your_password"
  }'
```

**Request Body (OTP Login):**

```json
{
  "phone": "9876543210",
  "otp": "785862"
}
```

**Request Body (Password Login - Alternative):**

```json
{
  "userName": "user@example.com",
  "password": "your_password"
}
```

**Field Descriptions:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `phone` | String | Yes* | 10-digit phone number (*for OTP login) |
| `otp` | String | Yes* | 6-digit OTP received (*for OTP login) |
| `userName` | String | Yes* | Email/Username (*for password login) |
| `password` | String | Yes* | User password (*for password login) |

**Response (200 OK):**

```json
{
  "authorization": "Bearer eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiI5ODc2NTQzMjEwIiwiZXhwIjoxNzA...",
  "gmailNewUser": false
}
```

> **Note:** The JWT token is also returned in the `Authorization` response header.

**JWT Token Structure:**

The token payload contains:
- `userId`: User's internal ID
- `orgId`: Organization ID
- `username`: Login username/phone
- `authority`: User role (ADMIN_USER, SUB_USER)
- `roles`: List of assigned roles
- `permissions`: List of granted permissions
- `sessionId`: Unique session identifier
- `exp`: Token expiration timestamp

**Error Response (400 - Invalid Credentials):**

```json
{
  "timestamp": "2026-01-13 10:30:00.000",
  "status": 400,
  "error": "Error during authentication phase user user@example.com not found",
  "message": "Login failed due to invalid credentials",
  "path": "/public/login",
  "errorCode": "USER_INVALID"
}
```

**Error Response (500 - Deactivated User):**

```json
{
  "timestamp": "2026-01-13 10:30:00.000",
  "status": 500,
  "error": "Please contact Admin",
  "message": "Please contact Admin",
  "path": "/public/login",
  "errorCode": "DEACTIVATED_USER"
}
```

---

### 9.3 Logout

Invalidates the current session token.

**Endpoint:** `POST https://api.legodesk.com/auth/public/logout`

**Authorization:** Bearer Token (Required)

**cURL:**

```bash
curl -X POST 'https://api.legodesk.com/auth/public/logout' \
  -H 'Authorization: Bearer <jwt_token>'
```

**Response (200 OK):**

```json
{
  "message": "Logged out successfully"
}
```

---

## 10. Mobile App - Agent Contact/Case APIs

These APIs are specifically designed for the Mobile App and are used by field agents to manage their assigned contacts/cases.

### 10.1 Fetch Agent Dashboard

Returns dashboard metrics for the logged-in agent.

**Endpoint:** `GET https://api.legodesk.com/case/rest/agent/contact/dashboard`

**Authorization:** Bearer Token (SUB_USER with READ_CONTACT permission)

**cURL:**

```bash
curl -X GET 'https://api.legodesk.com/case/rest/agent/contact/dashboard' \
  -H 'Authorization: Bearer <jwt_token>'
```

**Response (200 OK):**

```json
{
  "rateOfReturn": 0,
  "sumOfTotalTargetAchievedInCurrentMonth": 0,
  "dailyRecoveryRate": 0,
  "incentiveEarned": 0,
  "sumOfOutstandingForCurrentMonth": 156368,
  "currentMonthContacts": 2
}
```

**Field Descriptions:**

| Field | Type | Description |
|-------|------|-------------|
| `rateOfReturn` | Number | Agent's recovery rate percentage |
| `sumOfTotalTargetAchievedInCurrentMonth` | Number | Total amount recovered this month |
| `dailyRecoveryRate` | Number | Daily average recovery rate |
| `incentiveEarned` | Number | Incentive amount earned |
| `sumOfOutstandingForCurrentMonth` | Number | Total outstanding amount in assigned cases |
| `currentMonthContacts` | Number | Number of contacts assigned this month |

---

### 10.2 Fetch Contacts for Agent

Retrieves paginated list of contacts assigned to the logged-in agent.

**Endpoint:** `GET https://api.legodesk.com/case/rest/agent/contact/fetch/with/segment/search/all`

**Authorization:** Bearer Token (SUB_USER with READ_CONTACT permission)

**cURL:**

```bash
curl -X GET 'https://api.legodesk.com/case/rest/agent/contact/fetch/with/segment/search/all?page=1&size=10&visited=false' \
  -H 'Authorization: Bearer <jwt_token>'
```

**Query Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `page` | Integer | No | 1 | Page number (1-indexed) |
| `size` | Integer | No | 10 | Records per page |
| `segmentId` | String | No | - | Filter by segment ID |
| `visited` | Boolean | No | - | Filter by visit status (true/false) |
| `searchText` | String | No | - | Search by name/phone/loan number |
| `pending` | Boolean | No | - | Filter pending cases |
| `status` | String | No | - | Filter by status (PAID/UNPAID) |

**Example Request:**

```
GET /case/rest/agent/contact/fetch/with/segment/search/all?page=1&size=10&visited=false
```

**Response (200 OK):**

```json
{
  "totalPages": 5,
  "totalItems": 48,
  "currentPage": 1,
  "first": true,
  "last": false,
  "itemsPerPage": 10,
  "pageSize": 10,
  "userInfo": null,
  "items": [
    {
      "id": "659041f873bd0f024cba8d0f",
      "firstName": "John",
      "lastName": "Doe",
      "email": "john.doe@example.com",
      "gender": null,
      "phone": "9876543210",
      "address": "123 Main Street, New Delhi 110001",
      "loanAccNumber": "LN-2024-001234",
      "loanAmount": 325887,
      "outstanding": 24738
    }
  ]
}
```

---

### 10.3 Fetch Segments for Agent

Retrieves all segments available to the agent with contact counts.

**Endpoint:** `GET https://api.legodesk.com/case/rest/agent/contact/fetch/segments`

**Authorization:** Bearer Token (SUB_USER with READ_CONTACT_SEGMENT permission)

**cURL:**

```bash
curl -X GET 'https://api.legodesk.com/case/rest/agent/contact/fetch/segments?page=1&size=20' \
  -H 'Authorization: Bearer <jwt_token>'
```

**Query Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `page` | Integer | No | 1 | Page number |
| `size` | Integer | No | 20 | Records per page |

**Response (200 OK):**

```json
{
  "totalPages": 1,
  "totalItems": 3,
  "currentPage": 1,
  "items": [
    {
      "id": "65eed59c6b09ab2ae2261082",
      "name": "High Priority",
      "contactCount": 15
    },
    {
      "id": "65eed59c6b09ab2ae2261083",
      "name": "Medium Priority",
      "contactCount": 28
    }
  ]
}
```

---

### 10.4 Fetch Contact Details (Group-wise)

Retrieves detailed contact information organized by custom field groups.

**Endpoint:** `GET https://api.legodesk.com/case/rest/agent/contact/get/group/wise/info/{contactId}`

**Authorization:** Bearer Token (SUB_USER with READ_CONTACT permission)

**cURL:**

```bash
curl -X GET 'https://api.legodesk.com/case/rest/agent/contact/get/group/wise/info/659041f873bd0f024cba8d0f' \
  -H 'Authorization: Bearer <jwt_token>'
```

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `contactId` | String | Yes | MongoDB ObjectId of the contact |

**Response (200 OK):**

```json
{
  "firstName": "John",
  "lastName": "Doe",
  "name": null,
  "email": "john.doe@example.com",
  "gender": null,
  "phone": "9876543210",
  "address": "123 Main Street, New Delhi 110001",
  "district": "Central Delhi",
  "city": "New Delhi",
  "state": "Delhi",
  "pin": 110001,
  "customField": {
    "APP_ID": "352442",
    "create_at": "13-01-2026",
    "NBFC_Name": "ABFL",
    "NBFC_FULL_NAME": "Aditya Birla Finance Limited",
    "NBFC_Address": "10th Floor, R-Tech Park, Mumbai",
    "Loan_Amount": "325887",
    "Loan_Agreement_Date": "19/08/2025",
    "EMI_Count_Tenure": "18",
    "DPD": "13",
    "Overdue_Amt": "24738",
    "Collection_Manager_Name": "Manager Name",
    "Manager_Contact_No": "9876543211"
  },
  "loanAccNumber": "LN-2024-001234",
  "loanAmount": 325887,
  "outstanding": 24738,
  "emiAmount": 18649,
  "interestOutstanding": 0,
  "disbursedDate": 1672829364675,
  "agreementDate": 1672829364675,
  "maturityDate": 1702896564675,
  "dpd": null,
  "emiBounceDate": 1699181364675,
  "id": "659041f873bd0f024cba8d0f",
  "updatedAt": 1703998246445,
  "createdAt": 1703952888723,
  "userId": 13,
  "createdBy": 13,
  "softDelete": false,
  "tags": [],
  "tagInformation": []
}
```

---

### 10.5 Fetch Follow-up Contacts

Retrieves contacts scheduled for follow-up, grouped by date.

**Endpoint:** `GET https://api.legodesk.com/case/rest/agent/contact/fetch/followup/cases/date/group`

**Authorization:** Bearer Token (SUB_USER with READ_CONTACT permission)

**cURL:**

```bash
curl -X GET 'https://api.legodesk.com/case/rest/agent/contact/fetch/followup/cases/date/group?monthNumber=1' \
  -H 'Authorization: Bearer <jwt_token>'
```

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `monthNumber` | Integer | Yes | Month number (1-12) |

**Response (200 OK):**

```json
{
  "2026-01-15": [
    {
      "id": "659041f873bd0f024cba8d0f",
      "firstName": "John",
      "lastName": "Doe",
      "phone": "9876543210",
      "loanAccNumber": "LN-2024-001234",
      "outstanding": 24738,
      "followUpTime": "10:00 AM"
    }
  ],
  "2026-01-16": [
    {
      "id": "659041f873bd0f024cba8d10",
      "firstName": "Jane",
      "lastName": "Smith",
      "phone": "9876543211",
      "loanAccNumber": "LN-2024-001235",
      "outstanding": 35000,
      "followUpTime": "02:00 PM"
    }
  ]
}
```

---

### 10.6 Get Custom Fields with Groups (Mobile)

Retrieves all custom field groups with their associated fields for form rendering.

**Endpoint:** `GET https://api.legodesk.com/case/rest/contact/custom/fields/with/groups`

**Authorization:** Bearer Token (SUB_USER with READ_CONTACT permission)

**cURL:**

```bash
curl -X GET 'https://api.legodesk.com/case/rest/contact/custom/fields/with/groups' \
  -H 'Authorization: Bearer <jwt_token>' \
  -H 'Accept: application/json'
```

**Response (200 OK):**

```json
[
  {
    "id": "65b2c3d4e5f6g7h8i9j0k1l2",
    "name": "Loan Details",
    "description": "Primary loan information",
    "fields": [
      {
        "id": "65c3d4e5f6g7h8i9j0k1l2m3",
        "label": "Loan Account Number",
        "field": "loanAccNumber",
        "type": "text",
        "required": true,
        "visible": true,
        "position": 1
      },
      {
        "id": "65c3d4e5f6g7h8i9j0k1l2m4",
        "label": "Outstanding Amount",
        "field": "outstanding",
        "type": "number",
        "required": true,
        "visible": true,
        "position": 2
      }
    ]
  },
  {
    "id": "65b2c3d4e5f6g7h8i9j0k1l3",
    "name": "Property Details",
    "description": "Collateral information",
    "fields": [
      {
        "id": "65c3d4e5f6g7h8i9j0k1l2m5",
        "label": "Property Type",
        "field": "cf_property_type",
        "type": "select",
        "required": false,
        "visible": true,
        "position": 1,
        "option": [
          {"label": "Residential", "value": "residential"},
          {"label": "Commercial", "value": "commercial"}
        ]
      }
    ]
  }
]
```

---

### 10.7 Bookmark Contact

Adds a contact to the agent's bookmarks for quick access.

**Endpoint:** `PUT https://api.legodesk.com/case/rest/agent/contact/update/bookmark/{contactId}/{visibleStatus}`

**Authorization:** Bearer Token (SUB_USER with UPDATE_CONTACT permission)

**cURL:**

```bash
curl -X PUT 'https://api.legodesk.com/case/rest/agent/contact/update/bookmark/659041f873bd0f024cba8d0f/true' \
  -H 'Authorization: Bearer <jwt_token>'
```

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `contactId` | String | Yes | Contact ID to bookmark |
| `visibleStatus` | Boolean | Yes | true = bookmark, false = unbookmark |

**Response (200 OK):**

```json
{
  "status": "success",
  "message": "Contact bookmarked successfully"
}
```

---

### 10.8 Fetch Bookmarked Contacts

Retrieves all contacts bookmarked by the agent.

**Endpoint:** `GET https://api.legodesk.com/case/rest/agent/contact/fetch/bookmarks`

**Authorization:** Bearer Token (SUB_USER with READ_CONTACT permission)

**cURL:**

```bash
curl -X GET 'https://api.legodesk.com/case/rest/agent/contact/fetch/bookmarks' \
  -H 'Authorization: Bearer <jwt_token>'
```

**Response (200 OK):**

```json
{
  "totalPages": 1,
  "totalItems": 3,
  "currentPage": 1,
  "items": [
    {
      "id": "659041f873bd0f024cba8d0f",
      "firstName": "John",
      "lastName": "Doe",
      "phone": "9876543210",
      "loanAccNumber": "LN-2024-001234",
      "outstanding": 24738,
      "bookmarkedAt": "2026-01-13T10:30:00.000Z"
    }
  ]
}
```

---

### 10.9 Submit Comment/Visit Info

Submits a comment, field visit report, call log, or alternative address against a contact.

**Endpoint:** `POST https://api.legodesk.com/case/rest/agent/contact/submit/comment`

**Authorization:** Bearer Token (SUB_USER with UPDATE_CONTACT permission)

**cURL:**

```bash
curl -X POST 'https://api.legodesk.com/case/rest/agent/contact/submit/comment' \
  -H 'Authorization: Bearer <jwt_token>' \
  -H 'Content-Type: application/json' \
  -d '{
    "contactId": "659041f873bd0f024cba8d0f",
    "comment": "Visited the borrower. Promised to pay by end of week.",
    "commentType": "FIELD_VISIT",
    "visitLocation": {
      "latitude": 28.6139,
      "longitude": 77.2090,
      "address": "123 Main Street, New Delhi"
    },
    "followUpDate": "2026-01-20",
    "followUpTime": "10:00",
    "paymentPromiseAmount": 10000,
    "paymentPromiseDate": "2026-01-18"
  }'
```

**Request Body:**

```json
{
  "contactId": "659041f873bd0f024cba8d0f",
  "comment": "Visited the borrower. Promised to pay by end of week.",
  "commentType": "FIELD_VISIT",
  "visitLocation": {
    "latitude": 28.6139,
    "longitude": 77.2090,
    "address": "123 Main Street, New Delhi"
  },
  "followUpDate": "2026-01-20",
  "followUpTime": "10:00",
  "paymentPromiseAmount": 10000,
  "paymentPromiseDate": "2026-01-18"
}
```

**Comment Types:**

| Type | Description |
|------|-------------|
| `COMMENT` | General comment/note |
| `FIELD_VISIT` | Field visit report with location |
| `CALL_LOG` | Phone call summary |
| `ALTERNATIVE_ADDRESS` | New address discovered |

**Response (200 OK):**

```json
{
  "status": "success",
  "message": "Comment submitted successfully",
  "commentId": "65f4g5h6i7j8k9l0m1n2o3p4"
}
```

---

### 10.10 Fetch Contact Comments

Retrieves all comments/activities logged against a contact.

**Endpoint:** `GET https://api.legodesk.com/case/rest/agent/contact/fetch/comments/{contactId}`

**Authorization:** Bearer Token (SUB_USER with READ_CONTACT permission)

**cURL:**

```bash
curl -X GET 'https://api.legodesk.com/case/rest/agent/contact/fetch/comments/659041f873bd0f024cba8d0f' \
  -H 'Authorization: Bearer <jwt_token>'
```

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `contactId` | String | Yes | Contact ID |

**Response (200 OK):**

```json
{
  "comments": [
    {
      "id": "65f4g5h6i7j8k9l0m1n2o3p4",
      "comment": "Visited the borrower. Promised to pay by end of week.",
      "commentType": "FIELD_VISIT",
      "visitLocation": {
        "latitude": 28.6139,
        "longitude": 77.2090,
        "address": "123 Main Street, New Delhi"
      },
      "createdAt": "2026-01-13T10:30:00.000Z",
      "createdBy": "Agent Name",
      "agentId": 1001
    },
    {
      "id": "65f4g5h6i7j8k9l0m1n2o3p5",
      "comment": "Called borrower, no response.",
      "commentType": "CALL_LOG",
      "createdAt": "2026-01-12T14:00:00.000Z",
      "createdBy": "Agent Name",
      "agentId": 1001
    }
  ]
}
```

---

## 11. Postman Collection

Import the following collection into Postman for quick API testing.

### Collection JSON

```json
{
  "info": {
    "_postman_id": "legodesk-contact-api-v1",
    "name": "Legodesk Contact Management API",
    "description": "API collection for Contact, Custom Fields, Groups, and Case Stage management",
    "schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
  },
  "auth": {
    "type": "bearer",
    "bearer": [
      {
        "key": "token",
        "value": "{{jwt_token}}",
        "type": "string"
      }
    ]
  },
  "variable": [
    {
      "key": "base_url",
      "value": "https://api.legodesk.com",
      "type": "string"
    },
    {
      "key": "jwt_token",
      "value": "",
      "type": "string"
    }
  ],
  "item": [
    {
      "name": "Contact APIs",
      "item": [
        {
          "name": "Create Contact",
          "request": {
            "method": "POST",
            "header": [
              {
                "key": "Content-Type",
                "value": "application/json"
              }
            ],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"firstName\": \"John\",\n  \"lastName\": \"Doe\",\n  \"email\": \"john.doe@example.com\",\n  \"phone\": \"9876543210\",\n  \"loanAccNumber\": \"LN-2024-001234\",\n  \"loanAmount\": 200000.00,\n  \"outstanding\": 175000.00,\n  \"emiAmount\": 15000.00,\n  \"dpd\": 90\n}"
            },
            "url": {
              "raw": "{{base_url}}/case/rest/contact/save",
              "host": ["{{base_url}}"],
              "path": ["rest", "contact", "save"]
            }
          }
        },
        {
          "name": "Get Contact by ID",
          "request": {
            "method": "GET",
            "url": {
              "raw": "{{base_url}}/case/rest/contact/get/:contactId",
              "host": ["{{base_url}}"],
              "path": ["rest", "contact", "get", ":contactId"],
              "variable": [
                {
                  "key": "contactId",
                  "value": "65a1b2c3d4e5f6g7h8i9j0k1"
                }
              ]
            }
          }
        },
        {
          "name": "Delete Contact",
          "request": {
            "method": "DELETE",
            "url": {
              "raw": "{{base_url}}/case/rest/contact/delete/:contactId",
              "host": ["{{base_url}}"],
              "path": ["rest", "contact", "delete", ":contactId"],
              "variable": [
                {
                  "key": "contactId",
                  "value": "65a1b2c3d4e5f6g7h8i9j0k1"
                }
              ]
            }
          }
        },
        {
          "name": "Update Tags",
          "request": {
            "method": "PUT",
            "header": [
              {
                "key": "Content-Type",
                "value": "application/json"
              }
            ],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"contactId\": \"65a1b2c3d4e5f6g7h8i9j0k1\",\n  \"tags\": [\"Priority\", \"VIP\", \"Follow-up\"]\n}"
            },
            "url": {
              "raw": "{{base_url}}/case/rest/contact/add/update/tags",
              "host": ["{{base_url}}"],
              "path": ["rest", "contact", "add", "update", "tags"]
            }
          }
        },
        {
          "name": "Update Segment",
          "request": {
            "method": "PUT",
            "header": [
              {
                "key": "Content-Type",
                "value": "application/json"
              }
            ],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"contactId\": \"65a1b2c3d4e5f6g7h8i9j0k1\",\n  \"segment\": \"High Value\"\n}"
            },
            "url": {
              "raw": "{{base_url}}/case/rest/contact/add/update/segment",
              "host": ["{{base_url}}"],
              "path": ["rest", "contact", "add", "update", "segment"]
            }
          }
        }
      ]
    },
    {
      "name": "Custom Field APIs",
      "item": [
        {
          "name": "Create Custom Field",
          "request": {
            "method": "POST",
            "header": [
              {
                "key": "Content-Type",
                "value": "application/json"
              }
            ],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"label\": \"Property Address\",\n  \"field\": \"cf_property_address\",\n  \"type\": \"text\",\n  \"groupId\": \"65b2c3d4e5f6g7h8i9j0k1l2\",\n  \"required\": false,\n  \"visible\": true,\n  \"position\": 1,\n  \"placeholder\": \"Enter property address\"\n}"
            },
            "url": {
              "raw": "{{base_url}}/case/rest/contact/custom/generate/field",
              "host": ["{{base_url}}"],
              "path": ["rest", "contact", "custom", "generate", "field"]
            }
          }
        },
        {
          "name": "Create Custom Field with Options",
          "request": {
            "method": "POST",
            "header": [
              {
                "key": "Content-Type",
                "value": "application/json"
              }
            ],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"label\": \"Property Type\",\n  \"field\": \"cf_property_type\",\n  \"type\": \"select\",\n  \"groupId\": \"65b2c3d4e5f6g7h8i9j0k1l2\",\n  \"required\": true,\n  \"visible\": true,\n  \"position\": 2,\n  \"option\": [\n    {\"label\": \"Residential\", \"value\": \"residential\"},\n    {\"label\": \"Commercial\", \"value\": \"commercial\"},\n    {\"label\": \"Industrial\", \"value\": \"industrial\"}\n  ]\n}"
            },
            "url": {
              "raw": "{{base_url}}/case/rest/contact/custom/generate/field",
              "host": ["{{base_url}}"],
              "path": ["rest", "contact", "custom", "generate", "field"]
            }
          }
        },
        {
          "name": "Update Custom Field",
          "request": {
            "method": "PUT",
            "header": [
              {
                "key": "Content-Type",
                "value": "application/json"
              }
            ],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"label\": \"Property Address (Updated)\",\n  \"required\": true,\n  \"visible\": true\n}"
            },
            "url": {
              "raw": "{{base_url}}/case/rest/contact/custom/update/field/:customFieldId",
              "host": ["{{base_url}}"],
              "path": ["rest", "contact", "custom", "update", "field", ":customFieldId"],
              "variable": [
                {
                  "key": "customFieldId",
                  "value": "65c3d4e5f6g7h8i9j0k1l2m3"
                }
              ]
            }
          }
        },
        {
          "name": "Get All Custom Fields",
          "request": {
            "method": "GET",
            "url": {
              "raw": "{{base_url}}/case/rest/contact/custom/get/fields",
              "host": ["{{base_url}}"],
              "path": ["rest", "contact", "custom", "get", "fields"]
            }
          }
        },
        {
          "name": "Get Custom Field by ID",
          "request": {
            "method": "GET",
            "url": {
              "raw": "{{base_url}}/case/rest/contact/custom/get/field/by/:id",
              "host": ["{{base_url}}"],
              "path": ["rest", "contact", "custom", "get", "field", "by", ":id"],
              "variable": [
                {
                  "key": "id",
                  "value": "65c3d4e5f6g7h8i9j0k1l2m3"
                }
              ]
            }
          }
        },
        {
          "name": "Delete Custom Field",
          "request": {
            "method": "DELETE",
            "url": {
              "raw": "{{base_url}}/case/rest/contact/custom/delete/field/:customFieldId",
              "host": ["{{base_url}}"],
              "path": ["rest", "contact", "custom", "delete", "field", ":customFieldId"],
              "variable": [
                {
                  "key": "customFieldId",
                  "value": "65c3d4e5f6g7h8i9j0k1l2m3"
                }
              ]
            }
          }
        }
      ]
    },
    {
      "name": "Custom Field Group APIs",
      "item": [
        {
          "name": "Create Group",
          "request": {
            "method": "POST",
            "header": [
              {
                "key": "Content-Type",
                "value": "application/json"
              }
            ],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"name\": \"Property Details\",\n  \"description\": \"Collateral property information\",\n  \"caseStageId\": \"65a1b2c3d4e5f6g7h8i9j0k1\",\n  \"subStageId\": null\n}"
            },
            "url": {
              "raw": "{{base_url}}/case/rest/contact/custom/generate/groups",
              "host": ["{{base_url}}"],
              "path": ["rest", "contact", "custom", "generate", "groups"]
            }
          }
        },
        {
          "name": "Get All Groups",
          "request": {
            "method": "GET",
            "url": {
              "raw": "{{base_url}}/case/rest/contact/custom/get/groups",
              "host": ["{{base_url}}"],
              "path": ["rest", "contact", "custom", "get", "groups"]
            }
          }
        },
        {
          "name": "Get Group by ID",
          "request": {
            "method": "GET",
            "url": {
              "raw": "{{base_url}}/case/rest/contact/custom/get/groups/:groupId",
              "host": ["{{base_url}}"],
              "path": ["rest", "contact", "custom", "get", "groups", ":groupId"],
              "variable": [
                {
                  "key": "groupId",
                  "value": "65b2c3d4e5f6g7h8i9j0k1l2"
                }
              ]
            }
          }
        },
        {
          "name": "Get Groups with Fields",
          "request": {
            "method": "GET",
            "url": {
              "raw": "{{base_url}}/case/rest/contact/custom/fields/with/groups",
              "host": ["{{base_url}}"],
              "path": ["rest", "contact", "custom", "fields", "with", "groups"]
            }
          }
        },
        {
          "name": "Delete Group",
          "request": {
            "method": "DELETE",
            "url": {
              "raw": "{{base_url}}/case/rest/contact/custom/delete/group/:groupId",
              "host": ["{{base_url}}"],
              "path": ["rest", "contact", "custom", "delete", "group", ":groupId"],
              "variable": [
                {
                  "key": "groupId",
                  "value": "65b2c3d4e5f6g7h8i9j0k1l2"
                }
              ]
            }
          }
        }
      ]
    },
    {
      "name": "Case Stage & SubStage APIs",
      "item": [
        {
          "name": "Get All Stages with SubStages (V2)",
          "request": {
            "method": "GET",
            "url": {
              "raw": "{{base_url}}/case/rest/contact/case/setting/get/v2/caseStage/with/substage",
              "host": ["{{base_url}}"],
              "path": ["rest", "contact", "case", "setting", "get", "v2", "caseStage", "with", "substage"]
            }
          }
        },
        {
          "name": "Get All Stages",
          "request": {
            "method": "GET",
            "url": {
              "raw": "{{base_url}}/case/rest/contact/case/setting/get/all/stages",
              "host": ["{{base_url}}"],
              "path": ["rest", "contact", "case", "setting", "get", "all", "stages"]
            }
          }
        },
        {
          "name": "Get SubStages by Stage ID",
          "request": {
            "method": "GET",
            "url": {
              "raw": "{{base_url}}/case/rest/contact/case/setting/get/all/sub-stages/:caseStageId?searchText=",
              "host": ["{{base_url}}"],
              "path": ["rest", "contact", "case", "setting", "get", "all", "sub-stages", ":caseStageId"],
              "query": [
                {
                  "key": "searchText",
                  "value": ""
                }
              ],
              "variable": [
                {
                  "key": "caseStageId",
                  "value": "65a1b2c3d4e5f6g7h8i9j0k1"
                }
              ]
            }
          }
        },
        {
          "name": "Create/Update SubStage",
          "request": {
            "method": "POST",
            "header": [
              {
                "key": "Content-Type",
                "value": "application/json"
              }
            ],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"id\": null,\n  \"caseSubStage\": \"Legal Demand Notice\",\n  \"internalName\": \"legal_demand_notice\",\n  \"caseStageId\": \"65a1b2c3d4e5f6g7h8i9j0k1\",\n  \"visible\": true,\n  \"type\": \"notice\"\n}"
            },
            "url": {
              "raw": "{{base_url}}/case/rest/contact/case/setting/save/or/update/sub-stage",
              "host": ["{{base_url}}"],
              "path": ["rest", "contact", "case", "setting", "save", "or", "update", "sub-stage"]
            }
          }
        },
        {
          "name": "Toggle SubStage Visibility",
          "request": {
            "method": "PUT",
            "url": {
              "raw": "{{base_url}}/case/rest/contact/case/setting/sub-stage/toggle/:id",
              "host": ["{{base_url}}"],
              "path": ["rest", "contact", "case", "setting", "sub-stage", "toggle", ":id"],
              "variable": [
                {
                  "key": "id",
                  "value": "65a1b2c3d4e5f6g7h8i9j0k2"
                }
              ]
            }
          }
        },
        {
          "name": "Delete SubStage",
          "request": {
            "method": "DELETE",
            "url": {
              "raw": "{{base_url}}/case/rest/contact/case/setting/delete/sub-stage/:id",
              "host": ["{{base_url}}"],
              "path": ["rest", "contact", "case", "setting", "delete", "sub-stage", ":id"],
              "variable": [
                {
                  "key": "id",
                  "value": "65a1b2c3d4e5f6g7h8i9j0k2"
                }
              ]
            }
          }
        },
        {
          "name": "Delete SubStage V2",
          "request": {
            "method": "DELETE",
            "url": {
              "raw": "{{base_url}}/case/rest/contact/case/setting/delete/v2/sub-stage/:id",
              "host": ["{{base_url}}"],
              "path": ["rest", "contact", "case", "setting", "delete", "v2", "sub-stage", ":id"],
              "variable": [
                {
                  "key": "id",
                  "value": "65a1b2c3d4e5f6g7h8i9j0k2"
                }
              ]
            }
          }
        },
        {
          "name": "Toggle Engagement Step",
          "request": {
            "method": "PUT",
            "url": {
              "raw": "{{base_url}}/case/rest/contact/case/setting/engagement/step/toggle/:id",
              "host": ["{{base_url}}"],
              "path": ["rest", "contact", "case", "setting", "engagement", "step", "toggle", ":id"],
              "variable": [
                {
                  "key": "id",
                  "value": "65d4e5f6g7h8i9j0k1l2m3n4"
                }
              ]
            }
          }
        }
      ]
    },
    {
      "name": "Mobile App - Login APIs",
      "item": [
        {
          "name": "Request OTP",
          "request": {
            "method": "POST",
            "header": [
              {
                "key": "Content-Type",
                "value": "application/json"
              }
            ],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"phone\": \"9876543210\"\n}"
            },
            "url": {
              "raw": "{{base_url}}/auth/public/otp",
              "host": ["{{base_url}}"],
              "path": ["auth", "public", "otp"]
            }
          }
        },
        {
          "name": "Login with OTP",
          "request": {
            "method": "POST",
            "header": [
              {
                "key": "Content-Type",
                "value": "application/json"
              }
            ],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"phone\": \"9876543210\",\n  \"otp\": \"123456\"\n}"
            },
            "url": {
              "raw": "{{base_url}}/auth/public/login",
              "host": ["{{base_url}}"],
              "path": ["auth", "public", "login"]
            }
          }
        },
        {
          "name": "Login with Password",
          "request": {
            "method": "POST",
            "header": [
              {
                "key": "Content-Type",
                "value": "application/json"
              }
            ],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"userName\": \"user@example.com\",\n  \"password\": \"your_password\"\n}"
            },
            "url": {
              "raw": "{{base_url}}/auth/public/login",
              "host": ["{{base_url}}"],
              "path": ["auth", "public", "login"]
            }
          }
        },
        {
          "name": "Logout",
          "request": {
            "method": "POST",
            "url": {
              "raw": "{{base_url}}/auth/public/logout",
              "host": ["{{base_url}}"],
              "path": ["auth", "public", "logout"]
            }
          }
        }
      ]
    },
    {
      "name": "Mobile App - Agent Contact APIs",
      "item": [
        {
          "name": "Fetch Agent Dashboard",
          "request": {
            "method": "GET",
            "url": {
              "raw": "{{base_url}}/case/rest/agent/contact/dashboard",
              "host": ["{{base_url}}"],
              "path": ["case", "rest", "agent", "contact", "dashboard"]
            }
          }
        },
        {
          "name": "Fetch Contacts for Agent",
          "request": {
            "method": "GET",
            "url": {
              "raw": "{{base_url}}/case/rest/agent/contact/fetch/with/segment/search/all?page=1&size=10&visited=false",
              "host": ["{{base_url}}"],
              "path": ["case", "rest", "agent", "contact", "fetch", "with", "segment", "search", "all"],
              "query": [
                {"key": "page", "value": "1"},
                {"key": "size", "value": "10"},
                {"key": "visited", "value": "false"}
              ]
            }
          }
        },
        {
          "name": "Fetch Segments for Agent",
          "request": {
            "method": "GET",
            "url": {
              "raw": "{{base_url}}/case/rest/agent/contact/fetch/segments?page=1&size=20",
              "host": ["{{base_url}}"],
              "path": ["case", "rest", "agent", "contact", "fetch", "segments"],
              "query": [
                {"key": "page", "value": "1"},
                {"key": "size", "value": "20"}
              ]
            }
          }
        },
        {
          "name": "Fetch Contact Details (Group-wise)",
          "request": {
            "method": "GET",
            "url": {
              "raw": "{{base_url}}/case/rest/agent/contact/get/group/wise/info/:contactId",
              "host": ["{{base_url}}"],
              "path": ["case", "rest", "agent", "contact", "get", "group", "wise", "info", ":contactId"],
              "variable": [
                {"key": "contactId", "value": "659041f873bd0f024cba8d0f"}
              ]
            }
          }
        },
        {
          "name": "Fetch Follow-up Contacts",
          "request": {
            "method": "GET",
            "url": {
              "raw": "{{base_url}}/case/rest/agent/contact/fetch/followup/cases/date/group?monthNumber=1",
              "host": ["{{base_url}}"],
              "path": ["case", "rest", "agent", "contact", "fetch", "followup", "cases", "date", "group"],
              "query": [
                {"key": "monthNumber", "value": "1"}
              ]
            }
          }
        },
        {
          "name": "Bookmark Contact",
          "request": {
            "method": "PUT",
            "url": {
              "raw": "{{base_url}}/case/rest/agent/contact/update/bookmark/:contactId/:visibleStatus",
              "host": ["{{base_url}}"],
              "path": ["case", "rest", "agent", "contact", "update", "bookmark", ":contactId", ":visibleStatus"],
              "variable": [
                {"key": "contactId", "value": "659041f873bd0f024cba8d0f"},
                {"key": "visibleStatus", "value": "true"}
              ]
            }
          }
        },
        {
          "name": "Fetch Bookmarked Contacts",
          "request": {
            "method": "GET",
            "url": {
              "raw": "{{base_url}}/case/rest/agent/contact/fetch/bookmarks",
              "host": ["{{base_url}}"],
              "path": ["case", "rest", "agent", "contact", "fetch", "bookmarks"]
            }
          }
        },
        {
          "name": "Submit Comment/Visit",
          "request": {
            "method": "POST",
            "header": [
              {
                "key": "Content-Type",
                "value": "application/json"
              }
            ],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"contactId\": \"659041f873bd0f024cba8d0f\",\n  \"comment\": \"Visited the borrower.\",\n  \"commentType\": \"FIELD_VISIT\",\n  \"visitLocation\": {\n    \"latitude\": 28.6139,\n    \"longitude\": 77.2090,\n    \"address\": \"123 Main Street, New Delhi\"\n  },\n  \"followUpDate\": \"2026-01-20\"\n}"
            },
            "url": {
              "raw": "{{base_url}}/case/rest/agent/contact/submit/comment",
              "host": ["{{base_url}}"],
              "path": ["case", "rest", "agent", "contact", "submit", "comment"]
            }
          }
        },
        {
          "name": "Fetch Contact Comments",
          "request": {
            "method": "GET",
            "url": {
              "raw": "{{base_url}}/case/rest/agent/contact/fetch/comments/:contactId",
              "host": ["{{base_url}}"],
              "path": ["case", "rest", "agent", "contact", "fetch", "comments", ":contactId"],
              "variable": [
                {"key": "contactId", "value": "659041f873bd0f024cba8d0f"}
              ]
            }
          }
        },
        {
          "name": "Get Custom Fields with Groups",
          "request": {
            "method": "GET",
            "header": [
              {
                "key": "Accept",
                "value": "application/json"
              }
            ],
            "url": {
              "raw": "{{base_url}}/case/rest/contact/custom/fields/with/groups",
              "host": ["{{base_url}}"],
              "path": ["case", "rest", "contact", "custom", "fields", "with", "groups"]
            }
          }
        }
      ]
    }
  ]
}
```

---

## Quick Reference

### API Endpoints Summary

| Category | Method | Endpoint | Description |
|----------|--------|----------|-------------|
| **Contact** | POST | `/rest/contact/save` | Create/Update contact |
| **Contact** | GET | `/rest/contact/get/{id}` | Get contact by ID |
| **Contact** | DELETE | `/rest/contact/delete/{id}` | Delete contact |
| **Contact** | PUT | `/rest/contact/add/update/tags` | Update tags |
| **Contact** | PUT | `/rest/contact/add/update/segment` | Update segment |
| **Custom Field** | POST | `/rest/contact/custom/generate/field` | Create custom field |
| **Custom Field** | PUT | `/rest/contact/custom/update/field/{id}` | Update custom field |
| **Custom Field** | GET | `/rest/contact/custom/get/fields` | Get all custom fields |
| **Custom Field** | GET | `/rest/contact/custom/get/field/by/{id}` | Get field by ID |
| **Custom Field** | DELETE | `/rest/contact/custom/delete/field/{id}` | Delete custom field |
| **Group** | POST | `/rest/contact/custom/generate/groups` | Create/Update group |
| **Group** | GET | `/rest/contact/custom/get/groups` | Get all groups |
| **Group** | GET | `/rest/contact/custom/get/groups/{id}` | Get group by ID |
| **Group** | GET | `/rest/contact/custom/fields/with/groups` | Get groups with fields |
| **Group** | DELETE | `/rest/contact/custom/delete/group/{id}` | Delete group |
| **Stage** | GET | `/rest/contact/case/setting/get/v2/caseStage/with/substage` | Get stages with substages |
| **Stage** | GET | `/rest/contact/case/setting/get/all/stages` | Get all stages |
| **SubStage** | GET | `/rest/contact/case/setting/get/all/sub-stages/{stageId}` | Get substages by stage |
| **SubStage** | POST | `/rest/contact/case/setting/save/or/update/sub-stage` | Create/Update substage |
| **SubStage** | PUT | `/rest/contact/case/setting/sub-stage/toggle/{id}` | Toggle substage visibility |
| **SubStage** | DELETE | `/rest/contact/case/setting/delete/v2/sub-stage/{id}` | Delete substage |
| **Mobile Login** | POST | `/auth/public/otp` | Request OTP |
| **Mobile Login** | POST | `/auth/public/login` | Login with OTP/Password |
| **Mobile Login** | POST | `/auth/public/logout` | Logout |
| **Mobile Agent** | GET | `/case/rest/agent/contact/dashboard` | Agent dashboard |
| **Mobile Agent** | GET | `/case/rest/agent/contact/fetch/with/segment/search/all` | Fetch contacts |
| **Mobile Agent** | GET | `/case/rest/agent/contact/fetch/segments` | Fetch segments |
| **Mobile Agent** | GET | `/case/rest/agent/contact/get/group/wise/info/{id}` | Contact details |
| **Mobile Agent** | GET | `/case/rest/agent/contact/fetch/followup/cases/date/group` | Follow-up contacts |
| **Mobile Agent** | PUT | `/case/rest/agent/contact/update/bookmark/{id}/{status}` | Bookmark contact |
| **Mobile Agent** | GET | `/case/rest/agent/contact/fetch/bookmarks` | Bookmarked contacts |
| **Mobile Agent** | POST | `/case/rest/agent/contact/submit/comment` | Submit comment/visit |
| **Mobile Agent** | GET | `/case/rest/agent/contact/fetch/comments/{id}` | Fetch comments |

---

**Document Version:** 1.1
**Created:** January 2026
**Last Updated:** January 2026
