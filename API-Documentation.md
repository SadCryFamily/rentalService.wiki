# API Documentation

## Introduction

The API Documentation provides detailed information about the REST API endpoints and their functionalities in the Spring Boot project. This documentation aims to guide developers on how to interact with the API and perform various operations.

## Authentication and Authorization

To access the API endpoints, authentication and authorization are required using JSON Web Tokens (JWT). The JWTs are obtained by authenticating with the API server and are used to authorize subsequent requests. Follow the steps below to authenticate and obtain the JWT:

1. Register. Make a `POST` request to the `/signup` endpoint with new customer entity in the request body.
2. Confirm. Make a `POST` request to the `/activate` endpoint with username and activation code in request body.
3. Login. Make a `POST` request to the `/signin` endpoint with the username and password in the request body.
4. The server verifies the credentials and returns a JWT and username in the response.
5. Include the obtained JWT in the Authorization header for subsequent requests using the Bearer token scheme.

## API Endpoints

- [Customer API](https://github.com/SadCryFamily/rentalService/wiki/API-Documentation#customer)
- [Rental API](https://github.com/SadCryFamily/rentalService/wiki/API-Documentation#rental)

### Customer

**Register Customer**

- **Endpoint**: `POST /signup`
- **Description**: Register a new customer
- **Request Body**:
  - `customerFirstName(String)`: The first name of customer.
  - `customerLastName(String)`: The last name of customer.
  - `customerUsername(String)`: The username of customer. (Unique mandatory)
  - `customerEmail(String)`: The email of customer. (Unique mandatory)
  - `customerPassword(String)`: The password of customer.
- **Response**:
  - `201 Created`: Returns the string "Customer successfully created!" in response body.
  - `208 Already Reported`: Returs an error with description in response body.



**Activate Customer**

- **Endpoint**: `POST /activate`
- **Description**: Activate already-created customer with not confirmed email address.
- **Request Body**:
  - `username(String)`: The username of existed and not confirmed customer.
  - `activationCode(BigDecimal)`: The activation code from email message.
- **Response**:
  - `201 Created`: Returns the boolean "true" value in response body.
  - `406 Not Acceptable`: Returs an error with description in response body.
  - `400 Bad Request`: Returs an error with description in response body.

**Retry Activate Customer**

- **Endpoint**: `POST /resend-activation-code`
- **Description**: Needs to resend code after the major was expired in 10min.
- **Request Body**:
  - `customerEmail(String)`: The email of not confirmed customer with expired code credential. 
- **Response**:
  - `201 Created`: Returns the boolean "true" value in response body.
  - `400 Bad Request`: Returs an error with description in response body.


**Login Customer**

- **Endpoint**: `POST /signin`
- **Description**: Provides an JWT token for specified customer.
- **Request Body**:
  - `customerUsername(String)`: The username of customer.
  - `customerPassword(String)`: The password of customer.
- **Response**:
  - `202 Accepted`: Returns an username and JWT token in response body.
  - `400 Bad Request`: Returs an error with description in response body.

### Rental