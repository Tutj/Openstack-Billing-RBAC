# Implementation Plan: Centralized OpenStack Billing Application

**Branch**: `001-openstack-billing-app` | **Date**: 2026-02-02 | **Spec**: [./spec.md](./spec.md)
**Input**: Feature specification from `/specs/001-openstack-billing-app/spec.md`

**Note**: This template is filled in by the `/speckit.plan` command. See `.specify/templates/commands/plan.md` for the execution workflow.

## Summary

The project is to create a centralized, multi-tenant billing application that collects usage metrics from an OpenStack cluster. The application must provide read-only, secure access to tenant data, ensuring strict data isolation. The initial technology stack will be Ruby. A key concern is ensuring the RBAC model is agile enough for future fine-grained control requirements.

## Technical Context

**Language/Version**: Ruby 4.0.1
**Primary Dependencies**: 
- **Web Framework**: Ruby on Rails 7.x
- **OpenStack Client**: fog-openstack
- **RBAC Engine**: Open Policy Agent (OPA)
- **Authorization Scaffolding**: Pundit
**Storage**: PostgreSQL 16
**Testing**: RSpec
**Target Platform**: Linux server
**Project Type**: Web Application (API Backend)
**Performance Goals**: Support at least 100 tenants; generate usage reports in under 3 minutes.
**Constraints**: Must use read-only 'Reader' role for all OpenStack interactions. Strict tenant data isolation.
**Scale/Scope**: 100 tenants.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

The project constitution (`.specify/memory/constitution.md`) is currently a template. Gates are undefined. Proceeding with standard best practices.

## Project Structure

### Documentation (this feature)

```text
specs/001-openstack-billing-app/
├── plan.md              # This file (/speckit.plan command output)
├── research.md          # Phase 0 output (/speckit.plan command)
├── data-model.md        # Phase 1 output (/speckit.plan command)
├── quickstart.md        # Phase 1 output (/speckit.plan command)
├── contracts/           # Phase 1 output (/speckit.plan command)
└── tasks.md             # Phase 2 output (/speckit.tasks command - NOT created by /speckit.plan)
```

### Source Code (repository root)

```text
# Web application structure
backend/
├── src/
│   ├── models/          # Data models (e.g., Tenant, UsageMetric)
│   ├── services/        # Business logic (e.g., BillingService, OpenStackCollector)
│   ├── api/             # API endpoints (e.g., usage reports)
│   └── lib/             # Core libraries and clients
└── tests/
    ├── integration/     # Tests for OpenStack integration
    └── unit/            # Unit tests for services and models
```

**Structure Decision**: A simple backend web application structure is chosen. It separates concerns into data models, business logic (services), and the API presentation layer. This aligns with standard practices for API servers and provides a clear organization for the required functionality.

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| N/A       | -          | -                                   |

