# Riya AI — Testing and Quality Assurance

## 1. Overview

Quality assurance is an important part of the Riya AI development process.

Separate QA workflows and database infrastructure are used to validate customer lookup, call-result processing, data consistency, and workflow reliability without modifying the original live workflows.

## 2. Testing Environment

The QA environment includes:

- Sarvam AI voice agent
- n8n Cloud QA workflows
- Google Sheets QA CRM
- Neon PostgreSQL QA database

## 3. Customer Lookup Testing

The customer lookup workflow is tested for:

- Existing customer identification
- Phone number normalization
- CRM record matching
- Handling of unmatched customers
- Consistent customer information retrieval

## 4. Call Result Testing

The save call results workflow is tested for:

- Call data processing
- Customer information updates
- Interaction identification
- Call record storage
- Missing-field handling
- Duplicate interaction prevention

## 5. Duplicate Prevention

The system incorporates identifiers such as:

- `phone_key` for normalized customer identification
- `call_id` and `interaction_id` for interaction tracking

These identifiers support consistent record management and idempotent processing.

## 6. Data Validation

QA checks consider:

- Customer record consistency
- Call record completeness
- Phone number normalization
- Timestamp handling
- CRM counter updates
- Interaction matching

## 7. Failure Monitoring and Backup

The project includes draft automation for:

- QA CRM backup
- Workflow failure monitoring
- Error handling
- Recovery planning

These components require appropriate verification before production deployment.

## 8. Analytics Reconciliation Testing

The reconciliation design considers:

- Interaction ID correlation
- Retry handling
- Out-of-order events
- Timestamp differences
- UTC and Asia/Kolkata time conversion
- Preservation of appointment status

## 9. Production Safety

QA testing is performed separately from the original live workflows.

The project follows these principles:

- Preserve original production workflows.
- Maintain backups before changes.
- Validate modifications in QA.
- Avoid exposing customer information.
- Verify integrations before deployment.

## 10. Testing Status

Testing and validation activities have been performed on selected QA workflows.

Additional testing is required for draft automation, reconciliation, and future production deployment changes.

---

**Project:** Riya AI — Automotive Voice Agent  
**Testing Platform:** n8n Cloud, Google Sheets QA, Neon PostgreSQL
