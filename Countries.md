# Countries Endpoints

The Countries endpoints provide public access to geographical, cultural, and regional data used throughout the WarrantyBee application. These endpoints do not require authentication.

[🔙 Back to Home](https://github.com/WarrantyBee/WarrantyBee.API/wiki/Home)

---

## Get All Countries

Retrieves a complete list of all supported countries, including their associated regions, cultures, timezones, and currency. This data is useful for populating dropdowns and providing context in user profiles.

*   **Method**: `GET`
*   **Path**: `/countries`
*   **Permissions**: None (Public)

### Responses

**✅ 200 OK - Successful**

Returns an array of country objects within the `data` field. The structure of a single country object is shown below.

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "name": "United States",
      "iso2": "US",
      "iso3": "USA",
      "code": "USA",
      "officialName": "United States of America",
      "capital": "Washington, D.C.",
      "phoneCode": "+1",
      "currency": {
        "id": 1,
        "name": "US Dollar",
        "iso": "USD",
        "code": "USD",
        "symbol": "$",
        "minorUnit": 2
      },
      "regions": [
        {
          "id": 43,
          "name": "California",
          "iso": "US-CA",
          "capital": "Sacramento",
          "timezoneId": 81
        },
        {
          "id": 44,
          "name": "Texas",
          "iso": "US-TX",
          "capital": "Austin",
          "timezoneId": 79
        }
      ],
      "cultures": [
        {
          "id": 1,
          "iso": "en-US",
          "rtl": false,
          "language": {
            "id": 1,
            "name": "English",
            "iso": "en",
            "nativeName": "English"
          }
        }
      ],
      "timezones": [
        {
          "id": 81,
          "name": "America/Los_Angeles",
          "abbreviation": "PST",
          "offsetMinutes": -480,
          "dst": false,
          "currentOffsetMinutes": -480
        },
        {
          "id": 79,
          "name": "America/Chicago",
          "abbreviation": "CST",
          "offsetMinutes": -360,
          "dst": false,
          "currentOffsetMinutes": -360
        }
      ]
    }
  ],
  "error": null
}
```

### Error Responses

| Status | Code | Message | Reason |
| :--- | :--- | :--- | :--- |
| `500 Internal Server Error` | `1009` | An unexpected error occurred. | A general server-side error occurred, likely related to the database connection. |
