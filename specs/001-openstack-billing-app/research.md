# Research & Decisions for OpenStack Billing App

This document summarizes the research findings and technology choices for the Centralized OpenStack Billing Application.

## 1. Core Technology Stack

### Language: Ruby

- **Decision**: Ruby 4.0.1
- **Rationale**: This is the latest stable version of Ruby as of early 2026. Using the latest stable version ensures access to the latest features, performance improvements, and security patches.
- **Alternatives considered**: Older, long-term support (LTS) versions of Ruby were considered, but the benefits of the modern version outweigh the stability risks for a new project.

### Web Framework: Ruby on Rails (API-Only Mode)

- **Decision**: Ruby on Rails 6.x or 7.x (latest available) in API-only mode.
- **Rationale**: The feature specification describes a full-fledged application with complex business logic (billing calculations), data models (tenants, usage), and security requirements (multi-tenancy). Rails provides a robust, "convention over configuration" framework with built-in support for an ORM (ActiveRecord), testing, and security. The API-only mode strips out unnecessary middleware for a backend service.
- **Alternatives considered**: `Sinatra` was considered for its lightweight nature. However, it would require manually adding and configuring many components (ORM, etc.), increasing development overhead for an application of this scale.

### Database: PostgreSQL

- **Decision**: PostgreSQL (latest stable version).
- **Rationale**: PostgreSQL is a powerful, open-source object-relational database system with a strong reputation for reliability, feature robustness, and performance. It integrates seamlessly with Ruby on Rails using the standard `pg` gem. Its support for advanced data types like JSONB could be beneficial for storing unstructured metric data from OpenStack.
- **Alternatives considered**: `MySQL` is another viable option, but PostgreSQL is often favored for complex applications requiring high data integrity.

## 2. Key Dependencies & Integrations

### OpenStack Integration: `fog-openstack`

- **Decision**: The `fog-openstack` gem.
- **Rationale**: Research indicates that `fog` is the official, well-supported, and most widely used Ruby library for interacting with OpenStack. Its multi-cloud nature doesn't detract from its robust OpenStack provider, and its stability is paramount for a critical function like billing.
- **Alternatives considered**: `Elektron` was identified as a newer, more lightweight client. While appealing, we prioritize the stability, extensive documentation, and community support that comes with the official `fog` library.

### Testing Framework: RSpec

- **Decision**: The `rspec-rails` gem and its ecosystem.
- **Rationale**: The project involves significant business logic and strict security constraints. RSpec's Behavior-Driven Development (BDD) syntax allows for creating expressive, human-readable tests that can double as documentation for the application's behavior. This is crucial for ensuring correctness in a billing system. The rich ecosystem, including tools like `FactoryBot` and `ShouldaMatchers`, will accelerate test development.
- **Alternatives considered**: `Minitest` is the Rails default and is faster. However, for this project, the clarity and expressiveness of RSpec's DSL are more valuable than a minor performance gain in the test suite.

## 3. RBAC and Authorization

### Core Engine: Open Policy Agent (OPA)

- **Decision**: Use Open Policy Agent (OPA) as the centralized authorization engine.
- **Rationale**: The user explicitly raised a concern about future agility for RBAC. A decoupled authorization engine like OPA perfectly addresses this.
    1.  **Agility**: Policies are written in Rego and can be updated and deployed independently of the Ruby application, allowing for rapid changes to access rules without a full release cycle.
    2.  **Fine-Grained Control**: OPA enables Attribute-Based Access Control (ABAC), which is more granular than traditional RBAC. Decisions can be based on user attributes, resource properties, and environmental context.
    3.  **Unified Solution**: OPA can be integrated with both the new Ruby billing service and the existing OpenStack deployment (as a policy decision point). This unifies authorization logic across the entire platform, ensuring consistency.
- **Implementation**: The Rails application will query the OPA service via its HTTP API to make authorization decisions (e.g., "can user A view tenant B's invoice?").

### Application-Level Authorization: Pundit

- **Decision**: Use the `pundit` gem within the Rails application.
- **Rationale**: While OPA will be the decision engine, `Pundit` provides the "scaffolding" within the Rails app to enforce those decisions. It offers a clean, policy-based approach to securing controller actions and API endpoints. The Pundit policies will be simple wrappers that make calls to the OPA service.
- **Alternatives considered**: `CanCanCan` is another popular choice, but Pundit's plain Ruby object (PORO) approach to policies is often considered more flexible and easier to integrate with external services like OPA.
