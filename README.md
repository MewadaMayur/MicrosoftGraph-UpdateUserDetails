# MicrosoftGraph-UpdateUserDetails
A practical demonstration of Microsoft Graph API using OAuth 2.0 Client Credentials Flow to retrieve tenant users and update Microsoft Entra ID user profile details.


# Microsoft Graph API – Update Application User Details

## Overview

This project demonstrates how to use the **Microsoft Graph API** with Microsoft Entra ID application authentication (Client Credentials Flow) to:

1. Generate an app-only access token.
2. Retrieve all users from a Microsoft Entra ID tenant.
3. Update a user's profile information using Microsoft Graph API.

The implementation uses REST API requests and OAuth 2.0 authentication.

## Prerequisites

Before running the API requests, ensure you have:

- An active Microsoft Entra ID tenant.
- An App Registration in Microsoft Entra ID.
- Tenant ID.
- Application (Client) ID.
- Client Secret.
- Appropriate Microsoft Graph API application permissions.

## 1. Configure Application Credentials

Create an App Registration in the Microsoft Entra admin center.

Navigate to:

**Microsoft Entra ID → App registrations → Your Application**

Collect the following details:

| Parameter | Description |
|---|---|
| Tenant ID | Your Microsoft Entra tenant ID |
| Client ID | Application (Client) ID |
| Client Secret | Application client secret |

Configure the following Microsoft Graph **Application Permissions**:

- `User.Read.All` – Read all users' full profiles.
- `User.ReadWrite.All` – Read and update user profiles.

**Important:** Grant administrator consent after adding the permissions.

## 2. Generate App-Only Access Token

**Endpoint:**

`POST https://login.microsoftonline.com/{tenantId}/oauth2/v2.0/token`

**Headers:**

```http
Content-Type: application/x-www-form-urlencoded
```

**Request Body:**

```text
client_id=YOUR_CLIENT_ID
&client_secret=YOUR_CLIENT_SECRET
&scope=https%3A%2F%2Fgraph.microsoft.com%2F.default
&grant_type=client_credentials
```

**Sample Response:**

```json
{
  "token_type": "Bearer",
  "expires_in": 3599,
  "access_token": "YOUR_GENERATED_ACCESS_TOKEN"
}
```

Use the generated access token in subsequent Microsoft Graph API requests.

## 3. Get All Users from Tenant

**Endpoint:**

`GET https://graph.microsoft.com/v1.0/users`

**Headers:**

```http
Authorization: Bearer YOUR_ACCESS_TOKEN
Content-Type: application/json
```

This request retrieves users from the Microsoft Entra ID tenant.

## 4. Update Application User Details

You can update an existing user's profile information using the Microsoft Graph PATCH endpoint.

**Endpoint:**

`PATCH https://graph.microsoft.com/v1.0/users/{userId}`

**Example:**

```http
PATCH https://graph.microsoft.com/v1.0/users/544b870d-0ff6-443c-a8de-06f79a618fec
Authorization: Bearer YOUR_ACCESS_TOKEN
Content-Type: application/json
```

**Request Body:**

```json
{
  "givenName": "Mayur",
  "surname": "R Mewada"
}
```

**Alternative: Update Display Name**

```json
{
  "displayName": "Mayur R Mewada"
}
```

**Expected Response:**

```http
204 No Content
```

A `204 No Content` response indicates that the update was successful.

## 5. Verify Updated User Details

**Endpoint:**

`GET https://graph.microsoft.com/v1.0/users/{userId}?$select=id,displayName,givenName,surname,mail`

Use the same Bearer token to verify the updated profile information.

## Authentication Flow

```text
Microsoft Entra ID App Registration
              |
              v
       Client Credentials
              |
              v
       Generate Access Token
              |
              v
        Microsoft Graph API
              |
       +------+------+
       |             |
       v             v
    Get Users    Update User
       |             |
       v             v
   User Details   PATCH Request
                     |
                     v
              Updated Profile
```

## Microsoft Documentation

- [Microsoft Graph API Documentation](https://learn.microsoft.com/en-us/graph/overview)
- [OAuth 2.0 Client Credentials Flow](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-client-creds-grant-flow)
- [List Users API](https://learn.microsoft.com/en-us/graph/api/user-list)
- [Update User API](https://learn.microsoft.com/en-us/graph/api/user-update)

---

**Technology:** Microsoft Graph API | Microsoft Entra ID | OAuth 2.0 | REST API

**Purpose:** Automating Microsoft Entra ID user profile management using application authentication.
