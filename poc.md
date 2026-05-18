# 1. Introduction

This document explains the step-by-step implementation of database migration automation using:

- Atlas CLI  
- PostgreSQL  
- Jenkins  

The guide covers:

- Manual migration workflow  
- Automated Jenkins pipeline workflow  
- Repository structure  
- Atlas configuration  
- Migration lifecycle  

---

# 2. POC Objective

The POC demonstrates:

- Schema-as-Code  
- Version-controlled database changes  
- Automated SQL generation  
- Incremental migrations  
- CI/CD-based schema deployment  

---

# 3. Repository Structure

```none
ATLAS/
├── atlas.hcl
├── Jenkinsfile
├── migrations/
├── schema.hcl
└── README.md
```
# 4. File Explanations

# 4.1 schema.hcl

Purpose:

* Defines database schema declaratively
* Acts as schema source of truth

Contains:

* Tables
* Columns
* Constraints
* Relationships
```
schema "public" {}

table "users" {
  schema = schema.public

  column "id" {
    type = int
  }

  column "name" {
    type = varchar(100)
  }

  column "email" {
    type = varchar(255)
    null = true
  }

  primary_key {
    columns = [column.id]
  }
}
```
# 4.2 atlas.hcl

Purpose:

* Defines Atlas environment configuration

Contains:

* Database connection strings
* Migration directory
* Dev database configuration

Used during:

* Migration generation
* Migration execution
* Schema validation
```
env "local" {
  src = "file://schema.hcl"

  url = "postgres://postgres:postgres@127.0.0.1:5432/testdb?search_path=public&sslmode=disable"

  dev = "postgres://postgres:postgres@127.0.0.1:5432/devdb?search_path=public&sslmode=disable"

  migration {
    dir = "file://migrations"
  }

  schemas = ["public"]
}
```

# 4.3 migrations/

Purpose:

Stores generated SQL migration files.

Contains:

* Incremental migration SQL
* Migration history
* `atlas.sum`
```
- Create "users" table

CREATE TABLE "public"."users" (
  "id" integer NOT NULL,
  "name" character varying(100) NOT NULL,
  "email" character varying(255) NULL,
  PRIMARY KEY ("id")
);
```
# 4.4 Jenkinsfile

Purpose:

Automates database deployment through CI/CD.

Pipeline actions:

* Checkout repository
* Validate migrations
* Apply migrations
* Update database automatically
```
```groovy
pipeline {
    agent any

    environment {
        GIT_BRANCH = "atlas"
    }

    stages {

        stage('Clean Workspace') {
            steps {
                deleteDir()
            }
        }

        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Verify Atlas CLI') {
            steps {
                sh '''
                atlas version
                '''
            }
        }

        stage('Initialize Migration Directory') {
            steps {
                sh '''
                mkdir -p migrations

                # Create atlas.sum if missing
                if [ ! -f migrations/atlas.sum ]; then
                    atlas migrate hash --dir "file://migrations"
                fi
                '''
            }
        }

        stage('Generate Migration') {
            steps {
                sh '''
                # Generate migration from schema changes
                atlas migrate diff auto_changes \
                --env local || true

                # Update checksum file
                atlas migrate hash \
                --dir "file://migrations"
                '''
            }
        }

        stage('Commit Migration Files') {
            steps {

                withCredentials([usernamePassword(
                    credentialsId: 'github-creds',
                    usernameVariable: 'GIT_USERNAME',
                    passwordVariable: 'GIT_PASSWORD'
                )]) {

                    sh '''
                    git checkout ${GIT_BRANCH}

                    git config --global user.email "jenkins@local"
                    git config --global user.name "Jenkins"

                    git add migrations/

                    # Commit only if changes exist
                    git diff --cached --quiet || git commit -m "Auto-generated Atlas migration"

                    # Push generated migrations to GitHub
                    git push https://${GIT_USERNAME}:${GIT_PASSWORD}@github.com/AnithaAnnem/Atlas-migration.git ${GIT_BRANCH}
                    '''
                }
            }
        }

        stage('Apply Migration') {
            steps {
                sh '''
                atlas migrate apply \
                --env local 
                '''
            }
        }

        stage('Migration Status') {
            steps {
                sh '''
                atlas migrate status \
                --env local
                '''
            }
        }
    }

    post {

        success {
            echo "Atlas migrations completed successfully."
        }

        failure {
            echo "Atlas migration pipeline failed."
        }
    }
}
```


---

# 5. PostgreSQL Installation

## Install PostgreSQL

```none

sudo apt update

sudo apt install postgresql postgresql-contrib -y
```
## Start Service

```none

sudo systemctl enable postgresql

sudo systemctl start postgresql
```


---

## Verify Status

```none

sudo systemctl status postgresql
```


---

## Access PostgreSQL

```none

sudo -u postgres psql
```


---

## Create Databases

```none

CREATE DATABASE testdb;
CREATE DATABASE devdb;
```
# 6. Atlas CLI Installation

## Install Atlas

```none

curl -sSf https://atlasgo.sh | sh
```


---

## Verify Installation

```none

atlas version
```


---

# 7. Atlas Environment Configuration

Create:

```none

atlas.hcl
```
This file defines:

| Parameter | Purpose |
|----|----|
| src | Schema definition |
| url | Target database |
| dev | Temporary comparison DB |
| migration.dir | Migration storage |
| schemas | Managed schema list |


---

# 8. Schema Definition

Create:

```none

schema.hcl
```

Defines:

* Tables
* Columns
* Primary keys
* Constraints
* Relationships

Atlas uses this file to compare against PostgreSQL.


---

# 8.1 Atlas Migration Strategies Used in the POC

The POC demonstrates two migration methodologies supported by Atlas CLI.


---

# Method 1 – Declarative Schema Management

## Purpose

Used for:

* Initial database provisioning
* Rapid schema synchronization
* Direct schema deployment

## Workflow

```none id="2xq2p7"
schema.hcl
     ↓
atlas schema apply
     ↓
Database synchronized
```

## Command

```none id="c7wbr8"
atlas schema apply --env local
```

## Result

* Atlas compares desired schema with PostgreSQL
* Missing objects created automatically
* Database schema synchronized directly

## Where Used in POC

Used during:

* Initial database setup
* First schema deployment


---

# Method 2 – Versioned Migration Workflow

## Purpose

Used for:

* Incremental schema evolution
* Production-style deployments
* CI/CD automation
* Migration auditing

## Workflow

```none id="r5c8e9"
schema.hcl modified
        ↓
atlas migrate diff
        ↓
Migration SQL generated
        ↓
Migration stored in GitHub
        ↓
atlas migrate apply
        ↓
Database updated incrementally
```

## Commands

Generate migration:

```none id="v0m5hj"
atlas migrate diff add_changes --env local
```

Apply migration:

```none id="nmr8zn"
atlas migrate apply --env local
```

## Result

* Incremental SQL generated automatically
* Migration history maintained
* Safe ordered execution achieved

## Where Used in POC

Used during:

* Schema modifications
* Incremental updates
* Jenkins CI/CD automation


---

# Comparison Between Both Approaches

| Feature | Declarative | Versioned Migration |
|----|----|----|
| Schema Synchronization | Yes | Yes |
| Migration Files | No | Yes |
| Incremental Tracking | Limited | Full |
| Audit History | Limited | Full |
| CI/CD Friendly | Moderate | High |
| Production Ready | Moderate | High |
| Rollback Support | Limited | Better |
| Best Use Case | Development | Production |


---

# Final POC Strategy

This implementation combines both methods:

| Phase | Method Used |
|----|----|
| Initial Schema Deployment | Declarative |
| Incremental Schema Changes | Versioned Migration |
| Jenkins Automation | Versioned Migration |
# 9. Manual Migration Workflow

# Step 1 – Apply Initial Schema

Run:

```none

atlas schema apply --env local
```

Result:

* Atlas compares schema with database
* Required SQL generated automatically
* Schema applied to PostgreSQL


---

# Step 2 – Generate Versioned Migration

Run:

```none

atlas migrate diff init --env local
```

Result:

* SQL migration generated
* Stored in `migrations/`

Example:

```none

migrations/
├── 20260518082703_auto_changes.sql
├── atlas.sum
```


---

# Step 3 – Apply Migration

Run:

```none

atlas migrate apply --env local
```

Result:

* Incremental migration executed
* Database updated successfully


---

# Step 4 – Modify Schema

Update:

```none

schema.hcl
```

Example changes:

* Add columns
* Add indexes
* Add constraints


---

# Step 5 – Generate Incremental Migration

Run:

```none

atlas migrate diff add_changes --env local
```

Result:

* Only new changes captured
* Existing migrations remain unchanged


---

# Step 6 – Apply Incremental Migration

Run:

```none

atlas migrate apply --env local
```

Result:

* Incremental schema evolution achieved


---

# 10. Migration Integrity Validation

Atlas automatically generates:

```none

atlas.sum
```

Purpose:

* Checksum validation
* Tamper detection
* Migration immutability

If migration files are modified manually:

* Atlas detects mismatch
* Migration execution fails


---

# 11. Jenkins CI/CD Automation

# Jenkins Workflow

```none

Developer Pushes Code
            ↓
GitHub Webhook Trigger
            ↓
Jenkins Pipeline Starts
            ↓
Checkout Repository
            ↓
Atlas Validates Migrations
            ↓
Atlas Applies Migration
            ↓
PostgreSQL Updated
```


---

# 12. Jenkins Prerequisites

Ensure Jenkins has:

* Git plugin
* Pipeline plugin
* Atlas CLI installed
* PostgreSQL connectivity
* GitHub repository access


---

# 13. Jenkinsfile Responsibilities

The Jenkins pipeline handles:

| Stage | Purpose |
|----|----|
| Checkout | Pull latest repository |
| Validation | Validate migration integrity |
| Migration Apply | Apply pending migrations |
| Deployment Status | Report deployment result |


---

# 14. Suggested Jenkins Pipeline Stages

## Stage 1 – Checkout Code

Pull latest repository from GitHub.


---

## Stage 2 – Verify Atlas

Check Atlas installation.


---

## Stage 3 – Validate Migration Files

Validate:

* Checksum integrity
* Migration ordering


---

## Stage 4 – Apply Migrations

Execute:

```none

atlas migrate apply --env local
```


---

## Stage 5 – Deployment Success

Confirm successful schema deployment.


---

# 15. CI/CD Automation Benefits

* Eliminates manual deployment
* Enables repeatable migrations
* Reduces human error
* Improves deployment consistency
* Supports DevOps workflows


---

# 16. Current Workflow Achieved

```none

Developer updates schema.hcl
            ↓
Git Push
            ↓
Jenkins Pipeline Triggered
            ↓
Atlas generates/applies migration
            ↓
Migration stored in GitHub
            ↓
PostgreSQL schema updated
```


---

# 17. Validation Performed

| Validation | Result |
|----|----|
| PostgreSQL connectivity | Success |
| Atlas installation | Success |
| Migration generation | Success |
| Migration execution | Success |
| Incremental updates | Success |
| Jenkins integration | Success |
| Checksum validation | Success |


---

# 18. Benefits Observed

* Database version control
* Automated SQL generation
* Incremental schema evolution
* CI/CD integration
* Migration consistency
* Schema drift prevention
* Audit-friendly deployments


---

# 19. Future Enhancements

Possible future improvements:

* Rollback automation
* Dev → QA → Prod promotion
* Slack notifications
* Email alerts
* Approval gates
* Atlas Cloud integration
* Automated testing


---

# 20. Conclusion

This POC successfully demonstrates automated PostgreSQL database migration management using Atlas and Jenkins.

The implementation achieved:

* Schema-as-Code
* Automated migration generation
* Version-controlled database changes
* CI/CD-driven migration execution
* Incremental schema evolution
* Migration integrity validation

The solution provides a strong foundation for production-grade Database DevOps automation.


