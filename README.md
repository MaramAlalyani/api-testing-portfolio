# DummyJSON API Testing Project

## 📋 Overview

A complete API test suite built with **Postman**, covering authentication, CRUD operations, negative testing, and a security observation against the public [DummyJSON](https://dummyjson.com) API.

The goal of this project is to practice real-world API testing: designing test cases, writing automated assertions, handling authentication tokens, using environments, and running the whole suite with the Collection Runner.

---

## 🛠️ Tools & Technologies

- **Postman** — API client, test scripts, Environments, Collection Runner
- **JavaScript** — Postman test scripts (assertions)
- **DummyJSON API** — public REST API used as the test target

---

## 📁 Repository Contents

| File | Description |
|---|---|
| `api-testing-collection.json` | The Postman Collection (8 requests with tests) |
| `dummyjson-dev.postman_environment.json` | Environment file (contains only `base_url`, no secrets) |
| `screenshots/runner-results.png` | Collection Runner result (15/15 passed) |
| `README.md` | Project documentation |

---

## 🧪 Test Suite

### Authentication
| Request | Method | Endpoint | Purpose |
|---|---|---|---|
| Login - Valid | POST | `/auth/login` | Valid credentials return a token and the correct username |
| Login - Invalid | POST | `/auth/login` | Wrong password is rejected with an error message |

### Products (CRUD)
| Request | Method | Endpoint | Purpose |
|---|---|---|---|
| Get All Products | GET | `/products` | Returns a list of products |
| Get single product | GET | `/products/1` | Returns the product with the requested ID |
| Add product | POST | `/products/add` | Creates a product (with Bearer Token) |
| Update product | PUT | `/products/1` | Updates a product |
| Delete product | DELETE | `/products/1` | Deletes a product |

### Security Observation
| Request | Method | Endpoint | Purpose |
|---|---|---|---|
| Add Product - No Auth | POST | `/products/add` | Documents behavior when no token is sent |

**Total: 8 requests | 15 automated assertions**

---

## ✅ Latest Run Result

Executed with Postman **Collection Runner** using the `DummyJSON - Dev` environment:

| Metric | Result |
|---|---|
| Assertions passed | **15** |
| Assertions failed | **0** |
| Errors | **0** |

![Collection Runner results](screenshots/runner-results.png)

---

## 🌍 Environments

The base URL is stored in an environment variable instead of being hardcoded in every request:

| Variable | Value |
|---|---|
| `base_url` | `https://dummyjson.com` |

Requests use it like this: `{{base_url}}/products`.
Switching to another environment (e.g. staging) only requires changing this one value.

---

## 🔐 Authentication Flow

1. `Login - Valid` sends credentials and receives an `accessToken`
2. The token is stored automatically in a collection variable:
   ```javascript
   pm.collectionVariables.set("token", jsonData.accessToken);
   ```
3. Authenticated requests use it as a Bearer Token: `{{token}}`

---

## 🐞 Findings

### Write operation accepted without a token (Informational)

`POST /products/add` returns **201 Created** even when no Authorization token is sent.

- **Expected (in a production system):** `401 Unauthorized`
- **Actual:** `201 Created`

DummyJSON is a public sandbox that is intentionally open for practice, so this is expected here. The test `Add Product - No Auth` documents this known behavior. In a real system, a write operation that succeeds without authentication would be a high-severity security issue.

---

## 🚀 How to Run

1. Import `api-testing-collection.json` into Postman
2. Import the environment file and select **DummyJSON - Dev** (top-right dropdown)
3. Open **Runner** and run the Collection. `Login - Valid` must run first so the token is stored
4. Optional (command line): `newman run api-testing-collection.json -e dummyjson-dev.postman_environment.json`

---

## 📚 Concepts Practiced

- HTTP methods and status codes (200, 201, 400)
- Positive and negative test design
- Bearer Token authentication and collection variables
- Environments and the Collection Runner
- Distinguishing real bugs from spec-compliant behavior
- Writing professional bug reports

---

## 👤 Author

Maram Alalyani — built as part of a self-directed learning path in API Testing and QA.
