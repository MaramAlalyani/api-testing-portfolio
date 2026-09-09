# DummyJSON API Testing Project

## 📋 Overview

This project demonstrates a complete API testing suite built with **Postman**, covering authentication, CRUD operations, and security testing against the [DummyJSON](https://dummyjson.com) public API.

The goal of this project was to practice real-world API testing skills: designing test cases, validating responses, handling authentication tokens, and identifying potential security issues.

---

## 🛠️ Tools & Technologies

- **Postman** — API client and test automation
- **JavaScript** — Postman test scripts (assertions)
- **DummyJSON API** — Public REST API used as the test target

---

## 📁 Project Structure

The Postman Collection is organized into the following sections:

### 1. Authentication
| Request | Method | Endpoint | Purpose |
|---|---|---|---|
| Login - Valid | POST | `/auth/login` | Verify successful login returns a valid access token |
| Login - Invalid | POST | `/auth/login` | Verify incorrect credentials are rejected |

### 2. Products (CRUD)
| Request | Method | Endpoint | Purpose |
|---|---|---|---|
| Get All Products | GET | `/products` | Retrieve full product list |
| Get Single Product | GET | `/products/1` | Retrieve a specific product by ID |
| Add Product | POST | `/products/add` | Create a new product (with Bearer Token) |
| Update Product | PUT | `/products/1` | Update an existing product |
| Delete Product | DELETE | `/products/1` | Delete a product |

### 3. Security Testing
| Request | Method | Endpoint | Purpose |
|---|---|---|---|
| Add Product - No Auth | POST | `/products/add` | Verify behavior when no authorization token is provided |

---

## ✅ Test Coverage

Each request includes automated assertions covering:

- **Status code validation** (200, 201, 400)
- **Response body validation** (field values, data types, existence checks)
- **Token management** — access token is automatically captured after login and reused across authenticated requests via Postman collection variables (`{{token}}`)

**Total: 8 requests | 16 automated test assertions**

---

## 🔐 Authentication Flow

1. `Login - Valid` sends credentials and receives an `accessToken`
2. The token is automatically stored in a collection variable:
   ```javascript
   pm.collectionVariables.set("token", jsonData.accessToken);
   ```
3. Subsequent requests (e.g., `Add Product`) use this token via Bearer Authentication:
   ```
   Authorization: Bearer {{token}}
   ```

---

## 🐞 Findings

### Missing Authorization Enforcement (Informational)

While testing `POST /products/add`, it was observed that the request succeeds (**201 Created**) even without an Authorization token.

**Severity:** High (if this were a production system with sensitive data)

**Expected:** `401 Unauthorized` when no token is provided
**Actual:** `201 Created` — request processed without any authentication check

**Note:** This is expected behavior for DummyJSON, as it is a public sandbox API not designed to enforce strict authorization. However, this test demonstrates the importance of verifying that write operations (POST/PUT/DELETE) properly enforce authentication in real production systems.

---

## 📚 Key Concepts Practiced

- HTTP methods: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`
- Status codes: `200`, `201`, `400`, `404`
- Positive and negative test case design
- Bearer Token authentication
- Postman collection variables
- Writing and interpreting automated test assertions
- Distinguishing between actual bugs and spec-compliant behavior
- Professional bug report writing

---

## 🚀 How to Run This Collection

1. Import the `.postman_collection.json` file into Postman
2. Run `Login - Valid` first to populate the `{{token}}` variable
3. Run remaining requests individually, or use Postman's **Collection Runner** to execute all tests at once

---

## 👤 Author

Built as part of a self-directed learning journey into API Testing and QA fundamentals.
