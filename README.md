# Soloprenure Group

Foundational organizational architecture for an AI-powered, industry-independent organization founded by Pratik.

This repository defines reusable organizational metadata and contracts. It intentionally contains no agent runtime, infrastructure, external services, or framework-specific implementation.

## Structure

- `organization/`: vision, charter, operating model, and abstraction rules
- `departments/`: canonical definitions for the five approved departments
- `registry/`: identifier indexes pointing to canonical definitions
- `schemas/`: minimal JSON Schemas for metadata validation
- `templates/`: starter metadata for future additions
- `governance/`: approval and security boundaries

See `AGENTS.md` for contribution rules and `organization/abstraction-model.md` for the logical model. The parent organization is defined in `organization/organization.yaml`; future companies must use `templates/organization/organization.yaml` and remain empty until approved.
