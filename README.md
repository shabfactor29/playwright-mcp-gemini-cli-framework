# Playwright MCP Framework

A framework for running Playwright tests using YAML configuration files with MCP (Model Context Protocol) integration.

## Table of Contents

- [Pre-Requisites](#pre-requisites)
- [Installation](#installation)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Configuration](#environment-configuration)
- [YAML Validation](#yaml-validation)
- [Running Tests](#running-tests)
- [Features](#features)
- [Contributing](#contributing)
- [License](#license)

## Pre-Requisites

Before getting started with this framework, ensure you have the following installed:

- **Node.js**: Version 14 or higher
- **npm**: Version 6 or higher  
- **Operating System**: Windows, macOS, or Linux

## Installation

Install the playwright-mcp-yaml-test NPM package globally:

```bash
npm install -g playwright-mcp-yaml-test
```

## Project Structure

```
playwright-mcp-framework/
├── gemini-playwright/          # Gemini Playwright integration
├── steps/                      # Reusable test steps
│   ├── cleanup.yml            # Test cleanup actions
│   ├── login.yml              # Login functionality
│   └── navigation.yml         # Navigation steps
├── test-artifacts/            # Test artifacts and outputs
├── test-cases/                # Individual test case definitions
│   └── user-login.yml
├── test-reports/              # Test execution reports
├── test-suites/               # Test suite configurations
│   └── smoke-tests.yml
└── tests/                     # Playwright test specifications
    └── user-login.spec.ts
```

## Getting Started

1. Clone this repository
2. Install dependencies: `npm install`
3. Install Playwright browsers: `npx playwright install`
4. Configure your test environment (see [Environment Configuration](#environment-configuration))
5. Define your test steps in YAML files under the `steps/` directory
6. Create test cases in the `test-cases/` directory
7. Organize test suites in the `test-suites/` directory
8. Run your tests using the npm scripts or Playwright commands

## Environment Configuration

### Environment File Structure

Create environment files for your different environments. For example, using SauceLab as a sample website:

```bash
# .env.dev
BASE_URL=https://dev.example.com
TEST_USERNAME=testuser
TEST_PASSWORD=testpass123

# .env.staging
BASE_URL=https://staging.example.com
TEST_USERNAME=staginguser
TEST_PASSWORD=stagingpass456
```

### Variable Interpolation

Use `{{VARIABLE_NAME}}` syntax in step descriptions to inject environment variables:

```yaml
steps:
  - "Navigate to {{BASE_URL}}/login"
  - "Enter username: {{TEST_USERNAME}}"
  - "Enter password: {{TEST_PASSWORD}}"
```

## YAML Validation

The framework includes a validation utility to ensure YAML files are properly structured.

### Validation Rules

#### Step Libraries
- Must have `steps` array
- Parameters must be strings (if present)
- File must exist in `steps/` directory

#### Test Cases
- **Required fields**: `name`, `steps`
- **Optional fields**: `description`, `tags`, `environment_variables`
- `tags` must be an array (if present)
- `steps` must be an array
- Referenced step libraries must exist

#### Test Suites
- **Required fields**: `name`, `test-cases`
- **Optional fields**: `description`, `tags`, `environment`
- `test-cases` must be an array
- Referenced test case files must exist

### Running Validation

```bash
# Validate specific test case
playwright-mcp-yaml-validator --test-case test-cases/user-login.yml

# Validate specific test suite
playwright-mcp-yaml-validator --test-suite test-suites/smoke-tests.yml

# Validate all files
playwright-mcp-yaml-validator --all
```

### Validation Output

**Success:**
```
✅ All validations passed!
```

**Errors:**
```
❌ Validation Errors:
  test-cases/user-login.yml: Missing required field 'name'
  test-cases/user-login.yml: Step 1 references non-existent library 'nonexistent'
```

## Running Tests

### Test Execution Commands

```bash
# Run specific test case
playwright-mcp-yaml-tester --test-case test-cases/user-login.yml

# Run test suite
playwright-mcp-yaml-tester --test-suite test-suites/smoke-tests.yml

# Run all test cases
playwright-mcp-yaml-tester

# Run with specific environment
playwright-mcp-yaml-tester --environment staging --test-case test-cases/user-login.yml
```

## Features

- **YAML-based Configuration**: Define tests using simple YAML syntax
- **Reusable Steps**: Create modular test steps for better maintainability
- **MCP Integration**: Leverage Model Context Protocol for enhanced test automation
- **Cross-platform**: Works on Windows, macOS, and Linux
- **Artifact Management**: Automatic test artifact collection and reporting
- **Environment Support**: Multi-environment configuration with variable interpolation
- **Validation**: Built-in YAML validation for error prevention
- **Flexible Execution**: Run individual tests, test suites, or all tests

## Contributing

Feel free to contribute to this framework by submitting issues or pull requests.

## License

[Add your license information here]