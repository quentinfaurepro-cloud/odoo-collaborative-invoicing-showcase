# Technical Architecture

## Architecture principles

- Extend native Odoo models.
- Preserve standard accounting mechanisms.
- Keep business rules on the server side.
- Separate persistent data from transient workflows.
- Maintain a clear separation between backend and frontend.

## Component overview

This conceptual diagram illustrates the main component responsibilities
without exposing implementation details.

```mermaid
flowchart TD
    UI[OWL Widget] -->|RPC| ORM[Odoo Backend]
    ORM --> INV[Invoice]
    ORM --> CONT[Contribution]
    INV --> CONT
    ORM --> WIZ[Wizards]
    WIZ --> PAY[Payment]
    PAY --> CONT
    PAY --> ACC[Accounting]
```


## Technology stack

| Layer | Technology |
|---|---|
| Backend | Python |
| Persistence | Odoo ORM / PostgreSQL |
| Frontend | OWL and JavaScript |
| Views | XML |
| Styling | SCSS |
| Testing | Odoo Python test framework |
| Version control | Git and GitHub |

## Design rationale

The solution extends the existing accounting framework instead
of implementing a parallel accounting system.

Backend validation remains authoritative to protect business
consistency independently of frontend interactions.

## Validation

Functional validation was performed on Odoo 20 Community.

Enterprise compatibility remains to be verified.
Execution results for the 28 implemented automated Python tests
remain undocumented.
