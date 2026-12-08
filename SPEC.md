# Blog REST API — Complete Project Specification

**Project name:** Blog REST API  
**Category:** Backend Development  
**Stack:** Node.js, Express.js, MongoDB, Mongoose  
**Authentication:** bcrypt and JWT  
**Testing:** Jest and Supertest  
**API documentation:** Swagger / OpenAPI  
**Version control:** Git and GitHub  

> This document is the master specification for understanding, building, testing, deploying, and explaining the Blog REST API in interviews. It describes the intended design. Update implementation status and endpoint behavior to match the code actually delivered.

---

## 1. Project overview

### 1.1 What is the project?

The Blog REST API is a backend application for a blogging platform. It exposes HTTP endpoints that allow users to register and log in, create and manage blog posts, publish articles, comment on posts, and like content.

A frontend web or mobile application communicates with the backend through JSON-based REST APIs.

### 1.2 Problem statement

A blogging platform needs a backend that can securely manage users, articles, and interactions. It must ensure that:
- users can register and authenticate securely;
- only permitted users can access protected operations;
- authors can manage their own posts;
- readers can discover published content and interact with it;
- administrators can perform permitted moderation tasks;
- invalid requests and unexpected errors are handled consistently.

### 1.3 Objectives

1. Design a maintainable backend architecture.
2. Build RESTful APIs with Express.js.
3. Store application data in MongoDB.
4. Implement password hashing and JWT authentication.
5. Implement role-based and ownership-based authorization.
6. Build blog CRUD and draft/publish workflows.
7. Add validation, error handling, and security controls.
8. Implement pagination, filtering, sorting, and search.
9. Add comments, likes, and image uploads.
10. Test, document, version-control, and deploy the API.

### 1.4 Scope

**Core features**
- User registration and login.
- Authenticated user profile retrieval.
- Blog creation, retrieval, editing, deletion, and publishing.
- Draft and published states.
- Role and ownership checks.
- Comments and likes.
- Pagination, filtering, sorting, and search.
- Image uploads.
- Automated tests and API documentation.

**Possible future enhancements**
- Email verification and password reset.
- Refresh-token rotation and revocation.
- Redis caching.
- Background jobs and notifications.
- Content moderation.
- CI/CD, monitoring, and load testing.

---

## 2. Technology stack

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime for the backend |
| Express.js | HTTP server and routing framework |
| MongoDB | Document database |
| Mongoose | Schemas, models, validation, and database access |
| bcrypt | Password hashing |
| JSON Web Token (JWT) | Signed authentication tokens |
| express-validator | Request validation |
| Multer | Multipart file handling |
| Cloudinary | External image storage and delivery |
| Helmet | Security-related HTTP headers |
| CORS | Cross-origin access configuration |
| express-rate-limit | Request rate limiting |
| Jest | Test runner and assertions |
| Supertest | HTTP endpoint testing |
| Swagger / OpenAPI | API documentation |
| Git and GitHub | Version control and collaboration |

Technology choices are trade-offs, not universal rules. The implementation should be able to explain why each dependency is used and what alternatives exist.

---

## 3. System architecture

### 3.1 High-level architecture

```text
Web / Mobile Client / Postman
            |
         HTTP/JSON
            |
       Express Server
            |
          Routes
            |
       Middleware
   (auth, roles, validation)
            |
        Controllers
            |
     Services (as needed)
            |
      Mongoose Models
            |
         MongoDB

Image upload flow:
Client -> Upload Route -> Multer -> Cloudinary
                                  |
                         Image URL stored in MongoDB
```

### 3.2 Responsibilities of each layer

**Client layer**
- Sends HTTP requests.
- Supplies request parameters, body data, and authentication credentials.
- Displays the API response.

**Routes layer**
- Defines endpoint paths and HTTP methods.
- Connects routes to middleware and controller functions.

**Middleware layer**
- Authenticates requests.
- Checks roles and permissions.
- Validates input.
- Applies rate limits and other cross-cutting checks.
- Forwards errors to error-handling middleware.

**Controller layer**
- Handles HTTP-specific concerns.
- Reads validated request data.
- Calls business logic.
- Sends the appropriate status code and response.

**Service layer**
- Holds reusable business rules when separating them from controllers is useful.
- Coordinates operations involving multiple models or external services.
- Avoid creating unnecessary abstraction for simple operations.

**Model layer**
- Defines document schemas, field constraints, indexes, and references.
- Provides the Mongoose interface to MongoDB.

**Database layer**
- Persists users, blogs, comments, and likes.

### 3.3 Request lifecycle example: create a blog

1. The client sends `POST /api/blogs` with a valid access token and blog data.
2. Express parses the request.
3. The router matches the endpoint.
4. Authentication middleware verifies the token and attaches the authenticated user to the request.
5. Authorization middleware checks whether the user has permission to create a blog.
6. Validation middleware checks the submitted fields.
7. The controller calls the relevant business logic.
8. The server derives the author ID from the authenticated user, not from client input.
9. Mongoose validates and saves the document.
10. The API returns a success response.

### 3.4 Suggested folder structure

```text
blog-rest-api/
├── src/
│   ├── config/
│   │   ├── database.js
│   │   └── cloudinary.js
│   ├── controllers/
│   │   ├── auth.controller.js
│   │   ├── user.controller.js
│   │   ├── blog.controller.js
│   │   ├── comment.controller.js
│   │   └── like.controller.js
│   ├── middleware/
│   │   ├── auth.middleware.js
│   │   ├── role.middleware.js
│   │   ├── validate.middleware.js
│   │   ├── error.middleware.js
│   │   └── rateLimit.middleware.js
│   ├── models/
│   │   ├── User.js
│   │   ├── Blog.js
│   │   ├── Comment.js
│   │   └── Like.js
│   ├── routes/
│   │   ├── auth.routes.js
│   │   ├── user.routes.js
│   │   ├── blog.routes.js
│   │   ├── comment.routes.js
│   │   └── like.routes.js
│   ├── services/
│   │   ├── auth.service.js
│   │   └── blog.service.js
│   ├── validators/
│   │   ├── auth.validator.js
│   │   └── blog.validator.js
│   ├── utils/
│   │   ├── asyncHandler.js
│   │   └── generateToken.js
│   ├── app.js
│   └── server.js
├── tests/
├── docs/
├── .env                 # local only; never commit
├── .env.example         # safe variable names/placeholders
├── .gitignore
├── package.json
└── README.md
```

---

## 4. Database design

### 4.1 User collection

| Field | Type | Purpose |
|---|---|---|
| name | String | User's display name |
| email | String | Unique login email |
| password | String | bcrypt password hash |
| role | String | `admin`, `author`, or `reader` |
| profileImage | String | Optional image URL |
| createdAt | Date | Account creation timestamp |
| updatedAt | Date | Last update timestamp |

**Rules**
- Normalize email consistently and enforce uniqueness with a database index.
- Never store plain-text passwords.
- Exclude password hashes from ordinary query results and API responses.
- Public registration must not let a user choose an elevated role. Assign a safe default role on the server.
- Validate role changes through a separately protected administrative workflow.

### 4.2 Blog collection

| Field | Type | Purpose |
|---|---|---|
| title | String | Blog title |
| content | String | Blog body |
| author | ObjectId reference | User who owns the blog |
| category | String | Blog category |
| tags | Array of Strings | Searchable tags |
| coverImage | String | Optional image URL |
| status | String | `draft` or `published` |
| publishedAt | Date | Publication timestamp |
| createdAt | Date | Creation timestamp |
| updatedAt | Date | Last update timestamp |

### 4.3 Comment collection

| Field | Type | Purpose |
|---|---|---|
| content | String | Comment body |
| author | ObjectId reference | User who wrote it |
| blog | ObjectId reference | Blog being discussed |
| createdAt | Date | Creation timestamp |
| updatedAt | Date | Last update timestamp |

### 4.4 Like collection

| Field | Type | Purpose |
|---|---|---|
| user | ObjectId reference | User who liked the blog |
| blog | ObjectId reference | Blog that received the like |
| createdAt | Date | Like timestamp |

Create a **unique compound index** on `{ user, blog }` so a user cannot create duplicate likes for the same blog.

### 4.5 Relationships

- One user can author many blogs.
- Each blog has one author.
- One blog can have many comments.
- One user can write many comments.
- One blog can receive likes from many users.
- One user can like many blogs.

A Mongoose `ref` describes a relationship for population; it does not by itself guarantee that the referenced document exists. Validate references where required.

### 4.6 Indexing considerations

Potential indexes include:
- unique index on normalized user email;
- compound unique index on `{ user, blog }` in Like;
- indexes supporting common blog filters and sort order;
- indexes on comment `blog` and creation time.

Choose indexes based on actual query patterns and inspect query performance. Indexes improve some reads but consume storage and add write overhead.

---

## 5. Phase-by-phase implementation plan

This project is learned in two rounds:

- **Round 1 — Understand the complete workflow:** study all phases, architecture, concepts, code patterns, API behavior, tests, and interview explanations. Do not stop after each phase to build it.
- **Round 2 — Independent implementation:** start from an empty folder and implement, test, debug, and explain the project phase by phase.

### Phase 1 — Requirements and architecture

**Goal:** Understand what the system must do before implementation.

Tasks:
- Identify user roles and use cases.
- Define functional and non-functional requirements.
- Identify API resources.
- Design the request lifecycle and component boundaries.
- Plan database entities and relationships.

**Interview explanation:**  
"I began by identifying the system's requirements and user roles. I then designed the API resources, database relationships, and backend layers so that each component has a clear responsibility."

### Phase 2 — Project setup

**Goal:** Initialize the Node.js and Express application.

Tasks:
- Initialize npm and configure scripts.
- Install only required dependencies.
- Create the folder structure.
- Configure environment variables.
- Separate app configuration from server startup.
- Establish a database connection.

Important files:
- `package.json`
- `src/app.js`
- `src/server.js`
- `src/config/database.js`
- `.env.example`

**Interview explanation:**  
"I separated application configuration from server startup and organized the code into modules. This makes the application easier to test, maintain, and extend."

### Phase 3 — Express.js and REST APIs

**Goal:** Understand how the server receives and processes HTTP requests.

Concepts:
- Node.js and Express.js.
- HTTP methods and status codes.
- Routes and controllers.
- Middleware and `next()`.
- Request parameters, query strings, and request bodies.
- JSON responses.

Common methods:

| Method | Typical purpose |
|---|---|
| GET | Retrieve a resource |
| POST | Create a resource or trigger an operation |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Delete a resource |

Example endpoints:

```http
GET /api/health
GET /api/blogs
POST /api/blogs
PATCH /api/blogs/:id
DELETE /api/blogs/:id
```

**Interview explanation:**  
"Express handles incoming HTTP requests. Routes match the endpoint, middleware performs reusable checks, and controllers coordinate the requested operation and response."

### Phase 4 — MongoDB and Mongoose

**Goal:** Connect the backend to MongoDB and define data models.

Concepts:
- Database, collection, and document.
- Mongoose schemas and models.
- CRUD operations.
- ObjectId references and `populate()`.
- Schema validation and indexes.
- Connection errors and configuration.

Common methods:

| Operation | Mongoose method |
|---|---|
| Create | `Model.create()` |
| Read many | `Model.find()` |
| Read one | `Model.findById()` |
| Update | `findByIdAndUpdate()` or load-modify-save |
| Delete | `findByIdAndDelete()` |

Validate IDs and input before database operations. For updates, use appropriate validators or load-modify-save logic. Never allow untrusted fields such as `author` or `role` to be changed through unrestricted request-body updates.

**Interview explanation:**  
"I used MongoDB for document storage and Mongoose to define schemas, validation rules, indexes, and references. This provides a structured way to work with MongoDB from Node.js."

### Phase 5 — Authentication

**Goal:** Verify the identity of users.

Registration workflow:
1. Receive registration details.
2. Validate and normalize the input.
3. Check whether the email is already registered.
4. Hash the password with bcrypt.
5. Assign the default role on the server.
6. Save the user.
7. Return safe user information.

Login workflow:
1. Receive email and password.
2. Find the user by normalized email.
3. Compare the submitted password with the stored hash.
4. Generate a signed access token after successful verification.
5. Return the token and safe user information.

JWT has three sections:
- Header.
- Payload.
- Signature.

JWT payloads are encoded, not encrypted. Do not put passwords, secrets, or sensitive personal information in the payload. Configure an expiration and verify the expected signing algorithm.

**Interview explanation:**  
"I used bcrypt to hash passwords and JWT for signed access tokens. On login, the server verifies the password and issues a token. Protected requests then present that token for verification."

### Phase 6 — Authorization

**Goal:** Decide what an authenticated user is allowed to do.

Authentication asks, "Who are you?" Authorization asks, "What are you allowed to do?"

Example roles:
- **Admin:** permitted administrative and moderation actions.
- **Author:** create blogs and manage owned blogs.
- **Reader:** read published content and interact with it.

Authorization checks:
- verify the required role;
- verify resource ownership;
- allow explicitly authorized administrative overrides;
- reject access when the required permission is missing.

Never trust a user ID, role, or owner ID supplied in the request body. Use the authenticated identity established by middleware.

**Interview explanation:**  
"I implemented role-based access control and resource ownership checks. Authentication verifies identity, while authorization ensures users can perform only permitted operations."

### Phase 7 — Blog management

**Goal:** Implement the main blog functionality.

Features:
- Create a blog.
- List published blogs.
- Retrieve a blog by ID.
- Update an owned blog.
- Delete an owned blog.
- Save drafts.
- Publish drafts.

Blog lifecycle:

```text
Create
  |
  v
Draft
  |
  v
Publish
  |
  v
Visible to readers
  |
  v
Update / Unpublish / Delete (as permitted)
```

Rules:
- Derive the author from the authenticated user.
- Only the owner or an authorized administrator can modify a blog.
- Public readers should not receive draft content.
- Use an explicit allowlist of updateable fields.
- Validate state transitions and publication permissions.

**Interview explanation:**  
"I implemented blog CRUD operations with ownership-based authorization and a draft/published state. Authors can prepare content as drafts before making it visible to readers."

### Phase 8 — Validation and sanitization

**Goal:** Reject malformed or unsafe input before business logic runs.

Examples:
- required name and title;
- valid email format;
- password policy;
- bounded title and content lengths;
- valid ObjectId parameters;
- allowed enum values for roles and blog status;
- safe query parameter ranges.

Use request validation (for example, `express-validator`) and schema validation. Sanitize or constrain inputs appropriate to the field and output context. Validation does not replace safe output encoding in the frontend.

**Interview explanation:**  
"I validate request data before it reaches the controller and use schema constraints as a second layer. This prevents malformed data from being stored and makes API behavior predictable."

### Phase 9 — Centralized error handling

**Goal:** Return consistent error responses.

Common status codes:

| Code | Meaning |
|---|---|
| 200 | Successful request |
| 201 | Resource created |
| 204 | Successful request with no response body |
| 400 | Invalid request |
| 401 | Authentication missing or invalid |
| 403 | Authenticated but not permitted |
| 404 | Resource not found |
| 409 | Conflict, such as duplicate resource |
| 422 | Semantically invalid input (if used consistently) |
| 429 | Rate limit exceeded |
| 500 | Unexpected server error |

Handle:
- validation errors;
- malformed JSON;
- invalid ObjectIds;
- duplicate-key errors;
- missing resources;
- unexpected exceptions.

Use an async error-forwarding pattern compatible with the Express version. Do not expose stack traces, secrets, or internal database details to clients. Log useful diagnostic information securely on the server.

**Interview explanation:**  
"I centralized error handling so endpoints return consistent status codes and response formats. The API exposes safe messages to clients while keeping diagnostic details in server logs."

### Phase 10 — Pagination, filtering, sorting, and search

**Goal:** Make listing endpoints usable and efficient as data grows.

Examples:

```http
GET /api/blogs?page=1&limit=10
GET /api/blogs?category=technology
GET /api/blogs?sort=createdAt
GET /api/blogs?search=nodejs
```

Concepts:
- query parameters;
- `skip()` and `limit()`;
- controlled sort fields and sort direction;
- safe filter construction;
- search strategy and indexes;
- maximum page size.

Never pass arbitrary client-supplied objects directly into MongoDB queries. Allowlist filter and sort fields, bound page sizes, and escape or otherwise safely handle search input.

**Interview explanation:**  
"I added pagination, filtering, sorting, and search to make blog retrieval more practical. I constrain query parameters and use indexes based on common access patterns."

### Phase 11 — Comments and likes

**Goal:** Support user interactions with blogs.

Comment workflow:
1. An authenticated user selects a published blog.
2. The user submits comment text.
3. The API validates the blog and comment.
4. The comment is stored with the authenticated author and blog reference.
5. The API returns the created comment.

Like workflow:
1. An authenticated user selects a blog.
2. The API checks the user-blog pair.
3. The API creates or removes the like according to the chosen toggle behavior.
4. A unique compound index prevents duplicate likes.

Also define who can edit or delete comments and how moderation works. Consider atomic database operations to avoid race conditions.

**Interview explanation:**  
"I used separate Comment and Like collections so interactions can be queried independently without continually growing the blog document. A compound unique index prevents duplicate likes."

### Phase 12 — Image uploads

**Goal:** Allow profile and blog cover images to be uploaded.

Workflow:
1. Client sends `multipart/form-data`.
2. Multer processes the file.
3. Server validates size and actual file content/type.
4. Server uploads the file to Cloudinary.
5. MongoDB stores the returned URL and, where needed, the provider asset identifier.
6. API returns safe image metadata.

Security and reliability:
- enforce file-size limits;
- allow only supported image formats;
- validate file content, not only the extension or MIME header;
- use safe generated filenames;
- do not trust client-provided paths;
- restrict upload permissions;
- clean up orphaned cloud assets when appropriate.

**Interview explanation:**  
"I used Multer to handle multipart uploads and Cloudinary for external image storage. The database stores image references rather than large binary image files."

### Phase 13 — API security

**Goal:** Apply security controls across the application.

Controls:
- bcrypt password hashing;
- secure JWT secret management, expiry, and verification;
- role and ownership checks;
- request validation and safe query construction;
- rate limiting, especially for authentication routes;
- Helmet security headers;
- explicit CORS origin configuration;
- request body and upload size limits;
- safe error responses and secure logging;
- dependency updates and secret management.

CORS is not authentication. Rate limiting reduces abuse but does not by itself prevent every denial-of-service attack. If cookies are used for authentication, assess CSRF protection and cookie settings. If bearer tokens are used, choose storage and refresh-token handling carefully.

**Interview explanation:**  
"I applied defense-in-depth: authentication, authorization, validation, rate limiting, secure headers, controlled CORS, and safe error handling. No single middleware is treated as a complete security solution."

### Phase 14 — Automated testing

**Goal:** Verify expected behavior and failure cases.

Tools:
- Jest for test execution and assertions.
- Supertest for HTTP requests against the application.

Test types:
- unit tests for isolated functions and business rules;
- integration tests for connected components;
- API tests for endpoint behavior.

Example test scenarios:

| Area | Test |
|---|---|
| Registration | Valid registration succeeds |
| Registration | Duplicate email is rejected |
| Login | Incorrect password is rejected |
| Authentication | Missing or invalid token is rejected |
| Authorization | Insufficient role is rejected |
| Blog | Authorized author creates a blog |
| Ownership | Another author cannot edit the blog |
| Validation | Empty title is rejected |
| Comments | Valid comment is created |
| Likes | Duplicate likes are prevented |
| Pagination | Page size is bounded |

Use a separate test database or isolated test environment. Tests must never modify production data. Clean up test records and avoid relying on test execution order.

**Interview explanation:**  
"I used Jest and Supertest to test successful requests and failure cases, including validation, authentication, authorization, and database behavior, against an isolated test environment."

### Phase 15 — API documentation

**Goal:** Make the API understandable to frontend developers and other consumers.

Use Swagger / OpenAPI to document:
- endpoint path and HTTP method;
- parameters and request body;
- authentication requirements;
- success response schemas;
- error status codes and response schemas;
- example requests and responses.

Example endpoint:

```http
POST /api/auth/login
```

Example request:

```json
{
  "email": "user@example.com",
  "password": "example-password"
}
```

Use fictional credentials in documentation. Keep the OpenAPI specification synchronized with the implemented API.

**Interview explanation:**  
"I documented the API with OpenAPI so developers can inspect endpoints, request formats, authentication requirements, and response structures."

### Phase 16 — Git and GitHub

**Goal:** Maintain a clear development history and professional repository.

Tasks:
- initialize Git;
- commit small, meaningful changes;
- use feature branches where useful;
- review changes before merging;
- maintain `.gitignore`;
- include `.env.example` but never commit real secrets;
- write a README with setup, scripts, features, and API documentation links.

Example branch names:

```text
main
develop
feature/authentication
feature/blog-management
feature/comments
feature/testing
```

**Interview explanation:**  
"I used Git to track changes and keep development organized. I documented setup instructions and excluded environment secrets from the repository."

### Phase 17 — Deployment

**Goal:** Make the API accessible outside the local development environment.

Checklist:
- configure production environment variables;
- configure production database access and network permissions;
- use the hosting provider's assigned `PORT`;
- configure allowed CORS origins;
- configure production logging;
- ensure secrets are not exposed;
- deploy the backend;
- run health checks and smoke tests;
- verify critical API flows in production.

Example environment variable names:

```env
PORT=
MONGODB_URI=
JWT_SECRET=
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
```

Do not put real values in this document or commit them to Git.

**Interview explanation:**  
"I prepared the application for deployment using environment-specific configuration, a production database, provider-assigned port configuration, and post-deployment API checks."

### Phase 18 — Final review and system design

**Goal:** Be able to explain the whole system and justify its decisions.

Review:
- architecture and request lifecycle;
- REST endpoint design;
- middleware order;
- authentication and authorization;
- password hashing and JWT;
- MongoDB schemas, references, and indexes;
- validation and error handling;
- pagination and query performance;
- comments, likes, and uploads;
- security controls;
- automated tests;
- API documentation;
- deployment and future scaling.

**Interview explanation:**  
"This project helped me understand the backend development lifecycle, from requirements and architecture to database integration, API development, security, testing, documentation, and deployment."

---

## 6. API endpoint reference

The following is the proposed API contract. Final route names, access rules, and response shapes must match the actual implementation and Swagger documentation.

### 6.1 Authentication

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| POST | `/api/auth/register` | Register a user | Public |
| POST | `/api/auth/login` | Log in | Public |
| GET | `/api/auth/me` | Get current user | Authenticated |

### 6.2 Users

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| GET | `/api/users` | List users | Admin |
| GET | `/api/users/:id` | Get user details | Authorized |
| PATCH | `/api/users/:id` | Update profile | Owner/Admin |
| DELETE | `/api/users/:id` | Delete user | Admin or controlled owner flow |

### 6.3 Blogs

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| GET | `/api/blogs` | List published blogs | Public |
| GET | `/api/blogs/:id` | Get blog details | Public if published; owner/admin rules for drafts |
| POST | `/api/blogs` | Create blog | Author/Admin |
| PATCH | `/api/blogs/:id` | Update blog | Owner/Admin |
| DELETE | `/api/blogs/:id` | Delete blog | Owner/Admin |
| PATCH | `/api/blogs/:id/publish` | Publish blog | Owner/Admin |

### 6.4 Comments

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| POST | `/api/blogs/:id/comments` | Add comment | Authenticated |
| GET | `/api/blogs/:id/comments` | List comments | Public |
| PATCH | `/api/comments/:id` | Update comment | Owner/Admin |
| DELETE | `/api/comments/:id` | Delete comment | Owner/Admin |

### 6.5 Likes

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| POST | `/api/blogs/:id/like` | Add/remove like | Authenticated |
| GET | `/api/blogs/:id/likes` | Get like information | Public |

### 6.6 Uploads

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| POST | `/api/uploads/profile` | Upload profile image | Authenticated |
| POST | `/api/uploads/blog-cover` | Upload blog cover | Author/Admin |

---

## 7. Core backend concepts for interviews

### 7.1 What is REST?

REST is an architectural style for designing networked applications. RESTful APIs commonly model resources, use standard HTTP methods, and communicate through stateless requests.

### 7.2 What is middleware?

Middleware is a function that runs during the request-response lifecycle. It can inspect or modify the request, perform authentication or validation, end the response, or pass control to the next middleware.

### 7.3 What is JWT?

JSON Web Token is a compact token format that can carry signed claims. The server verifies the signature and relevant claims, such as expiry, before accepting a token.

### 7.4 What is bcrypt?

bcrypt is a password-hashing function designed for password storage. The application verifies a submitted password against the stored hash; it does not decrypt the hash.

### 7.5 What is Mongoose?

Mongoose is an object data modeling library for MongoDB and Node.js. It provides schemas, models, validation, middleware, indexes, and query helpers.

### 7.6 What is pagination?

Pagination divides a large result set into smaller pages. It controls response size and can reduce unnecessary database work.

### 7.7 What is indexing?

An index is a data structure that helps MongoDB find documents efficiently. Indexes can speed up matching and sorting queries but use storage and add write overhead.

### 7.8 What is CORS?

Cross-Origin Resource Sharing is a browser-enforced mechanism that controls whether a web page from one origin can access resources from another origin. It does not authenticate users.

### 7.9 What is rate limiting?

Rate limiting restricts how many requests a client can make in a given period. It can reduce brute-force attempts and abusive traffic.

### 7.10 What is centralized error handling?

It is a shared mechanism for converting application errors into consistent HTTP responses while keeping internal diagnostic details out of client responses.

### 7.11 What is the difference between PUT and PATCH?

PUT generally replaces a resource representation. PATCH applies a partial modification. The exact behavior should be documented by the API.

### 7.12 What is the difference between 401 and 403?

- `401 Unauthorized`: authentication is missing, invalid, or insufficiently established.
- `403 Forbidden`: the server understands the request, but the authenticated user is not permitted to perform it.

---

## 8. Technical decisions and trade-offs

| Decision | Reason | Trade-off to understand |
|---|---|---|
| MongoDB | Document-oriented data model | Relationships and consistency need deliberate design |
| Mongoose | Schema and validation support | Adds an abstraction over the MongoDB driver |
| Separate Comment model | Keeps blog documents manageable | Listing comments requires additional queries |
| Separate Like model | Supports unique user-blog likes | Requires an index and additional writes |
| JWT access tokens | Signed token-based request authentication | Revocation and refresh-token lifecycle need design |
| bcrypt | Password hashing | Hashing adds computational cost by design |
| Cloudinary | External image storage and delivery | Adds a third-party dependency and possible cost |
| Pagination | Limits response size | Offset pagination can become expensive at large offsets |
| Central error middleware | Consistent error responses | Async errors must be forwarded correctly |
| Jest and Supertest | Automated API verification | Tests require isolated and reliable test data |

Be ready to explain why a different approach might be preferable under different requirements.

---

## 9. Limitations and future improvements

Possible improvements after the core project is stable:

1. Email verification.
2. Password reset workflow.
3. Refresh-token rotation, revocation, and secure storage.
4. Redis caching for frequently requested content.
5. Background jobs for email and image processing.
6. Advanced search using a dedicated search service if required.
7. Structured logging and application monitoring.
8. CI/CD pipeline.
9. Database backup and recovery strategy.
10. Load and performance testing.
11. Content moderation and reporting.
12. More granular permissions.
13. API versioning.
14. Horizontal scaling and load balancing when traffic requires it.

Do not describe these as implemented unless they have actually been built and tested.

---

## 10. Interview preparation

### 10.1 Thirty-second introduction

"I developed a Blog REST API using Node.js, Express.js, and MongoDB. It allows users to register, authenticate, create and manage blog posts, publish articles, comment, and like content. I designed the backend with separate routes, middleware, controllers, and models. I also worked on JWT authentication, role-based authorization, validation, error handling, pagination, security, automated testing, API documentation, and deployment."

### 10.2 Two-minute explanation

"My project is a backend REST API for a blogging platform. I used Node.js and Express.js to build the server and MongoDB with Mongoose for data storage.

I organized the application into routes, middleware, controllers, models, and services where needed. This separation gives each layer a clear responsibility.

For authentication, I used bcrypt to hash passwords and JWT for signed access tokens. I added role-based authorization and ownership checks so authors can manage their own posts while administrators can perform permitted administrative operations.

The main features include blog CRUD operations, draft and publishing workflows, comments, likes, pagination, filtering, search, and image uploads using Multer and Cloudinary.

I also addressed input validation, centralized error handling, security middleware, automated testing, Swagger documentation, Git version control, and deployment. The project helped me understand the full backend development lifecycle and how to justify technical decisions."

### 10.3 Common interview questions

**Q1. Why did you choose Node.js?**  
Node.js runs JavaScript on the server and uses an event-driven, non-blocking I/O model. It is suitable for many I/O-heavy API workloads.

**Q2. Why did you choose MongoDB?**  
MongoDB stores data as documents and supports flexible data structures. It works naturally with JavaScript applications, although schema design and relationships still require care.

**Q3. What is the difference between authentication and authorization?**  
Authentication verifies identity. Authorization determines what an authenticated identity is allowed to do.

**Q4. Why hash passwords?**  
Hashing avoids storing original passwords. If the database is exposed, password hashes do not directly reveal the original passwords.

**Q5. Why use JWT?**  
A signed JWT lets the server verify token integrity and claims on protected requests. Access-token revocation and refresh-token handling still need a deliberate design.

**Q6. How do you stop one author from editing another author's blog?**  
The server loads or safely queries the blog and checks its author ID against the authenticated user's ID. The operation is allowed only for the owner or an explicitly authorized administrator.

**Q7. What happens when a JWT expires?**  
The server rejects the expired token. The client must authenticate again or use a correctly implemented refresh-token flow to obtain a new access token.

**Q8. Why use middleware?**  
Middleware makes cross-cutting operations such as authentication, validation, logging, and error handling reusable across routes.

**Q9. How can API performance be improved?**  
Measure first, then use suitable indexes, pagination, projections, efficient queries, caching, and monitoring where they address actual bottlenecks.

**Q10. How do you test APIs?**  
Jest and Supertest can exercise endpoints and verify status codes, response bodies, authentication, authorization, and error behavior using an isolated test environment.

**Q11. What is the difference between PUT and PATCH?**  
PUT generally replaces a resource; PATCH applies a partial update.

**Q12. Why use Cloudinary?**  
It stores and delivers images externally, while the application database stores references such as URLs and provider asset IDs.

**Q13. What is a compound index?**  
A compound index contains multiple fields. A unique index on `{ user, blog }` in the Like collection prevents the same user from liking the same blog more than once.

**Q14. What is the difference between 401 and 403?**  
401 indicates that valid authentication has not been established. 403 indicates that the authenticated user lacks permission for the operation.

**Q15. What would you improve if the application had many users?**  
I would inspect metrics and query plans, optimize indexes and queries, add caching where appropriate, improve observability, and evaluate scaling options based on measured bottlenecks.

---

## 11. Project completion checklist

A feature is not complete merely because code exists. It should be implemented, tested, documented, and understood.

- [ ] Requirements and architecture documented.
- [ ] Node.js and Express application configured.
- [ ] MongoDB connection working.
- [ ] User and Blog models implemented.
- [ ] Registration and login implemented.
- [ ] Password hashing verified.
- [ ] JWT authentication implemented.
- [ ] Role-based authorization implemented.
- [ ] Ownership checks tested.
- [ ] Blog CRUD implemented.
- [ ] Draft and publish workflow implemented.
- [ ] Input validation implemented.
- [ ] Centralized error handling implemented.
- [ ] Pagination, filtering, sorting, and search implemented.
- [ ] Comments implemented.
- [ ] Likes and duplicate prevention implemented.
- [ ] Image uploads implemented.
- [ ] Security controls configured.
- [ ] Automated tests passing.
- [ ] Swagger documentation available.
- [ ] GitHub repository organized.
- [ ] Production deployment verified.
- [ ] README completed.
- [ ] Project explanation rehearsed.

---

## 12. How to defend the project in an interview

For every major feature, prepare to answer:

1. **What problem does it solve?**
2. **Why did you choose this technology or approach?**
3. **How does a request flow through the system?**
4. **What can go wrong, and how do you handle it?**
5. **How did you test that it works?**
6. **What trade-off or limitation does your design have?**

Be accurate about project status. Distinguish between:
- implemented and tested;
- implemented but not fully tested;
- planned for future improvement.

Never claim a feature is complete if you cannot demonstrate it or explain its implementation.

### Final target

Be able to start from an empty folder, independently design and build the backend, test its APIs, explain the architecture, justify technical decisions, debug failures, and confidently answer follow-up questions about the implementation.
