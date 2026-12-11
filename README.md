
# REST API Testing & Automation Using Postman

## Project Overview

This project demonstrates practical REST API testing
and API regression automation using Postman and Newman.

The objective is to validate API functionality,
authentication, data integrity, error handling,
response accuracy and business logic.

## Tools & Technologies

- Postman
- Newman CLI
- JavaScript
- REST API
- JSON
- Node.js
- Git & GitHub
- GitHub Actions (Planned)

## API Testing Scope

- GET, POST, PUT, PATCH and DELETE requests
- HTTP status code validation
- Response body validation
- Response time validation
- Request and response headers
- Authentication and authorization
- JSON schema validation
- Positive and negative testing
- Boundary value testing
- CRUD operations
- API chaining
- Data-driven testing
- Automated regression testing

## Practice APIs

- Postman Echo
- Restful Booker

## Repository Structure (Planned)

| Folder | Description |
|---|---|
| collections | Postman API collections |
| environments | Environment variables |
| test-cases | API test case documentation |
| test-data | JSON and CSV test data |
| reports | Newman execution reports |
| screenshots | Test execution evidence |
| scripts | Reusable automation scripts |

## Project Progress

- -[x] GitHub repository setup
- [x] API fundamentals and revision
- [x] Postman collection creation
- [x] CRUD request methods (Postman Echo)
- [x] Automated assertions
- [x] Environment variables
- [x] Collection variables
- [x] Dynamic payload validation
- [x] Variable scope and precedence
- [ ] Stateful CRUD testing
- [ ] Authentication testing
- [ ] JSON schema validation
- [ ] API chaining
- [ ] Negative API testing
- [ ] Data-driven testing
- [ ] Newman CLI integration
- [ ] Automated report generation
- [ ] CI/CD integration
- [ ] Final project regression execution
## Expected Deliverables

- 30-50 documented API test cases
- Reusable Postman collections
- Automated API assertions
- Positive and negative test scenarios
- Newman execution reports
- Automated regression suite
  
## Day 02 – API Testing Progress (09 December 2026)

### Completed Activities

- GET request validation with query parameters.
- Request and response header validation.
- Custom HTTP header validation.
- POST requests with JSON payloads.
- JSON response body and data type validation.
- JavaScript assertion debugging.
- Intentional assertion failure and invalid data type testing.
- Automated collection execution using Postman Collection Runner.

### Test Execution Summary

| API Request | Total Tests | Passed | Failed |
|---|---:|---:|---:|
| GET – Basic Validation | 4 | 4 | 0 |
| GET – Query Parameters | 6 | 6 | 0 |
| GET – Headers Validation | 6 | 6 | 0 |
| POST – JSON Body Validation | 10 | 10 | 0 |
| **Total** | **26** | **26** | **0** |

### Execution Metrics

- **Pass Rate:** 100%
- **Average Response Time:** 294 ms
- **Total Execution Duration:** 1.710 seconds
- **Iterations:** 1
- **Skipped Tests:** 0

### Technical Skills Practised

- HTTP methods: GET and POST
- JSON payloads and response parsing
- JavaScript and Chai assertions
- Status code and response time validation
- HTTP header validation
- JSON property and data type validation
- Automated API regression testing
- GitHub version control and test evidence management

### Next Steps

- PUT, PATCH and DELETE requests.
- Environment and collection variables.
- API authentication and authorization.
- Newman CLI execution and automated reporting.

## Day 03 and Day 04 – API Testing Progress (10–11 December 2026)

### Completed Activities

- PUT and PATCH request validation.
- DELETE request validation.
- CRUD operations and idempotency concepts.
- Dynamic request and response payload comparison.
- JSON property count and data type validation.
- Environment and collection variables.
- Variable-based URLs, headers and JSON bodies.
- Dynamic status code and response time validation.
- Automatic storage of API response values.
- Variable scope and precedence.
- Postman Console debugging.
- Regression testing after automation refactoring.

### Test Execution Summary

| API Request | Total | Passed | Failed |
|---|---:|---:|---:|
| GET - Basic Validation | 4 | 4 | 0 |
| GET - Query Parameters | 6 | 6 | 0 |
| GET - Headers Validation | 6 | 6 | 0 |
| POST - JSON Body Validation | 10 | 10 | 0 |
| PUT - Complete Update Validation | 10 | 10 | 0 |
| PATCH - Partial Update Validation | 6 | 6 | 0 |
| DELETE - Resource Validation | 4 | 4 | 0 |
| **Total** | **46** | **46** | **0** |

### Execution Metrics

- Pass Rate: 100%
- Average Response Time: 266 ms
- Total Execution Duration: 2.629 seconds
- Environment: Postman Echo-QA Environment
- Iterations: 1
- Skipped Tests: 0

### Technical Skills Practised

- Environment and collection variable management
- Dynamic API assertions
- JSON parsing and variable substitution
- JavaScript debugging
- Automated regression testing
- API request parameterization
- GitHub version control

### How to Execute

1. Import the Postman collection JSON.
2. Import the QA environment JSON.
3. Select the QA environment.
4. Verify that the required variable values are populated.
5. Open Collection Runner.
6. Select all seven requests and execute one iteration.

### Project Scope

Postman Echo is used to practise HTTP methods and automated
response validation. Actual database CRUD operations will
be tested separately using a stateful REST API.

### Next Steps

- Authentication and authorization
- JSON schema validation
- API chaining
- Data-driven testing
- Newman CLI integration
- CI/CD integration


## Project Status

In Progress - December 2026

## Author

Pradium Kumar

Software Quality Assurance | API Testing |
Aspiring Automation Engineer
