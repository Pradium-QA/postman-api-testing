**REST API Testing and Automation with Postman**

Project Overview
This repository documents a hands-on REST API testing and automation project using Postman, Newman, JavaScript, and GitHub Actions.

The project focuses on validating API functionality, authentication and authorization, data integrity, error handling, response accuracy, and business rules. It also demonstrates repeatable regression execution and CI/CD-based test reporting.
Tools & Technologies
- Postman
- Newman CLI
- JavaScript
- REST API
- JSON
- Node.js
- Git & GitHub
- GitHub Actions
API Testing Scope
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
Practice APIs
- Postman Echo
- Restful Booker
Repository Structure
Path	Purpose
.github/workflows/	GitHub Actions CI/CD workflow definitions
collections/	Exported Postman collections
environments/	Exported Postman environments
Day14/	Day 14 documentation and local report output
reports/	Test execution reports
screenshots/	Test execution evidence
scripts/	Reusable automation scripts
test-cases/	API test case documentation
test-data/	JSON and CSV test data
Project Progress
- [x] GitHub repository setup
- [x] API fundamentals
- [x] Postman collection creation
- [x] HTTP methods and CRUD concepts
- [x] Automated assertions
- [x] Dynamic payload validation
- [x] Environment variables
- [x] Collection variables
- [x] Variable scope and precedence
- [x] Authentication and Authorization concepts
- [x] Basic Authentication testing
- [x] Negative authentication testing
- [x] API Key transmission validation
- [x] Bearer Token transmission validation
- [x] JSON Schema Validation
- [x] Array Schema Validation
- [x] Negative API Testing
- [x] Boundary Value Analysis (BVA)
- [x] Equivalence Partitioning (EP)
- [x] Error Response Validation
- [x] Regression Testing
- [x] Pre-request Scripts
- [x] Dynamic Test Data Generation
- [x] API Chaining
- [x] Data-Driven Testing
- [x] Newman CLI Integration
- [x] HTML Execution Reports
- [x] CI/CD Integration
Project Deliverables
- 30-50 documented API test cases
- Reusable Postman collections
- Automated API assertions
- Positive and negative test scenarios
- Newman execution reports
- Automated regression suite
**Day 02** – API Testing Progress (09 December 2026)
Completed Activities
- GET request validation with query parameters.
- Request and response header validation.
- Custom HTTP header validation.
- POST requests with JSON payloads.
- JSON response body and data type validation.
- JavaScript assertion debugging.
- Intentional assertion failure and invalid data type testing.
- Automated collection execution using Postman Collection Runner.
Test Execution Summary
API Request	Total Tests	Passed	Failed
GET – Basic Validation	4	4	0
GET – Query Parameters	6	6	0
GET – Headers Validation	6	6	0
POST – JSON Body Validation	10	10	0
Total	26	26	0
Execution Metrics
- Pass Rate: 100%
- Average Response Time: 294 ms
- Total Execution Duration: 1.710 seconds
- Iterations: 1
- Skipped Tests: 0
Technical Skills Practised
- HTTP methods: GET and POST
- JSON payloads and response parsing
- JavaScript and Chai assertions
- Status code and response time validation
- HTTP header validation
- JSON property and data type validation
- Automated API regression testing
- GitHub version control and test evidence management
Next Steps
- PUT, PATCH and DELETE requests.
- Environment and collection variables.
- API authentication and authorization.
- Newman CLI execution and automated reporting.
**Day 03 and Day 04** – API Testing Progress (10–11 December 2026)
Completed Activities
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
Test Execution Summary
API Request	Total	Passed	Failed
GET - Basic Validation	4	4	0
GET - Query Parameters	6	6	0
GET - Headers Validation	6	6	0
POST - JSON Body Validation	10	10	0
PUT - Complete Update Validation	10	10	0
PATCH - Partial Update Validation	6	6	0
DELETE - Resource Validation	4	4	0
Total	46	46	0
Execution Metrics
- Pass Rate: 100%
- Average Response Time: 266 ms
- Total Execution Duration: 2.629 seconds
- Environment: Postman Echo-QA Environment
- Iterations: 1
- Skipped Tests: 0
Technical Skills Practised
- Environment and collection variable management
- Dynamic API assertions
- JSON parsing and variable substitution
- JavaScript debugging
- Automated regression testing
- API request parameterization
- GitHub version control
How to Execute
1. Import the Postman collection JSON.
2. Import the QA environment JSON.
3. Select the QA environment.
4. Verify that the required variable values are populated.
5. Open Collection Runner.
6. Select all seven requests and execute one iteration.
Project Scope
Postman Echo is used to practise HTTP methods and automated
response validation. Actual database CRUD operations will
be tested separately using a stateful REST API.
Next Steps
- Authentication and authorization
- JSON schema validation
- API chaining
- Data-driven testing
- Newman CLI integration
- CI/CD integration
**Day 05** – API Authentication Testing (15 December 2026)
Completed Activities
- Authentication and Authorization concepts.
- Basic Authentication using valid credentials.
- Negative testing using invalid and missing credentials.
- WWW-Authenticate response header validation.
- API Key configuration and transmission validation.
- Bearer Token configuration and transmission validation.
- Authorization header and Bearer prefix validation.
- Dynamic credential validation using environment variables.
- Dynamic status code and response time validation.
- Collection restructuring into separate testing folders.
- JavaScript debugging and error resolution.
- Full collection regression testing.
Authentication Test Execution Summary
Test Scenario	Expected Status	Total	Passed	Failed
Basic Auth - Valid Credentials	200	5	5	0
Basic Auth - Invalid Credentials	401	3	3	0
Basic Auth - Missing Credentials	401	3	3	0
API Key Validation	200	5	5	0
Bearer Token Validation	200	5	5	0
Total		21	21	0
Overall Regression Results
Testing Folder	Requests	Total Tests	Passed	Failed
HTTP Method & Validation	7	46	46	0
Authentication Testing	5	21	21	0
Total	12	67	67	0
Execution Metrics
- Total API Requests: 12
- Total Automated Tests: 67
- Passed: 67
- Failed: 0
- Skipped: 0
- Pass Rate: 100%
- Average Response Time: 278 ms
- Execution Duration: 4.087 seconds
- Environment: Postman Echo-QA Environment
- Iterations: 1
Technical Skills Acquired
- Positive and negative authentication testing
- Authentication challenge header validation
- JavaScript startsWith() function
- String concatenation
- Negative assertions
- Dynamic header validation
- Variable scope troubleshooting
- ReferenceError and AssertionError debugging
- NaN error investigation
- Regression failure analysis
Regression Defect Resolution
- Identified three API Key validation failures during the initial regression.
- Corrected the request configuration and repeated the regression.
- Successfully achieved 67/67 passing tests.
Testing Scope
Basic Authentication was verified using a protected endpoint.
API Key and Bearer Token exercises validated credential
transmission through echoed request headers.

Actual token validity, expiration, API Key enforcement and
permission-based authorization will be tested separately.
Execution Evidence
[Day 05 Regression Results](screenshots/Day_05_Execution_Results.png)
Next Steps
- JSON Schema Validation
- Advanced Negative API Testing
- Boundary Value Testing
- Pre-request Scripts
- API Chaining
- Data-Driven Testing
- Stateful REST API Testing
- Newman CLI
- CI/CD Integration
**Day 6** – JSON Schema Validation
Implemented automated JSON schema validation to verify API response structure, data integrity and mandatory fields.
Topics Covered
- JSON object schema validation
- Mandatory field validation using required
- Data type validation
- Additional property restriction
- Minimum and maximum value validation
- String length validation
- Array schema validation
- Array size and unique item validation
Validation Scenarios
Scenario	Validation
Mandatory fields	required
Data types	type
Unexpected fields	additionalProperties
Numeric boundaries	minimum and maximum
String length	minLength and maxLength
Array size	minItems and maxItems
Duplicate elements	uniqueItems
Array element types	items
Learning Outcome
Developed reusable JSON schema assertions and verified that invalid response structures are detected automatically.
**Day 7** – Negative API Testing and Test Design Techniques
Implemented negative API testing using the Open-Meteo Weather API to validate input handling and error responses.
Topics Covered
- Positive and negative API testing
- Missing and empty parameter validation
- Invalid data type validation
- Boundary Value Analysis (BVA)
- Equivalence Partitioning (EP)
- Error response validation
- Partial error message matching
- Query parameter extraction
- Range-based assertions
- Regression testing
Boundary Value Analysis
Latitude	Scenario	Expected Status	Result
90	Maximum valid boundary	200	Passed
91	Above maximum boundary	400	Passed
-90	Minimum valid boundary	200	Passed
-91	Below minimum boundary	400	Passed
Equivalence Partitioning
Latitude	Partition	Expected Status	Result
45	Valid partition	200	Passed
150	Invalid upper partition	400	Passed
-150	Invalid lower partition	400	Passed
JavaScript Assertions Implemented
Assertion	Purpose
.to.eql()	Exact value validation
.to.include()	Partial message validation
.to.be.within()	Inclusive range validation
.to.be.above()	Upper partition validation
.to.be.below()	Lower partition validation
.to.not.be.empty	Non-empty value validation
Learning Outcome
Applied software testing techniques to real API requests, validated expected error responses and investigated unexpected server errors.
Regression Execution
Executed collection regression testing covering HTTP methods, authentication, JSON schema validation and negative API testing.

Advanced API Testing and Restful Booker API Testing
This section covers advanced API testing concepts and practical implementation using Postman.
Pre-request Scripts & Dynamic Data
- Writing JavaScript pre-request scripts.
- Generating dynamic test data.
- Using variables to store and reuse generated values.
- Dynamic JSON body generation.
- Working with random numbers and timestamps.
API Chaining
- Extracting data from API responses.
- Passing data between dependent requests.
- Using environment variables.
- Managing variables with pm.environment.set(), pm.environment.get() and pm.environment.unset().
- Conditional request execution and cleanup.
Data-Driven Testing
- CSV-based data-driven testing.
- JSON-based data-driven testing.
- Multiple iterations using Collection Runner.
- Input validation and expected status-code verification.
Restful Booker API Testing
- API health checks.
- Retrieving booking IDs and booking details.
- Creating bookings using POST.
- Updating complete resources using PUT.
- Updating selected fields using PATCH.
- Deleting bookings using DELETE.
- Basic Authentication and token generation.
- Negative testing and invalid payload validation.
API Validation & Regression Testing
- JavaScript assertions in Postman.
- Status-code validation.
- JSON response structure and data-type validation.
- Dynamic booking ID extraction.
- Verifying updates through GET requests.
- Collection Runner execution and regression testing.
Tools & Technologies
- Postman
- JavaScript
- REST APIs
- JSON and CSV
- Environment Variables
- Collection Runner
- Restful Booker API
Learning Outcome
Gained practical experience in advanced API testing, dynamic test data generation, request chaining, data-driven execution, CRUD operations, authentication, response validation and regression testing.
Stateful API Testing – Advanced CRUD & Regression
Extended the Restful Booker API testing project with complete booking lifecycle validation and automated regression testing.

Topics Covered
- API health check validation.
- Dynamic booking creation using POST.
- Booking ID extraction and environment variable management.
- Retrieving booking details using GET.
- Complete resource updates using PUT.
- Partial resource updates using PATCH.
- Basic Authentication configuration.
- Response status, JSON structure and data type assertions.
- Verification of updated booking data through subsequent GET requests.
- Collection organization and end-to-end regression execution.
Final Regression Result
- **Day 12** collection execution completed successfully.
- All requests passed in the final regression run.
- POST, GET, PUT and PATCH workflows verified.
Learning Outcome

Practised stateful REST API testing, dynamic resource identification, full and partial updates, response validation, persistence verification and collection-based regression testing.

**Day 14 **– Newman HTML Reporting and GitHub Actions CI/CD
Integrated Postman collection execution with Newman CLI and GitHub Actions to establish an automated API testing workflow. The implementation generates an HTML execution report and publishes it as a downloadable workflow artifact.
Topics Covered
- Newman HTML report generation using newman-reporter-htmlextra
- GitHub Actions workflow configuration
- YAML workflow creation
- Automated API test execution through CI/CD
- GitHub Actions workflow triggers (push, pull_request, and workflow_dispatch)
- HTML report artifact generation and upload
- Automated test result verification
- Execution evidence and documentation through GitHub
Tools and Technologies
- Postman
- Newman 6.2.3
- Newman HTML Extra Reporter 1.23.1
- Node.js 22.22.1
- GitHub Actions
- YAML
- GitHub
Practical 1 – Newman HTML Report Generation
Generated an HTML execution report locally using Newman and the HTML Extra Reporter.

Command:
newman run "Day 12 – Restart- Restful Booker API Testing.postman_collection.json" \
-e "Restful Booker QA Environment.postman_environment.json" \
--env-var "base_url=https://restful-booker.herokuapp.com" \
-r cli,htmlextra \
--reporter-htmlextra-export "Day14/Day14_Newman_Report.html"
The generated HTML report displays request execution details, response information, assertion results, and execution statistics.
Practical 2 – GitHub Actions CI/CD Integration
Implemented the following workflow file:

.github/workflows/newman-tests.yml

Configured GitHub Actions to:
1. Trigger automatically when changes are pushed to the main branch.
2. Execute the workflow for pull requests targeting main.
3. Allow manual execution through workflow_dispatch.
4. Set up Node.js.
5. Install Newman and the HTML Extra Reporter.
6. Verify the required Postman collection and environment files.
7. Execute the Day 12 Restful Booker API collection.
8. Generate the Newman HTML report.
9. Upload the HTML report as a GitHub Actions artifact.
10. Mark the workflow as failed if Newman execution fails.
Practical 3 – Automated API Execution Results
Executed the Day 12 Restful Booker API collection through GitHub Actions.

Request Execution Summary
Request	HTTP Method	Status
API Health Check	GET	201 Created
Create Day 12 Booking	POST	200 OK
Update Day 12 Booking	PUT	200 OK
Partial Update Day 12 Booking	PATCH	200 OK
Retrieve Day 12 Booking	GET	200 OK
Newman Execution Summary
Metric	Result
Iterations	1
Requests Executed	5
Test Scripts	10
Pre-request Scripts	5
Assertions Passed	26
Assertions Failed	0
Total Execution Time	400 ms
Average Response Time	60 ms
Practical 4 – HTML Report Artifact
- Generated the HTML report during GitHub Actions execution.
- Uploaded the report using the actions/upload-artifact action.
- Verified the Newman-HTML-Report artifact.
- Downloaded and checked the generated HTML report.
Learning Outcome
Implemented an automated API testing pipeline using Postman, Newman, and GitHub Actions.

Learned how to:
- Execute Postman collections through the command line.
- Generate detailed HTML test reports.
- Automate API regression testing through GitHub Actions.
- Configure workflow triggers and execution steps using YAML.
- Upload and retrieve test reports as GitHub Actions artifacts.
- Verify automated test execution through assertions and workflow results.
Execution Evidence
- [GitHub Actions Workflow Success](screenshots/12_Day14_GitHub_Actions_Success.png)
- [Newman Execution Summary](screenshots/13_Day14_Newman_Execution.png)
- [Newman HTML Report](screenshots/14_Day14_HTML_Report.png)
Final Result: The workflow executed 5 API requests and 26 assertions. All assertions passed, no failures were recorded, and the HTML report was generated and uploaded successfully as a GitHub Actions artifact.
Project Status
Status: In progress
Last documented update: December 2026
Author
Pradium Kumar

Software Quality Assurance | API Testing |
Aspiring Automation Engineer
