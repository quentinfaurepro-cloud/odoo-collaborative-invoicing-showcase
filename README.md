# Odoo Collaborative Invoicing

![Version](https://img.shields.io/badge/Version-20.0.1.0.1-brightgreen)
![Odoo](https://img.shields.io/badge/Odoo-20-714B67)
![Community](https://img.shields.io/badge/Community-Functionally_Validated-brightgreen)
![Python](https://img.shields.io/badge/Python-Backend-3776AB?logo=python)
![OWL](https://img.shields.io/badge/Frontend-OWL-purple)
![License](https://img.shields.io/badge/Module_License-OPL--1-blue)

## Overview

Collaborative Invoicing is a custom Odoo accounting module designed
to distribute a single customer invoice among multiple contributors
while preserving native accounting mechanisms.

Each contributor can have an individual financial commitment,
payment allocation and payment progress tracking.

The original invoice retains a single accounting receivable,
avoiding the creation of parallel receivables.

## Key features

- Multiple contributors per customer invoice.
- Individual contribution and balance management.
- Server-side allocation consistency checks.
- Automatic and manual payment assignment.
- Individual payment progress and remaining balance tracking.
- Contribution reallocation.
- OWL-based invoice management widget.
- French translation.

## Functional example

The following example illustrates how a customer invoice of EUR 1,200
can be shared among three contributors.

| Contributor | Allocated amount | Paid | Remaining |
|---|---:|---:|---:|
| Contributor A | EUR 500 | EUR 200 | EUR 300 |
| Contributor B | EUR 400 | EUR 400 | EUR 0 |
| Contributor C | EUR 300 | EUR 0 | EUR 300 |
| **Total** | **EUR 1,200** | **EUR 600** | **EUR 600** |

The collaborative allocation remains separate from the native
accounting receivable. This example is illustrative, not a test result.

## Technical architecture

- Python and Odoo ORM.
- Native accounting model extensions.
- Dedicated contribution model.
- XML views and transient models.
- OWL components and SCSS.
- Access control and server-side business validation.
- Integration with native payment workflows.

The architecture follows a modular approach, with backend business
rules remaining authoritative.

## Development methodology

1. Functional requirements and accounting analysis.
2. Odoo SaaS prototype and scenario validation.
3. Functional and technical specifications.
4. UML architectural modelling.
5. Native Python, XML and OWL implementation.
6. Automated test implementation.
7. Community functional validation.
8. Git-based versioning and release management.

## Validation status

| Environment or control | Status |
|---|---|
| Odoo 20 Community | Functionally validated |
| Odoo 20 Enterprise | Compatibility pending verification |
| Static code checks | Completed |
| Automated Python tests | 28 implemented |
| Automated test execution results | Not documented |

## SaaS Prototype — Functional Demonstration

The initial functional prototype was developed using Odoo Studio
before implementing the native module.

![Collaborative invoice](screenshots/saas/02-contributor-allocation.webp)

[Explore the complete functional demonstration](documentation/saas-demo.md)

## Documentation

- [Functional overview](documentation/functional-overview.md)
- [Technical architecture](documentation/technical-architecture.md)

## Source code and licensing

This repository is a technical showcase.

The complete module source code and installation package
are maintained in a separate private repository.

Source code access and usage permission may be requested
from the author.

Module license: Odoo Proprietary License v1.0 (OPL-1).
See [COPYRIGHT](COPYRIGHT) for information about the showcase.

## Author

**Quentin Faure**

Odoo Developer & Functional Consultant

[LinkedIn](https://www.linkedin.com/in/quentin-faure-b818221b9/)

Copyright © 2026 Quentin Faure.
