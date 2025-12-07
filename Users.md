The User endpoints are used to manage the profile of the currently authenticated user. All endpoints in this section require a valid JSON Web Token (JWT) to be sent in the `Authorization` header.

[🔙 Back to Home](https://github.com/WarrantyBee/WarrantyBee.API/wiki/Home)

### Common Errors
The following errors can be returned by any endpoint in this section if the authentication token is missing, invalid, or expired.

| Status | Code | Message |
| :--- | :--- | :--- |
| `401 Unauthorized` | `1055` | Missing or invalid Authorization header. |
| `401 Unauthorized` | `1056` | Invalid or expired Authentication token. |
| `401 Unauthorized` | `1054` | The session has expired. Please log in again. |
| `403 Forbidden` | `1071` | User does not have required security role... | The user does not have the `ACCESS_PROFILE` permission. |

---

## Get User Profile

Retrieves the complete profile object for the currently authenticated user.

*   **Method**: `GET`
*   **Path**: `/users/profile`
*   **Permissions**:  **Role:** `CUSTOMER`, **Permission:** `ACCESS_PROFILE`

### Responses

**✅ 200 OK - Successful**

Returns the full `UserResponse` object.

```json
{
  "success": true,
  "data": {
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
        "region": {
          "id": 43,
          "name": "California",
          "iso": "US-CA",
          "capital": "Sacramento",
          "timezoneId": 81
        },
        "country": {
          "id": 1,
          "name": "United States",
          "iso2": "US",
          "iso3": "USA",
          "code": "USA",
          "officialName": "United States of America",
          "capital": "Washington, D.C.",
          "phoneCode": "+1"
        }
      },
      "timezone": {
        "id": 81,
        "name": "America/Los_Angeles",
        "abbreviation": "PST",
        "offsetMinutes": -480,
        "dst": false,
        "currentOffsetMinutes": -480
      },
      "currency": {
        "id": 1,
        "name": "US Dollar",
        "iso": "USD",
        "code": "USD",
        "symbol": "$",
        "minorUnit": 2
      },
      "culture": {
          "id": 1,
          "iso": "en-US",
          "rtl": false,
          "language": {
              "id": 1,
              "name": "English",
              "iso": "en",
              "nativeName": "English"
          }
      },
      "settings": {
          "is2FAEnabled": false,
          "passwordUpdatedAt": "2025-11-20T14:30:00Z"
      },
      "avatarUrl": "https://example.com/avatar.png"
    }
  },
  "error": null
}
```

### Error Responses

| Status | Code | Message | Reason |
| :--- | :--- | :--- | :--- |
| `404 Not Found` | `1016` | The specified user is not registered. | The user associated with the token could not be found in the database. |

---

## Change User Avatar

Updates the profile picture for the currently authenticated user. This request must be sent as `multipart/form-data`.

*   **Method**: `POST`
*   **Path**: `/users/profile/changeavatar`
*   **Permissions**: **Role:** `CUSTOMER`, **Permission:** `CHANGE_AVATAR`

### Request Body

| Part Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `avatar` | File | Yes | The image file to be uploaded. Must be a valid image format (e.g., JPEG, PNG) and under 2MB. |
| `captchaResponse` | String | Yes | The verification token from the CAPTCHA service. |

### Responses

**✅ 200 OK - Successful**

Returns the new, publicly accessible URL for the uploaded avatar.

```json
{
  "success": true,
  "data": {
    "avatarUrl": "https://res.cloudinary.com/..."
  },
  "error": null
}
```

### Error Responses

| Status | Code | Message | Reason |
| :--- | :--- | :--- | :--- |
| `400 Bad Request`| `1018` | Request body is empty. | The request was malformed or missing parts. |
| `400 Bad Request`| `1061` | The uploaded file is empty. | The `avatar` part was empty. |
| `400 Bad Request`| `1063` | The uploaded file has an invalid format. | The file was not a supported image type. |
| `400 Bad Request`| `1062` | The uploaded file has exceeded the allowed size. | The image file was larger than 2MB. |
| `400 Bad Request`| `1015` | Given captcha is expired. | The `captchaResponse` was invalid or expired. |
| `403 Forbidden` | `1071` | User does not have required security role... | The user does not have the `CHANGE_AVATAR` permission. |
| `404 Not Found` | `1016` | The specified user is not registered. | The user associated with the token could not be found. |
| `500 Internal Server Error`| `1064` | There was an error with the storage service. | An error occurred during the file upload process. |
| `500 Internal Server Error`| `1065` | Avatar could not be updated. | The avatar was uploaded, but the URL could not be saved to the user's profile. |

---

## Update User Profile

Updates one or more fields on the authenticated user's profile. As this is a `PATCH` operation, you only need to include the fields you wish to change.

*   **Method**: `PATCH`
*   **Path**: `/users/profile`
*   **Permissions**: **Role:** `CUSTOMER`, **Permission:** `EDIT_PROFILE`

### Request Body

All fields are optional. Only the fields provided in the request will be updated.

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `firstname` | String | The user's new first name. |
| `lastname` | String | The user's new last name. |
| `phoneCode` | String | New international dialing code. |
| `phoneNumber`| String | New phone number. |
| `gender` | Number | `1` for Male, `2` for Female, `3` for Other. |
| `dateOfBirth`| String | New date of birth in `YYYY-MM-DD` format. |
| `addressLine1`| String | New primary address line. |
| `addressLine2`| String | New secondary address line. |
| `city` | String | New city of residence. |
| `postalCode` | String | New postal or ZIP code. |
| `regionId` | Number | The ID of the new state or region. |
| `countryId` | Number | The ID of the new country. |
| `timezoneId` | Number | The ID of the new timezone. |
| `currencyId` | Number | The ID of the new preferred currency. |
| `cultureId` | Number | The ID for the new preferred language/culture. |
| `captchaResponse`| String | **Required.** The verification token from the CAPTCHA service. |

**Example Request (updating only phone number):**
```json
{
    "phoneCode": "+44",
    "phoneNumber": "7123456789",
    "captchaResponse": "captcha-token-from-frontend"
}
```

### Responses

**✅ 200 OK - Successful**

An empty successful response is returned if the profile was updated.
`{ "success": true, "data": null, "error": null }`

### Error Responses

| Status | Code | Message | Reason |
| :--- | :--- | :--- | :--- |
| `400 Bad Request`| `1018` | Request body is empty. | The request body was missing. |
| `400 Bad Request`| `1060` | The phone code is invalid. | `phoneCode` did not match a valid format. |
| `400 Bad Request`| `1067` | The phone number is invalid. | `phoneNumber` did not match a valid format. |
| `400 Bad Request`| `1068` | The postal code is invalid. | `postalCode` did not match a valid format for the user's country. |
| `400 Bad Request`| `1015` | Given captcha is expired. | The `captchaResponse` was invalid or expired. |
| `403 Forbidden` | `1071` | User does not have required security role... | The user does not have the `EDIT_PROFILE` permission. |
| `500 Internal Server Error`| `1070` | Profile could not be updated. | A database error occurred during the update. |
