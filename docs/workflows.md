# Riya AI — Automation Workflows

## 1. Overview

Riya AI uses n8n Cloud to automate backend operations between the AI voice agent, CRM, and database infrastructure.

The automation layer handles customer identification, interaction data processing, CRM updates, and follow-up operations.

## 2. Customer Lookup Workflow

**Purpose:** Identify existing customers using their phone numbers.

### Processing Logic

1. Receive customer phone number from the voice agent.
2. Normalize the phone number into a consistent format.
3. Generate or retrieve the corresponding phone key.
4. Search the Customers CRM.
5. Identify whether the customer already exists.
6. Return the available customer information to the voice agent.

### Important Implementation Detail

The project uses normalized phone keys to maintain consistency between incoming phone numbers and CRM records.

Example format:

`p_91XXXXXXXXXX`

## 3. Save Call Results Workflow

**Purpose:** Process and store customer interaction results.

### Processing Logic

1. Receive call result information.
2. Process customer and interaction identifiers.
3. Validate the available customer information.
4. Prepare the call record.
5. Store the interaction in Call_Records.
6. Update relevant customer information in Customers.

### Data Management

The CRM is organized around two primary datasets:

- Customers — Customer information and interaction summaries.
- Call_Records — Individual call and interaction records.

## 4. Follow-up Automation

**Purpose:** Support customer follow-up operations.

The planned automation covers:

- Eligible appointment reminders.
- Follow-up for customer enquiries.
- Handling failed calls.
- Confirmation and rescheduling scenarios.
- Duplicate reminder prevention.

Follow-up operations must respect appointment eligibility and confirmation status.

## 5. QA Workflow Infrastructure

Separate QA workflows are maintained to validate automation without modifying the original live workflows.

### QA Capabilities

- Customer lookup validation.
- Call result storage validation.
- Duplicate customer testing.
- Duplicate interaction testing.
- Data consistency checks.
- Failure monitoring.
- Backup preparation.

## 6. Data Integrity

The automation design incorporates:

- Phone number normalization.
- Interaction ID tracking.
- Idempotent processing.
- Duplicate prevention.
- Missing-field validation.
- Error monitoring.
- Retry handling.

## 7. Analytics Reconciliation

The project includes a read-only reconciliation design to correlate voice platform analytics with workflow records.

The design considers:

- Interaction ID matching.
- Different timestamp sources.
- UTC and local time handling.
- Retry events.
- Out-of-order events.
- Preservation of original appointment status.

## 8. Production Safety

The original live workflows must remain protected during QA development.

Important safeguards:

- Maintain workflow backups.
- Test changes using separate QA workflows.
- Never overwrite production credentials.
- Validate workflow changes before deployment.
- Avoid exposing customer information.

## 9. Current Development Scope

The project includes live customer lookup and call-result automation, separate QA workflow versions, and additional follow-up, backup, monitoring, and reconciliation development.

Not every planned or draft workflow should be considered production-ready.

---

**Project:** Riya AI — Automotive Voice Agent  
**Automation Platform:** n8n Cloud
