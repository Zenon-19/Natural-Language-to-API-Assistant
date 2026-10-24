# Natural Language to API Assistant

An AI-powered assistant that converts natural-language requests into safe, structured API workflows. Built with Python, FastAPI, OpenAPI, Pydantic, and an LLM.

The assistant understands user requests, selects relevant API endpoints, validates parameters, previews changes, requests approval for sensitive actions, and executes multi-step workflows against a mock business system.

## 🚀 Features

- **Natural Language Processing:** Convert plain-English requests into structured API operations.
- **OpenAPI Integration:** Discover endpoints and parameters from an API specification.
- **Schema-Aware Planning:** Generate structured plans using registered operations.
- **Input Validation:** Validate parameters and request bodies using Pydantic and JSON Schema.
- **Dry-Run Mode:** Preview write operations without modifying data.
- **Human-in-the-Loop Approval:** Require explicit approval for high-risk actions.
- **Multi-Step Workflows:** Chain API calls and pass validated outputs between steps.
- **Error Handling:** Handle ambiguous requests, invalid parameters, API failures, and partial execution.
- **Audit Logging:** Record workflow plans, validation results, approvals, and execution outcomes.
- **Interactive UI:** Use Streamlit to submit requests and inspect workflow results.
- **Automated Testing:** Test expected workflows and safety boundaries.

## 🧠 Example Use Case

A user asks:

> Find the customer with alex@example.com, check their subscription, list unpaid invoices, and prepare a support ticket about the billing issue.

The assistant:

1. Identifies relevant endpoints from the OpenAPI specification.
2. Generates a structured execution plan.
3. Validates the selected operations and parameters.
4. Retrieves the customer and their invoice information.
5. Previews the ticket creation action.
6. Executes permitted operations.
7. Records the results in the audit log.

For sensitive operations, such as issuing a refund, the assistant requires explicit approval before execution.

## 🏗️ Architecture

```text
User
 |
 v
Streamlit UI
 |
 v
FastAPI Assistant Backend
 |
 +--> OpenAPI Registry
 |
 +--> LLM Planner
 |
 +--> Pydantic / JSON Schema Validator
 |
 +--> Permission & Risk Policy Engine
 |
 v
Workflow Execution Engine
 |
 +--> Mock Business API
 |
 +--> SQLite Database
 |
 v
Audit Logs & Execution Results