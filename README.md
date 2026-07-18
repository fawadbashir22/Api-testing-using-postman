# ReqRes API Testing with Postman

This repository demonstrates REST API testing using the **ReqRes Demo API** with **Postman**. It covers CRUD-related API operations, automated test scripts, API chaining, and data-driven testing.

## Features

### HTTP Methods Tested

* **GET** – Retrieve user details and validate the response.
* **POST** – Create new users using request body data.
* **DELETE** – Delete a user using an ID obtained from a previous API request.

## Test Scenarios

* Status code validation
* Response time validation
* Response body validation
* Data type validation
* JSON Schema validation using Ajv
* Environment and collection variable usage
* JavaScript test scripting in Postman

## Data-Driven Testing

Implemented data-driven testing using the **Collection Runner** with a **CSV/Excel data file**. Multiple test iterations are executed automatically by reading different user names and email addresses from the data file, allowing the same POST request to be tested with different inputs.

## API Chaining

Implemented API chaining by passing data between requests:

1. Execute a **GET** request to retrieve the user details.
2. Extract the **user ID** from the response.
3. Store the ID in a Postman **environment variable**.
4. Use the stored environment variable in the **DELETE** request to delete the corresponding user.

This demonstrates how dependent API requests can be automated within a Postman collection.

## Tools & Technologies

* Postman
* JavaScript
* ReqRes Demo API
* Ajv (JSON Schema Validation)
* Collection Runner
* CSV/Excel Test Data

## Project Purpose

The purpose of this project is to practice and demonstrate API testing concepts, including request validation, automated assertions, data-driven testing, variable management, and API chaining using Postman.

> **Note:** ReqRes is a public demo REST API intended for learning and testing purposes. Some endpoints simulate CRUD operations and do not persist data on the server.
