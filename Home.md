# Welcome to the WarrantyBee API Documentation

![Build Status](https://github.com/WarrantyBee/WarrantyBee.API/actions/workflows/build.yml/badge.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

Welcome to the official home for the WarrantyBee REST API! This document is your guide to understanding and interacting with our API. Whether you're looking to integrate your application with our services or explore the data we have, you're in the right place. Our API is designed to be predictable, powerful, and easy to use.

## 🚀 Getting Started

Getting started with the WarrantyBee API is a straightforward process. Follow these three steps:

1.  **Sign Up & Get Your Token**: Register for an account and use the `/auth/login` endpoint to receive your JSON Web Token (JWT).
2.  **Make Your First Request**: Use your token to make an authenticated request to a protected endpoint, like retrieving your user profile.
3.  **Explore the Documentation**: Dive into the detailed documentation for each endpoint to understand its capabilities and parameters.

## Base URL

All URLs referenced in this documentation have the following base:

```
https://localhost:8080/api
```

## 🔑 Authentication

The WarrantyBee API secures endpoints using **JSON Web Tokens (JWT)**. You must include a valid token in all authenticated requests.

To authenticate a request, you must provide the token in the `Authorization` header, using the `Bearer` schema.

> **Authorization Header**
>
> ```
> Authorization: Bearer <YOUR_JWT_TOKEN>
> ```

You can obtain a JWT by sending a `POST` request to the `/auth/login` endpoint with your email and password.

## 📝 API Response Structure

We use a consistent and predictable JSON structure for all API responses to make handling them as simple as possible.

### ✅ Successful Response

A successful response is indicated by a `2xx` HTTP status code and the `success` field being `true`. The requested data is contained within the `data` field.

```diff
+ {
+   "success": true,
+   "data": {
+     "userId": "some-uuid",
+     "firstName": "John",
+     "lastName": "Doe"
+   },
+   "error": null
+ }
```

### ❌ Error Response

An error response is indicated by a `4xx` or `5xx` HTTP status code and the `success` field being `false`. Details about the error are contained within the `error` object.

```diff
- {
-   "success": false,
-   "data": null,
-   "error": {
-     "code": 401,
-     "message": "Invalid credentials provided."
-   }
- }
```

## 🛑 Error Handling

In addition to the error response body, we use standard HTTP status codes to indicate the success or failure of a request.

| Status Code                 | Meaning      | Description                                                                |
| :-------------------------- | :----------- | :------------------------------------------------------------------------- |
| `200 OK`                    | Success      | The request was successful.                                                |
| `201 Created`               | Success      | The resource was successfully created.                                     |
| `400 Bad Request`           | Client Error | The request was malformed, such as having missing or invalid parameters.   |
| `401 Unauthorized`          | Client Error | Authentication failed. The provided token is missing, invalid, or expired. |
| `403 Forbidden`             | Client Error | You do not have permission to access this resource.                        |
| `404 Not Found`             | Client Error | The requested resource could not be found.                                 |
| `429 Too Many Requests`     | Client Error | You have exceeded the rate limit. Please wait before making new requests.  |
| `500 Internal Server Error` | Server Error | Something went wrong on our end. Please try again later.                   |

## 🧭 API Endpoints

Our API is organized into logical resources. You can find detailed information about each endpoint, including required parameters, and example requests and responses, on their respective pages.

- **[Authentication](https/github.com/WarrantyBee/WarrantyBee.API/wiki/Authentication)**: Manage user sessions, registration, and password recovery.
- **[Users](https://github.com/WarrantyBee/WarrantyBee.API/wiki/Users)**: Access and manage user profiles.
- **[Countries](https://github.com/WarrantyBee/WarrantyBee.API/wiki/Countries)**: Retrieve details about supported countries.
- **[Developer Setup](./setup.md)**: How to set up the development environment.

We are constantly expanding the API. Upcoming resources will include:

- Products
- Warranties
- Claims

## 👨‍💻 Developer Setup

To get the API up and running on your local machine, please follow the detailed instructions in our **[Developer Setup Guide](https://github.com/WarrantyBee/WarrantyBee.API/wiki/Developer-Setup)**. This guide will walk you through cloning the repository, installing dependencies, and configuring your environment.

## 🤝 Contribution

We welcome contributions from the community! If you're interested in improving the WarrantyBee API, please read our **[Contributing Guidelines](https://github.com/WarrantyBee/WarrantyBee.API/wiki/Contribution)** to learn how you can get involved. Whether it's reporting a bug, proposing a new feature, or submitting a pull request, your help is greatly appreciated.
