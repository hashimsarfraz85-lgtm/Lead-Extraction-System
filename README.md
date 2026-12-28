# Lead Extraction and Email Validation Workflow

A documented lead enrichment workflow that tries multiple email discovery tools, validates the first usable result, and routes validated contacts into GoHighLevel.

## What it does

The workflow accepts company information, checks a sequence of email extraction services, and validates any email found. A valid address is sent to GoHighLevel, where the contact can be created or updated, tagged, added to a pipeline, and passed into the relevant automations. After a valid result is processed, the extraction flow stops.

## Workflow

1. Start with company information. D7 Lead Finder is listed as a possible company finder; it is outside the current extraction flow.
2. Try the configured email extraction tools in sequence. The project document lists Apollo, Hunter, Snov.io, and Tomba.io as options.
3. When a tool returns an email, send it to NeverBounce for validation.
4. If the address is valid, send the lead to GoHighLevel and stop the extraction flow.
5. If no email is found or validation fails, continue to the next extraction tool. If the final attempt produces no valid email, end without sending the lead to GoHighLevel.

## Tools named in the project materials

- **Email extraction:** Apollo, Hunter, Snov.io, Tomba.io
- **Email validation:** NeverBounce
- **CRM destination:** GoHighLevel
- **Company finder candidate:** D7 Lead Finder

The specific provider order and connection settings depend on the deployed configuration.

## Demo and supporting material

[Open the Google Drive project folder](https://drive.google.com/drive/folders/133HpMLfJyNu0vAmUKuXu7AhVX3NqX1w_?usp=drive_link) for the workflow diagram and demonstration video. Access depends on the folder's sharing settings.

## Scope

This repository describes the workflow and its purpose. It does not include Make.com or n8n scenario blueprints, exported automation configuration, credentials, or lead data.
