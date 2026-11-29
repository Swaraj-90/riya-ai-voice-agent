# Riya AI — System Architecture

## 1. Overview

Riya AI is an AI-powered voice assistant designed for automotive dealership customer interactions. It integrates conversational AI, workflow automation, CRM data management, and database infrastructure.

The system is designed to streamline customer communication and automate repetitive dealership operations.

## 2. System Components

### Sarvam AI — Voice Agent
- Handles voice-based customer conversations.
- Understands customer enquiries and intent.
- Collects relevant customer information.
- Supports customer interaction and booking enquiries.

### n8n — Automation Layer
- Orchestrates backend workflows.
- Connects the voice agent with CRM and databases.
- Performs customer lookup and data processing.
- Automates call result storage and follow-up processes.

### Google Sheets — CRM
- Maintains customer information.
- Stores customer enquiry and interaction records.
- Supports customer lookup and CRM updates.

### PostgreSQL / Neon — QA Infrastructure
- Provides database infrastructure for quality assurance.
- Supports validation and data integrity testing.
- Enables workflow testing and reconciliation.

## 3. High-Level Architecture

Customer
↓
Voice Interaction
↓
Sarvam AI — Riya
↓
n8n Workflow Automation
↓
Customer Lookup / Data Processing / Call Result Storage
↓
Google Sheets CRM and PostgreSQL QA Infrastructure

## 4. Core Workflow

### Customer Interaction
Customers communicate with Riya through voice calls.

### AI Processing
The voice agent processes the conversation, identifies customer intent, and gathers relevant information.

### Workflow Execution
n8n executes the associated workflow for customer lookup, data processing, or call result handling.

### Data Management
Customer and interaction information is processed and stored in the relevant CRM infrastructure.

### Quality Assurance
Separate QA workflows and database infrastructure are used for testing and validation.

## 5. Automation Areas

- Customer identification
- Lead capture
- Customer enquiry processing
- Call data management
- Test-drive and dealership visit enquiries
- Home car visit enquiries
- Follow-up automation
- QA and workflow validation

## 6. Reliability and Data Integrity

The system development includes considerations for:

- Phone number normalization
- Duplicate record prevention
- Idempotent processing
- Call identification
- Error monitoring
- Workflow validation
- Data reconciliation

## 7. Security

Production credentials, API keys, customer data, private webhook URLs, and confidential dealership information must remain protected.

Public workflow exports should be sanitized before publication.

## 8. Project Scope

Riya AI demonstrates the integration of conversational AI, workflow automation, CRM systems, and database infrastructure for automotive customer engagement.

This documentation represents the project's architectural design and development scope. Individual capabilities may vary depending on deployment and workflow configuration.
