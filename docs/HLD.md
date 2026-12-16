# High Level Design

## 1. Application Name

WmCustomerManagement

## 2. Business Requirement

Customer master data integration

## 3. Integration Architecture

Source System: CRM

Middleware: webMethods 10.15

Target System: SAP

Integration Type: REST

## 4. Functional Requirements

- Receive source message.
- Validate mandatory fields.
- Transform source data.
- Invoke target application.
- Process target response.

## 5. Non-Functional Requirements

| Requirement | Value |
|---|---|
| Availability | TBD |
| Throughput | TBD |
| Response Time | TBD |
| Data Retention | TBD |
| Security | TBD |

## 6. Exception Handling

- Business exceptions
- Technical exceptions
- Retry policy
- Error notification

## 7. Ownership

group:default/integration-team
