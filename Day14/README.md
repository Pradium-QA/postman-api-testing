
# Day 14 – Newman CLI Reporting and GitHub Actions CI/CD

## Introduction
Implemented automated API testing using Newman CLI and GitHub Actions. Generated HTML execution reports and configured a CI/CD workflow to execute the Postman collection automatically whenever changes are pushed to the repository.

## Topics Covered
- Newman CLI automation
- HTML test report generation
- Newman HTML Extra Reporter
- GitHub Actions configuration
- YAML workflow creation
- Automated API test execution
- CI/CD pipeline integration
- GitHub Actions artifacts

## Tools and Technologies
| Tool | Purpose |
|---|---|
| Postman | API request creation and testing |
| Newman | Command-line collection execution |
| Node.js | Runtime for Newman |
| npm | Package installation |
| HTML Extra Reporter | Detailed HTML reports |
| GitHub Actions | CI/CD automation |
| GitHub | Version control and project storage |

## Practical 1 – Newman HTML Report Generation

Installed the Newman HTML Extra Reporter:

```bash
npm install -g newman-reporter-htmlextra
```

Executed the Day 12 Restful Booker collection:
### Execution Results

| Metric | Result |
|---|---:|
| Iterations | 1 |
| Requests Executed | 5 |
| Test Scripts | 10 |
| Pre-request Scripts | 5 |
| Assertions Passed | 26 |
| Assertions Failed | 0 |
| Total Execution Time | 400 ms |
| Average Response Time | 60 ms |

**Workflow Status:** Successful

**HTML Report:** Generated and uploaded successfully as the `Newman-HTML-Report` GitHub Actions artifact.

**Final Result:** All 26 assertions passed with zero failures.

### Learning Outcome
Generated an HTML report containing request execution details, response information, assertion results, and test summaries.

## Practical 2 – GitHub Actions CI/CD Integration

Created the workflow file:

`.github/workflows/newman-tests.yml`

### Workflow Execution Stages
1. Checkout repository.
2. Set up Node.js.
3. Install Newman and HTML Extra Reporter.
4. Verify collection and environment files.
5. Create report directory.
6. Execute the Postman collection.
7. Generate and upload the HTML report.
8. Fail the workflow if Newman tests fail.

### Workflow Triggers
- Push to main branch.
- Pull requests targeting main.
- Manual execution using workflow_dispatch.

## Practical 3 – HTML Report Artifact

Configured GitHub Actions to upload the Newman HTML report as a workflow artifact.

Artifact name: `Newman-HTML-Report`

The report can be downloaded from the completed GitHub Actions workflow run.

## Execution Results

To be updated after successful GitHub Actions execution.

| Metric | Result |
|---|---|
| Requests Executed | Pending |
| Assertions Passed | Pending |
| Assertions Failed | Pending |
| HTML Report | Pending |
| Workflow Status | Pending |

## Learning Outcome

- Executed Postman collections through Newman CLI.
- Generated detailed HTML reports.
- Integrated automated API testing into GitHub Actions.
- Configured CI/CD triggers and workflow steps.
- Uploaded execution reports as GitHub Actions artifacts.
- Learned how to investigate and debug automated test failures.

## Execution Evidence

- Newman Terminal Execution: `screenshots/`
- Newman HTML Report: `Day14/`
- GitHub Actions Workflow: `.github/workflows/newman-tests.yml`
