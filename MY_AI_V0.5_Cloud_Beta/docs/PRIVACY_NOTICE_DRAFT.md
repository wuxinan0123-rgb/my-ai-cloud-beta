# MY AI — Privacy Notice Draft (not legal advice)

This is a product-content draft for review before inviting external testers. It is not a final privacy policy.

## Information MY AI handles
- Account email and password verifier (the original password is not stored).
- Personal information users choose to save: memories, chat messages, projects, tasks, thinking-profile settings and feedback.
- Basic security/session records and operational logs.

## How information is used
- To provide the MY AI personal assistant and its memory, project and task features.
- To authenticate accounts, maintain sessions, prevent abuse and protect service integrity.
- If an AI model provider is configured, relevant chat text and selected memory context may be sent to that provider to generate a response. The operator must disclose the selected provider and review its terms and data-retention settings before launch.

## Storage and access
- The current cloud-beta candidate stores account records separately from each user's personal-data database.
- The current implementation uses SQLite files on the hosting provider's persistent disk. The application does not yet provide its own field-level or database-file encryption.
- Hosting operators and the configured model provider may process data as needed to operate the service. Access must be restricted and documented before beta.

## User controls
- Users can review, edit and delete saved memories and export supported personal data from within the app.
- Account deletion and a complete self-service deletion workflow are not yet implemented. Do not invite external testers until a documented deletion request process is operational.
- AI memory extraction and thinking-model changes are review-first; they are not silently applied.

## Before publication, the operator must complete
- Identify the legal entity/controller and contact details.
- Confirm lawful basis, purpose limitation, data minimization and retention periods.
- Identify hosting and model subprocessors, data locations and transfer safeguards.
- Finalize deletion, backup-retention and breach-response procedures.
- Complete the appropriate UK/EU data-protection review and obtain qualified legal advice where needed.
- Publish final terms and a clear consent/notice flow before any external beta.
