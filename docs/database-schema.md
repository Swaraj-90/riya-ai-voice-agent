# Riya AI — Database and CRM Architecture

## 1. Overview

Riya AI uses structured data management to maintain customer information, call records, and interaction history.

The project integrates Google Sheets as the CRM layer and Neon PostgreSQL as a separate QA database infrastructure.

## 2. Google Sheets CRM

The CRM is organized into two primary datasets.

### Customers

Purpose: Maintain customer-level information.

The customer dataset supports:

- Customer identification
- Normalized phone number keys
- Customer name
- Interested vehicle model
- Preferred visit information
- Last interaction tracking
- Total call tracking

### Call_Records

Purpose: Maintain individual customer interaction records.

The call records dataset supports:

- Call identification
- Interaction identification
- Customer reference
- Call metadata
- Customer enquiry information
- Conversation outcomes
- Interaction history

## 3. Data Identification

### Phone Key

The project uses a normalized `phone_key` to maintain consistent customer identification.

Example:

`p_91XXXXXXXXXX`

This helps standardize phone number matching between incoming interactions and CRM records.

### Interaction ID

Interaction identifiers are used to associate call events with their corresponding records and support idempotent processing.

## 4. Important Data Fields

The call-result data contract includes fields such as:

- `confirmed_customer_name`
- `latest_interested_model`
- `preferred_visit_datetime`
- `enquiry_type`
- `call_date`
- `call_direction`
- `preferred_language`

These fields support customer information processing and interaction tracking.

## 5. Neon PostgreSQL QA Infrastructure

The project includes a Neon PostgreSQL database named `riya-ai-qa`.

Its intended role is to support:

- QA infrastructure
- Database integration testing
- Data validation
- Workflow testing
- Future analytics and reconciliation requirements

Production and QA environments should remain logically separated.

## 6. Data Integrity Considerations

The database and CRM design considers:

- Consistent phone number normalization
- Unique interaction identification
- Duplicate-call prevention
- Idempotent data processing
- Missing-field validation
- Timestamp consistency
- Customer record updates

## 7. Analytics Reconciliation

The project includes a reconciliation design to correlate voice platform analytics with automation records.

Key considerations include:

- Interaction ID matching
- Different timestamp sources
- UTC and Asia/Kolkata time handling
- Retry events
- Out-of-order events
- Preservation of original appointment status

## 8. Security and Privacy

The following information must never be published in this repository:

- Real customer names and phone numbers
- Customer call transcripts
- Database connection strings
- API keys and credentials
- Production CRM exports
- Private database records

Only sanitized schemas and synthetic sample data should be used in public documentation.

## 9. Architecture Summary

Sarvam AI → n8n Automation → Google Sheets CRM

Neon PostgreSQL provides a separate QA database environment.

---

**Project:** Riya AI — Automotive Voice Agent  
**CRM:** Google Sheets  
**Database:** Neon PostgreSQL
