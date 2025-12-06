# Authentication Endpoints

The Authentication endpoints are used for managing user registration, login, and password recovery. These are the primary endpoints for gaining access to the protected resources of the WarrantyBee API.

A successful login will provide you with a JSON Web Token (JWT) that must be included in the `Authorization` header for all subsequent requests to secured endpoints.

[🔙 Back to Home](https://github.com/WarrantyBee/WarrantyBee.API/wiki/Home)

---

## User Login

This endpoint handles user authentication. The process differs based on whether the user has Multi-Factor Authentication (MFA) enabled.

*   **Method**: `POST`
*   **Path**: `/auth/login`

### Standard Login (MFA Disabled)

If the user does not have MFA enabled, the login is a single request-response process.

#### Request Body

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `email` | String | Yes | The user's registered email address. |
| `password` | String | Yes | The user's password. |
| `captchaResponse` | String | Yes | The verification token from the CAPTCHA service. |

**Example Request:**

```json
{
  "email": "john.doe@example.com",
  "password": "YourStrongPassword123!",
  "captchaResponse": "captcha-token-from-frontend"
}
```

#### Responses

**✅ 200 OK - Successful Login**

Returns the access token and the complete user object. The `user` object below is shown in its entirety for clarity.

```json
{
  "success": true,
  "data": {
    "accessToken": "ey...",
    "issuedAt": "2025-12-06T10:00:00Z",
    "expiresAt": "2025-12-06T11:00:00Z",
    "user": {
      "id": 123,
      "firstname": "John",
      "lastname": "Doe",
      "email": "john.doe@example.com",
      "profile": {
        "phoneCode": "+1",
        "phoneNumber": "5551234567",
        "gender": 1,
        "dateOfBirth": "1990-01-15",
        "address": {
          "addressLine1": "123 Main St",
          "addressLine2": "Apt 4B",
          "city": "Anytown",
          "postalCode": "12345",
          "region": { "id": 43, "name": "California", "iso": "US-CA", "capital": "Sacramento", "timezoneId": 81 },
          "country": { "id": 1, "name": "United States", "iso2": "US", "iso3": "USA", "code": "USA", "officialName": "United States of America", "capital": "Washington, D.C.", "phoneCode": "+1" }
        },
        "timezone": { "id": 81, "name": "America/Los_Angeles", "abbreviation": "PST", "offsetMinutes": -480, "dst": false, "currentOffsetMinutes": -480 },
        "currency": { "id": 1, "name": "US Dollar", "iso": "USD", "code": "USD", "symbol": "$", "minorUnit": 2 },
        "culture": { "id": 1, "iso": "en-US", "rtl": false, "language": { "id": 1, "name": "English", "iso": "en", "nativeName": "English" } },
        "settings": { "is2FAEnabled": false, "passwordUpdatedAt": "2025-11-20T14:30:00Z" },
        "avatarUrl": "https://example.com/avatar.png"
      }
    }
  },
  "error": null
}
```

### MFA Login Flow (MFA Enabled)

If the user has MFA enabled, the login becomes a two-step process using the same `/auth/login` endpoint.

#### Step 1: Initial Credentials Check

The user sends their standard credentials. The API validates them and, if correct, returns a temporary `loginToken`.

**Request:** (Same as Standard Login)

**✅ 200 OK - MFA Required**

```json
{
  "success": true,
  "data": {
    "loginToken": "temporary-mfa-token"
  },
  "error": null
}
```

#### Step 2: OTP Verification

The user resubmits their request, now including the `loginToken` and the OTP from their authenticator app.

**Request Body:**

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `email` | String | Yes | The user's email address. |
| `password` | String | Yes | The user's password. |
| `token` | String | Yes | The temporary `loginToken` from Step 1. |
| `otp` | String | Yes | The One-Time Password. |
| `captchaResponse`| String | Yes | A new CAPTCHA verification token. |

**✅ 200 OK - Successful Login**

Upon successful OTP verification, the API returns the final `accessToken` and user object, identical to the standard login response.

### Error Responses for /auth/login

| Status | Code | Message | Reason |
| :--- | :--- | :--- | :--- |
| `400 Bad Request`| `1018` | Request body is empty. | The request body was missing. |
| `400 Bad Request`| `1022` | Email is required. | The `email` field was empty. |
| `400 Bad Request`| `1023` | Password is required. | The `password` field was empty. |
| `400 Bad Request`| `1015` | Given captcha is expired. | The `captchaResponse` was invalid or expired. |
| `400 Bad Request`| `1047` | The token is required... | (MFA Step 2) The `token` field was empty. |
| `400 Bad Request`| `1042` | The OTP is required. | (MFA Step 2) The `otp` field was empty. |
| `400 Bad Request`| `1034` | Invalid OTP. | (MFA Step 2) The provided OTP was incorrect. |
| `400 Bad Request`| `1045` | The user has not enabled MFA. | (MFA Step 2) An OTP was provided for a user without MFA enabled. |
| `401 Unauthorized`| `1002` | Invalid email or password. | The provided `email` or `password` was incorrect. |
| `401 Unauthorized`| `1013` | The provided token is invalid. | (MFA Step 2) The temporary `loginToken` was invalid or expired. |
| `404 Not Found` | `1016` | The specified user is not registered. | The account for the given `email` does not exist. |
| `500 Internal Server Error`| `1044` | The login token could not be saved. | A server-side error occurred while attempting to issue an MFA login token. |

---

## User Sign Up

This endpoint allows a new user to create an account.

*   **Method**: `POST`
*   **Path**: `/auth/signup`

### Request Body
(Fields marked "Yes" are strictly required for registration.)

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `firstname` | String | Yes | User's first name. |
| `lastname` | String | Yes | User's last name. |
| `email` | String | Yes | User's email address. Must be unique. |
| `password` | String | Yes | A strong password for the account. |
| `hasAcceptedTermsAndConditions` | Boolean | Yes | Must be `true` to register. |
| `hasAcceptedPrivacyPolicy`| Boolean | Yes | Must be `true` to register. |
| `dateOfBirth` | String | Yes | User's date of birth in `YYYY-MM-DD` format. |
| `countryId` | Number | Yes | The ID of the country of residence. |
| `cultureId` | Number | Yes | The ID for the user's preferred language/culture. |
| `captchaResponse`| String | Yes | The verification token from the CAPTCHA service. |
| `phoneCode` | String | No | International dialing code for the phone number. |
| `phoneNumber` | String | No | User's phone number. |
| `gender` | Number | No | `1` for Male, `2` for Female, `3` for Other. |
| `addressLine1` | String | No | Primary address line. |
| `addressLine2` | String | No | Secondary address line. |
| `city` | String | No | City of residence. |
| `regionId` | Number | No | The ID of the state or region. |
| `postalCode` | String | No | Postal or ZIP code. |
| `avatarUrl` | String | No | A URL to the user's profile picture. |

**Example Request:**
```json
{
    "firstname": "Jane", "lastname": "Doe", "email": "jane.doe@example.com", "password": "AnotherStrongPassword123!",
    "hasAcceptedTermsAndConditions": true, "hasAcceptedPrivacyPolicy": true, "dateOfBirth": "1995-05-20",
    "countryId": 1, "cultureId": 1, "captchaResponse": "captcha-token-from-frontend"
}
```

### Responses

**✅ 200 OK - Successful Sign Up**
```json
{ "success": true, "data": { "id": 124 }, "error": null }
```

### Error Responses for /auth/signup

| Status | Code | Message | Reason |
| :--- | :--- | :--- | :--- |
| `400 Bad Request`| `1018` | Request body is empty. | The request body was missing. |
| `400 Bad Request`| `1057` | The terms and conditions are not accepted. | `hasAcceptedTermsAndConditions` was `false` or `null`. |
| `400 Bad Request`| `1058` | The privacy policy is not accepted. | `hasAcceptedPrivacyPolicy` was `false` or `null`. |
| `400 Bad Request`| `1020` | Firstname is required. | `firstname` was empty. |
| `400 Bad Request`| `1021` | Lastname is required. | `lastname` was empty. |
| `400 Bad Request`| `1022` | Email is required. | `email` was empty. |
| `400 Bad Request`| `1027` | Invalid email format. | The `email` was not a valid email address. |
| `400 Bad Request`| `1023` | Password is required. | `password` was empty. |
| `400 Bad Request`| `1030` | Password is not strong enough. | The password did not meet complexity requirements. |
| `400 Bad Request`| `1029` | User must be at least 18 years old. | The `dateOfBirth` indicates the user is a minor. |
| `400 Bad Request`| `1015` | Given captcha is expired. | The `captchaResponse` was invalid or expired. |
| `409 Conflict` | `1017` | The specified user is already registered. | An account with the provided `email` already exists. |
| `500 Internal Server Error`| `1032` | User registration failed. | A database error occurred while creating the user. |

---

## Forgot Password

This endpoint initiates the password recovery process by sending an OTP (One-Time Password) to the user's email.

*   **Method**: `POST`
*   **Path**: `/auth/forgotpassword`

### Request Body
| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `email` | String | Yes | The email address of the account to recover. |
| `captchaResponse` | String | Yes | The verification token from the CAPTCHA service. |

### Responses

**✅ 200 OK**
`{ "success": true, "data": null, "error": null }`

### Error Responses for /auth/forgotpassword
| Status | Code | Message | Reason |
| :--- | :--- | :--- | :--- |
| `400 Bad Request`| `1018` | Request body is empty. | The request body was missing. |
| `400 Bad Request`| `1033` | The OTP recipient is required. | The `email` field was empty. |
| `400 Bad Request`| `1043` | The OTP recipient is invalid. | The `email` was not a valid email address. |
| `400 Bad Request`| `1015` | Given captcha is expired. | The `captchaResponse` was invalid or expired. |
| `404 Not Found` | `1016` | The specified user is not registered. | No account exists for the given email. |
| `429 Too Many Requests`| `1049` | Password was recently updated... | A password reset was already requested within the configured time window. |
| `500 Internal Server Error`| `1039` | Could not generate OTP. | A server-side error occurred while creating the OTP. |

---

## Reset Password

This endpoint allows a user to set a new password after verifying an OTP.

*   **Method**: `POST`
*   **Path**: `/auth/resetpassword`

### Request Body

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `email` | String | Yes | The user's registered email address. |
| `otp` | String | Yes | The One-Time Password received by the user. |
| `newPassword` | String | Yes | The new, strong password for the account. |
| `captchaResponse`| String | Yes | The verification token from the CAPTCHA service. |

### Responses

**✅ 200 OK**
`{ "success": true, "data": null, "error": null }`

### Error Responses for /auth/resetpassword

| Status | Code | Message | Reason |
| :--- | :--- | :--- | :--- |
| `400 Bad Request`| `1018` | Request body is empty. | The request body was missing. |
| `400 Bad Request`| `1042` | The OTP is required. | The `otp` field was empty. |
| `400 Bad Request`| `1022` | Email is required. | The `email` field was empty. |
| `400 Bad Request`| `1043` | The OTP recipient is invalid. | The `email` was not a valid email address. |
| `400 Bad Request`| `1023` | Password is required. | The `newPassword` field was empty. |
| `400 Bad Request`| `1030` | Password is not strong enough. | The `newPassword` did not meet complexity requirements. |
| `400 Bad Request`| `1034` | Invalid OTP. | The provided OTP was incorrect or expired. |
| `400 Bad Request`| `1050` | The specified password was previously used. | The `newPassword` matches one of the user's previous passwords. |
| `400 Bad Request`| `1015` | Given captcha is expired. | The `captchaResponse` was invalid or expired. |
| `404 Not Found` | `1016` | The specified user is not registered. | No account exists for the given email. |
| `500 Internal Server Error`| `1048` | Password could not be reset. | A database error occurred while updating the password. |
