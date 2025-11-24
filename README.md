# student-portal

Express.js REST API for managing student records, built progressively from in-memory storage to a cloud-connected production setup.

## Evolution

| Commit | Stage | What changed |
|---|---|---|
| v1 | In-memory storage | Express routes, controller, repository, student model |
| v2 | MongoDB | Repository rewritten to use native MongoDB driver |
| v3 | Mongoose + JOI | Schema-based ODM, request validation with JOI, service layer added |
| v4 | MongoDB Atlas + Jest | Cloud database connection, unit tests with Jest |

## Stack

Node.js · Express · MongoDB · Mongoose · JOI · Jest

## API

Postman collection included: `Students.postman_collection.json`
