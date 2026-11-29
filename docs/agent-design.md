# Riya AI — Voice Agent Design

## 1. Introduction

Riya AI is a conversational voice assistant developed for automotive dealership customer engagement.

The agent is designed to interact with customers through natural voice conversations, understand their requirements, collect relevant information, and trigger backend automation workflows.

## 2. Voice AI Platform

**Platform:** Sarvam AI

Sarvam AI provides the voice interaction layer for Riya AI.

The agent connects conversational interactions with backend automation through integrated workflows.

## 3. Customer Interaction Capabilities

### Customer Identification
- Collect customer phone information.
- Identify existing customers through CRM lookup.
- Support customer information retrieval.

### New Customer Enquiries
- Capture customer details.
- Understand vehicle interests.
- Record enquiry information for CRM processing.

### Vehicle Enquiries
- Understand customer interest in vehicle models.
- Capture relevant requirements.
- Support dealership enquiry handling.

### Test Drive and Dealership Visits
- Capture customer preferences.
- Collect preferred visit dates and times.
- Support visit-related enquiry processing.

### Home Car Visits
- Handle customer enquiries about home car visits.
- Capture relevant customer preferences and scheduling information.

## 4. Conversation Design

The agent is designed around the following interaction stages:

1. Customer greeting.
2. Understanding the customer's purpose.
3. Customer identification, where applicable.
4. Enquiry and requirement collection.
5. Confirmation of relevant information.
6. Backend workflow execution.
7. Appropriate conversation closure.

## 5. Backend Integration

Riya AI uses n8n workflows to support backend operations, including:

- Customer lookup.
- CRM data processing.
- Call result storage.
- Interaction tracking.
- Follow-up automation.

## 6. Customer Data Handling

The system uses structured customer and interaction information to support CRM operations.

Important data considerations include:

- Customer identification.
- Phone number normalization.
- Customer enquiry details.
- Interested vehicle model.
- Preferred visit information.
- Interaction identifiers.
- Call records.

## 7. Reliability Considerations

The agent and automation architecture consider:

- Accurate information collection.
- Consistent customer identification.
- Duplicate interaction prevention.
- Appropriate handling of missing information.
- Reliable workflow execution.
- Protection of customer information.

## 8. Scope and Limitations

Actual conversational capabilities depend on the deployed agent prompt, integrations, workflow configuration, and connected services.

This document describes the agent's intended design and supported project areas, not a guarantee that every capability is enabled in every deployment.

---

**Project:** Riya AI — Automotive Voice Agent  
**Voice AI Platform:** Sarvam AI
