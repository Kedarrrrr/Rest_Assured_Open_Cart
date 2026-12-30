# Rest Assured API Automation Framework

A Java-based API automation framework built using **Rest Assured, TestNG, and Maven** to automate REST API testing, validate HTTP responses, and generate detailed execution reports.

The framework follows a modular and reusable approach, covering positive and negative test scenarios, authentication validation, response assertions, and automated HTML reporting using Extent Reports.

## Technology Stack

| Technology | Purpose |
|---|---|
| Java 21 | Programming Language |
| Rest Assured | REST API Automation |
| TestNG | Test Execution and Assertions |
| Maven | Build and Dependency Management |
| Maven Surefire Plugin | Test Execution Integration |
| Extent Reports | HTML Test Reporting |
| Postman | Manual API Testing |
| Swagger | API Documentation |
| Git & GitHub | Version Control |
| Jenkins | CI/CD Integration |

## Key Features

- **API Automation:** Automates REST API requests using Rest Assured.
- **Request Validation:** Validates HTTP methods, headers, parameters, and request payloads.
- **Response Validation:** Verifies HTTP status codes, response bodies, and individual response fields.
- **Authentication Testing:** Covers authorized and unauthorized API access.
- **Negative Testing:** Validates invalid authentication tokens and incorrect request payloads.
- **Reusable Components:** Uses a structured approach to improve code reusability and maintainability.
- **TestNG Integration:** Supports organized test execution and lifecycle management.
- **Maven Integration:** Simplifies dependency management and test execution.
- **Automated Reporting:** Generates interactive HTML reports using Extent Reports.
- **Jenkins Integration:** Supports automated execution through Jenkins pipelines.

## API Test Scenarios

| Test Scenario | Expected Validation |
|---|---|
| Valid API Requests | Successful HTTP response |
| Invalid Authentication | HTTP 401 Unauthorized |
| Invalid Request Payload | HTTP 422 Unprocessable Entity |
| Response Validation | Response body and field-level assertions |
| Request Validation | Headers, parameters, and payload validation |
| Negative Testing | Appropriate error responses for invalid inputs |

## Reporting – Extent Reports

The framework integrates Extent Reports with TestNG listeners to generate interactive HTML execution reports.

### Reporting Components

| Component | Responsibility |
|---|---|
| `ITestListener` | Captures test execution lifecycle events |
| `ExtentReports` | Manages report configuration and execution data |
| `ExtentSparkReporter` | Generates interactive HTML reports |

### Reporting Workflow

1. TestNG initializes test execution.
2. The custom listener captures test lifecycle events.
3. Test results are recorded in Extent Reports.
4. Passed, failed, and skipped test cases are logged.
5. The report is flushed and generated as an HTML file.

### Report Location

```text
reports/
└── ExtentReport.html
```

The generated report provides:

- Overall test execution summary.
- Individual test case status.
- Passed, failed, and skipped test cases.
- Detailed execution logs.
- Execution timestamps.
- API request and response validation details, where logged.

## Project Structure

```text
RestAssuredFramework/
│
├── src/
│   ├── main/
│   │   └── java/
│   │       ├── endpoints/
│   │       ├── payloads/
│   │       └── utilities/
│   │
│   └── test/
│       ├── java/
│       │   ├── tests/
│       │   ├── base/
│       │   └── listeners/
│       │
│       └── resources/
│
├── reports/
│   └── ExtentReport.html
│
├── pom.xml
├── testing.xml
├── Jenkinsfile
└── README.md
```

*Note: The directory structure above is illustrative. Refer to the actual repository for the implemented package structure.*

## Prerequisites

Ensure the following tools are installed:

- Java Development Kit (JDK) 21
- Apache Maven 3.9+
- Git

Verify the installations:

```bash
java -version
mvn -version
git --version
```

## Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Kedarrrrr/Rest_Assured_Open_Cart.git
```

### 2. Navigate to the Project Directory

```bash
cd RestAssuredFramework
```

### 3. Install Dependencies

```bash
mvn clean install
```

Maven automatically downloads and resolves the dependencies configured in `pom.xml`.

## Test Execution

### Execute the Complete Test Suite

```bash
mvn clean test
```

The Maven Surefire Plugin handles TestNG test execution based on the project configuration.

### Execute a Specific TestNG Suite

If the Surefire configuration supports the `suiteXmlFile` property:

```bash
mvn clean test -DsuiteXmlFile=testing.xml
```

## Test Execution Results

After successful execution, reports are generated in the following locations:

| Report | Location |
|---|---|
| Extent HTML Report | `reports/ExtentReport.html` |
| Maven Surefire Reports | `target/surefire-reports/` |

Open `ExtentReport.html` in any modern browser to review the test execution results.

## CI/CD Integration – Jenkins

The framework supports Jenkins-based continuous integration.

The intended pipeline workflow includes:

1. Checkout source code from GitHub.
2. Verify Java and Maven environments.
3. Build the Maven project.
4. Execute API automation test cases.
5. Publish test execution results.

This provides a foundation for integrating API automation into a continuous testing workflow.

## Key Learning Outcomes

This project provided practical experience in:

- REST API automation using Rest Assured.
- HTTP methods, status codes, and response validation.
- Authentication and negative API testing.
- Java-based test automation.
- TestNG execution and listener implementation.
- Maven dependency and build management.
- Automated HTML reporting using Extent Reports.
- Jenkins and CI/CD integration concepts.

## Author

**Kedar Gaikwad**

B.Tech – Computer Science Engineering (AI & ML)

**Technical Interests:** Java | API Automation Testing | Rest Assured | Selenium | CI/CD

- **GitHub:** https://github.com/Kedarrrrr
- **LinkedIn:** https://www.linkedin.com/in/kedar-gaikwad