# Quickstart Guide: OpenStack Billing Application

This guide provides the initial steps for setting up and running the OpenStack Billing Application backend service.

## Prerequisites

1.  **Ruby**: Version 4.0.1
2.  **Ruby on Rails**: Version 7.x
3.  **PostgreSQL**: A running instance of PostgreSQL.
4.  **Open Policy Agent (OPA)**: A running OPA server instance.
5.  **OpenStack**: Access to an OpenStack cloud with credentials for a user that has been granted `Reader` role access via a trust to the projects that need to be billed.

## Setup Instructions

### 1. Configure Environment

The application will require environment variables for configuration. Create a `.env` file in the `backend/` directory with the following content. **Note**: Do not commit this file to version control.

```bash
# .env

# PostgreSQL Database Configuration
DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_USER=billing_app_user
DATABASE_PASSWORD="your_db_password"
DATABASE_NAME=billing_app_development

# OpenStack Connection Details
# These will be used by the fog-openstack client
OS_AUTH_URL=https://your-openstack-keystone-url:5000/v3
OS_USERNAME=your_billing_service_user
OS_PASSWORD="your_openstack_password"
OS_PROJECT_NAME=your_service_project_name
OS_USER_DOMAIN_NAME=Default
OS_PROJECT_DOMAIN_NAME=Default

# Open Policy Agent (OPA) Endpoint
OPA_URL=http://localhost:8181/v1/data/billing/authz

# Rails Master Key (generate with `rails credentials:edit`)
RAILS_MASTER_KEY=your_rails_master_key
```

### 2. Backend Setup

These commands should be run from the root of the repository.

```bash
# Navigate to the backend directory
cd backend

# Install Ruby dependencies using Bundler
bundle install

# Create the database and run migrations
rails db:create
rails db:migrate

# (Optional) Seed the database with initial data
rails db:seed
```

### 3. Running the Application

Once the setup is complete, you can start the Rails server:

```bash
# From the backend/ directory
rails server
```

The API will be available at `http://localhost:3000`. You can access the endpoints defined in the OpenAPI specification under `/api/v1`.

## Running Tests

The test suite is built using RSpec.

```bash
# From the backend/ directory
bundle exec rspec
```

## How It Works: Core Components

- **Rails Backend**: A Ruby on Rails 7.x application running in API-only mode. It handles all business logic.
- **PostgreSQL**: The primary data store for tenants, reports, and users. Accessed via ActiveRecord.
- **`fog-openstack`**: The Ruby gem used to connect to the OpenStack APIs and fetch usage metrics.
- **`rspec-rails`**: The testing framework for ensuring application correctness.
- **`pundit`**: The authorization library used within Rails to structure access control policies.
- **Open Policy Agent (OPA)**: An external service that makes all final authorization decisions. Pundit policies in Rails will query this service. This provides a flexible and agile way to manage permissions.
