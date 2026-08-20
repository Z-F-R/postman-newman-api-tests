# Postman Newman API Tests

[![API Tests](https://github.com/Z-F-R/postman-newman-api-tests/actions/workflows/api-tests.yml/badge.svg)](https://github.com/Z-F-R/postman-newman-api-tests/actions/workflows/api-tests.yml)

API test automation project built with **Postman**, **Newman**, and **GitHub Actions**.

The project tests a local mock REST API with automated CRUD scenarios, response validation, pagination, sorting, and JSON Schema validation. The Postman collection can be executed locally through Newman and automatically in CI, with an HTML test report published to GitHub Pages.

## Tech Stack

* Postman
* JavaScript
* Newman
* Newman HTML Extra Reporter
* Node.js
* GitHub Actions
* GitHub Pages
* YAML Server

## API Resources

The test suite covers three API resources:

* Products
* Orders
* Users

## Test Coverage

The collection includes automated checks for:

* GET, POST, PUT, and DELETE requests
* HTTP status codes
* Response body data
* Response headers
* Response time
* JSON Schema validation
* Pagination
* Sorting
* Dynamic request chaining
* Resource creation and update persistence
* Resource deletion verification

Created resource IDs are stored as Postman collection variables and reused by subsequent requests, allowing CRUD scenarios to run without hardcoded resource IDs.

Example flow:

```text
Create resource
    ↓
Save generated ID
    ↓
Get created resource
    ↓
Update resource
    ↓
Verify persisted update
    ↓
Delete resource
    ↓
Verify resource returns 404
```

## Project Structure

```text
.
├── .github/
│   └── workflows/
│       └── api-tests.yml
├── mockApi/
│   ├── db_back_up.yaml
│   └── db_stage.yaml
├── newman/
│   └── report/
├── store.collection.json
├── package.json
├── package-lock.json
└── README.md
```

## Installation

Clone the repository and install the dependencies:

```bash
git clone https://github.com/Z-F-R/postman-newman-api-tests.git
cd postman-newman-api-tests
npm ci
```

## Running the Mock API

The provided mock API can be started with:

```bash
npm run tern-on-api
```

> **Windows note:** the original mock API startup script uses the Unix `cp` command. On Windows, copy the database file first with PowerShell:

```powershell
Copy-Item mockApi/db_back_up.yaml mockApi/db_stage.yaml -Force
```

Then start the server:

```powershell
npx yaml-server --hotReload=off --autoStart=off --port 3000 --database ./mockApi/db_stage.yaml
```

The API will be available at:

```text
http://localhost:3000
```

## Running API Tests

Run the Postman collection through Newman:

```bash
npm run test:api
```

The test suite currently executes **27 API requests with 69 automated assertions**.

## Generate HTML Report

Run:

```bash
npm run test:api:report
```

The Newman HTML Extra report is generated at:

```text
newman/report/index.html
```

## Continuous Integration

GitHub Actions automatically:

1. Installs project dependencies.
2. Starts the local mock REST API.
3. Waits until the API is available.
4. Executes the Postman collection with Newman.
5. Generates the HTML test report.
6. Publishes the report to GitHub Pages.

## Test Report

The latest Newman HTML report is available on GitHub Pages:

https://z-f-r.github.io/postman-newman-api-tests/

## Source

The mock REST API and initial Postman collection are based on the training repository provided for the assignment:

`WannaBeDream/Postman-newman-ghActions`