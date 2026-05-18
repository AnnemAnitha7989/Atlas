# PostgreSQL Schema Migration Automation using Atlas CLI

## 1. Introduction

This document provides an overview of the Proof of Concept (POC) implemented for automating PostgreSQL database schema migrations using:

- Atlas CLI
- PostgreSQL
- Jenkins
- GitHub

The implementation demonstrates a complete **Schema-as-Code** and **Database DevOps** workflow where database structures are version-controlled, automatically migrated, and integrated into CI/CD pipelines.

---

# 2. Objective

The primary objective of this POC is to:

- Automate database schema management
- Eliminate manual database changes
- Generate version-controlled SQL migrations
- Track schema evolution incrementally
- Integrate database deployments into CI/CD pipelines
- Ensure migration integrity and consistency

---

# 3. Scope

This POC covers the following areas:

| Area | Description |
|---|---|
| PostgreSQL Setup | Local installation using Ubuntu APT |
| Schema-as-Code | Database defined in `schema.hcl` |
| Migration Automation | Atlas-generated SQL migrations |
| Version Control | Migration tracking in GitHub |
| CI/CD Integration | Automated deployment through Jenkins |
| Migration Integrity | Checksum validation using `atlas.sum` |

---

# 4. Technology Stack

| Component | Technology |
|---|---|
| Database | PostgreSQL |
| Migration Tool | Atlas CLI |
| CI/CD Tool | Jenkins |
| Source Control | GitHub |
| Operating System | Ubuntu |
| Schema Language | HCL |
| Migration Strategy | Versioned Migrations |

---

# 5. Key Concepts

## 5.1 Schema-as-Code

Database schema is maintained as code using:

```hcl
schema.hcl
```

This enables:

- Version control
- Peer review
- Repeatable deployments
- Auditability

---

## 5.2 Versioned Migrations

Atlas automatically generates SQL migration files whenever schema changes occur.

### Example

```bash
migrations/
├── 20260518082703_auto_changes.sql
├── atlas.sum
```

### Benefits

- Incremental schema evolution
- Safe deployments
- Ordered execution
- Rollback readiness

---

## 5.3 Migration Integrity Validation

Atlas maintains checksum validation using:

```bash
atlas.sum
```

This ensures:

- Migration immutability
- Tamper detection
- Consistent deployments

---

## 5.4 Atlas Migration Approaches

Atlas CLI supports two major database migration approaches:

| Approach | Description |
|---|---|
| Declarative Schema Management | Database state is defined as the desired final schema |
| Versioned Migrations | Database changes are tracked incrementally using migration files |

---

### Declarative Schema Management

In the declarative approach:

The complete desired database structure is defined inside:

```hcl
schema.hcl
```

Atlas compares:

- Current database state
- Desired schema state

Atlas automatically determines required SQL changes.

---

### Workflow

```text
schema.hcl
      ↓
Atlas compares current DB state
      ↓
Required SQL generated automatically
      ↓
Database synchronized
```

---

### Command Used

```bash
atlas schema apply --env local
```

---

### Characteristics

| Feature | Details |
|---|---|
| Schema Driven | Yes |
| Migration Files Required | No |
| Fast Development | Yes |
| Incremental History | Limited |
| Best Use Case | Development / Rapid Prototyping |

---

### Benefits

- Simple schema synchronization
- Faster development workflow
- Minimal manual effort
- Easy schema management

---

## Versioned Migration Approach

In the versioned migration approach:

- Atlas generates incremental SQL migration files
- Every schema change becomes a tracked migration

### Example

```bash
migrations/
├── 20260518082703_auto_changes.sql
├── atlas.sum
```

---

### Workflow

```text
schema.hcl modified
        ↓
Atlas generates migration SQL
        ↓
Migration stored in GitHub
        ↓
Migration applied incrementally
        ↓
Migration history maintained
```

---

### Commands Used

#### Generate Migration

```bash
atlas migrate diff init --env local
```

#### Apply Migration

```bash
atlas migrate apply --env local
```

---

### Characteristics

| Feature | Details |
|---|---|
| Incremental Tracking | Yes |
| Migration History | Full |
| Rollback Friendly | Yes |
| CI/CD Ready | Yes |
| Production Suitable | Yes |

---

### Benefits

- Full audit history
- Safe incremental deployments
- Better production control
- Version-controlled schema evolution
- Strong CI/CD integration

---

## Approach Used in This POC

This POC primarily demonstrates:

| Approach | Usage |
|---|---|
| Declarative | Initial schema synchronization |
| Versioned Migration | Incremental production-style schema evolution |

The implementation combines both approaches to achieve:

- Rapid initial setup
- Controlled incremental migrations
- CI/CD-based automation
- Migration traceability

---

## 5.5 Why Atlas Was Chosen Over Other Migration Tools

Several database migration tools are available for schema management and CI/CD automation, including:

- Atlas CLI
- Flyway
- Liquibase

For this POC, Atlas was selected because it provides a modern **Schema-as-Code** and declarative migration workflow with strong DevOps integration capabilities.

---

## Comparison of Atlas vs Flyway vs Liquibase

| Feature | Atlas | Flyway | Liquibase |
|---|---|---|---|
| Declarative Schema Management | Yes | No | Partial |
| Schema-as-Code Support | Native | Limited | XML/YAML/SQL Based |
| Automatic Migration Generation | Yes | No | Partial |
| Drift Detection | Yes | Limited | Limited |
| Versioned Migrations | Yes | Yes | Yes |
| Migration Integrity Validation | Strong (`atlas.sum`) | Basic | Basic |
| State Comparison Engine | Advanced | Limited | Moderate |
| HCL-Based Schema Definition | Yes | No | No |
| Kubernetes/DevOps Friendly | High | Moderate | Moderate |
| CI/CD Integration | Excellent | Excellent | Excellent |
| Learning Curve | Moderate | Easy | Moderate |
| Rollback Support | Planned/Manual | Manual | Better |
| Multi-Environment Support | Yes | Yes | Yes |
| GitOps Compatibility | High | Moderate | Moderate |
| Schema Visualization | Better support | Limited | Limited |
| Modern Cloud-Native Design | Yes | Partial | Partial |

---

## Why Atlas Was Selected for This POC

### 1. Declarative Schema Management

Atlas allows defining the complete database structure inside:

```hcl
schema.hcl
```

This enables:

- Schema-as-Code
- GitOps-style database management
- Desired-state schema synchronization

Flyway primarily focuses on manually written SQL migration scripts.

Liquibase supports declarative definitions but is more XML/YAML driven and comparatively complex.

---

### 2. Automatic Migration Generation

Atlas can automatically generate migration SQL by comparing:

- Desired schema
- Current database state

### Command

```bash
atlas migrate diff
```

### Benefits

- Reduces manual SQL writing
- Minimizes human error
- Speeds up development

Flyway generally requires manually written migration SQL files.

Liquibase supports diff generation but configuration is more complex.

---

### 3. Strong Schema Drift Detection

Atlas provides advanced schema comparison capabilities.

This helps detect:

- Manual database changes
- Drift between environments
- Missing migrations

This is highly useful for CI/CD and production consistency.

---

### 4. Migration Integrity Validation

Atlas automatically generates:

```bash
atlas.sum
```

This provides:

- Checksum validation
- Tamper protection
- Migration immutability

This ensures migration consistency across environments.

---

### 5. Better Developer Experience

Atlas provides:

- Clean CLI workflow
- Simple HCL syntax
- Faster schema operations
- Easier onboarding for DevOps teams

### Example Workflow

```text
Modify schema.hcl
        ↓
Generate migration automatically
        ↓
Apply migration
```

This simplifies developer operations significantly.

---

### 6. CI/CD and GitOps Alignment

Atlas integrates naturally with:

- Jenkins
- GitHub workflows
- Kubernetes pipelines
- Infrastructure-as-Code practices

This aligns well with modern DevOps methodologies.

---

### 7. Better Fit for Modern DevOps Workflows

Atlas is designed with:

- Cloud-native practices
- GitOps workflows
- Declarative infrastructure concepts
- Automation-first design

This makes it highly suitable for:

- DevOps teams
- Platform engineering
- Kubernetes environments
- CI/CD-driven database management

---

## When Flyway or Liquibase May Be Preferred

| Tool | Preferred Scenarios |
|---|---|
| Flyway | Simple SQL-only migration workflows |
| Liquibase | Enterprise environments requiring advanced rollback and compliance features |
| Atlas | Modern DevOps + Schema-as-Code workflows |

---

## Final Justification

Atlas was selected for this POC because it provides:

- Declarative schema management
- Automatic migration generation
- Strong migration validation
- Schema drift detection
- Better GitOps compatibility
- Modern CI/CD integration
- Simplified DevOps workflow

The tool aligns well with the objective of implementing:

- Database DevOps
- Schema-as-Code
- Automated database CI/CD pipelines
- Incremental and auditable schema evolution

---

# 6. Repository Structure

```bash
ATLAS/
├── atlas.hcl
├── Jenkinsfile
├── migrations/
├── schema.hcl
└── README.md
```

---

# 7. File Descriptions

## 7.1 schema.hcl

Defines the database schema declaratively.

### Purpose

- Tables
- Columns
- Constraints
- Indexes
- Relationships

Acts as the source of truth for database structure.

---

## 7.2 atlas.hcl

Atlas environment configuration file.

### Contains

- Database connection URL
- Dev database configuration
- Migration directory path
- Environment settings

Used by Atlas commands during migration operations.

---

## 7.3 migrations/

Stores generated SQL migration files.

### Contents Include

- Incremental SQL scripts
- Migration history
- `atlas.sum` checksum file

---

## 7.4 Jenkinsfile

Defines CI/CD pipeline automation.

### Pipeline Responsibilities

- Pull latest code
- Generate migrations
- Validate migrations
- Apply migrations
- Automate deployments

---

# 8. Preconditions

The following prerequisites must be completed before implementing the POC.

---

## 8.1 System Requirements

| Requirement | Details |
|---|---|
| OS | Ubuntu 22.04+ |
| RAM | Minimum 4 GB |
| Disk | Minimum 20 GB |
| Internet | Required for installation |

---

## 8.2 Required Software

| Software | Purpose |
|---|---|
| PostgreSQL | Database |
| Atlas CLI | Migration automation |
| Jenkins | CI/CD |
| Git | Source control |
| GitHub Account | Repository hosting |

---

## 8.3 Required Access

| Access | Purpose |
|---|---|
| sudo/root access | Package installation |
| PostgreSQL admin access | Database creation |
| Jenkins admin access | Pipeline configuration |
| GitHub repository access | Code management |

---

# 9. PostgreSQL Prerequisites

## Install PostgreSQL

```bash
sudo apt update

sudo apt install postgresql postgresql-contrib -y
```

---

## Enable Service

```bash
sudo systemctl enable postgresql

sudo systemctl start postgresql
```

---

## Verify Status

```bash
sudo systemctl status postgresql
```

---

# 10. Atlas CLI Prerequisites

## Install Atlas

```bash
curl -sSf https://atlasgo.sh | sh
```

---

## Verify Installation

```bash
atlas version
```

---

# 11. Jenkins Prerequisites

Install Jenkins and ensure:

- Jenkins service is running
- Git plugin installed
- Pipeline plugin installed
- Atlas CLI accessible from Jenkins node
- GitHub repository configured

---

# 12. Expected Outcome

After implementation:

- Database changes become automated
- SQL migrations generated automatically
- Jenkins deploys schema changes automatically
- Migration history tracked in Git
- Database deployments become repeatable and auditable

---

# 13. Benefits

- Eliminates manual SQL execution
- Reduces deployment errors
- Enables DevOps-driven database management
- Prevents schema drift
- Improves deployment consistency
- Supports scalable CI/CD workflows

---

# 14. Future Enhancements

Potential future improvements include:

- Rollback automation
- Multi-environment promotion
- Approval workflows
- Slack/email notifications
- Atlas Cloud integration
- Automated testing and validation

---
