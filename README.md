# WmCustomerManagement

## Description

Customer master data integration

## Project Information

| Property | Value |
|---|---|
| Package | WmCustomerManagement |
| Technology | webMethods |
| Version | 10.15 |
| Source | CRM |
| Target | SAP |
| Integration | REST |
| Owner | group:default/integration-team |

## Documentation

- [High Level Design](docs/HLD.md)
- [Low Level Design](docs/LLD.md)

## Development Guidelines

- Follow standard naming conventions.
- Implement centralized exception handling.
- Maintain configuration outside Flow services.
- Never commit passwords or private keys.
- Include a correlation ID for transaction tracking.
