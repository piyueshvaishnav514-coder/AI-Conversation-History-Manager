# Privacy and Security Principles

AI conversations can contain highly sensitive personal, business, and professional information. Privacy and security are core product requirements, not optional enhancements.

## MVP defaults

- Local-first storage: imported conversations remain on the user's device/browser.
- No account required for the initial local-only workflow.
- No background upload of conversation content.
- No analytics containing message text, titles, prompts, or responses.
- Clear import preview and explicit confirmation before saving.
- Visible controls to inspect, export, and delete stored data.

## Data minimization

Collect and retain only fields needed for the feature. Do not collect provider passwords, cookies, session tokens, or unrelated browsing history. Avoid collecting page content outside a user-selected conversation.

## Browser and import security

- Treat all imported files and message content as untrusted.
- Validate file size, structure, field types, and nesting depth.
- Render message text as text; sanitize any supported rich content.
- Never execute scripts or HTML from imported archives.
- Defend against malicious filenames and archive path traversal.
- Keep dependencies updated and review permissions requested by any extension.
- Do not expose stored conversations to third-party scripts.

## User controls

The product should make it easy to:
- See what data has been saved.
- Export an individual conversation or the complete archive.
- Delete selected conversations.
- Delete all locally stored data.
- Pause or disable any optional capture feature.
- Understand whether data is local or synced.

## Future cloud sync requirements

Cloud sync is not part of the MVP. Before implementing it:
- Create a documented threat model.
- Define encryption at rest and in transit.
- Design key management and recovery carefully.
- Restrict employee/service access and audit privileged access.
- Define retention, backup expiry, deletion propagation, and incident response.
- Provide account export and account deletion.
- Commission an independent security review appropriate to the product's risk.

Do not market the system as end-to-end encrypted unless the architecture and implementation have been reviewed and substantiate that claim.

## Compliance and platform boundaries

Use official exports and documented APIs where available. Review current terms, developer policies, privacy laws, and applicable consent requirements for each integration and target market. Do not bypass authentication, access controls, technical restrictions, or rate limits. Obtain informed user consent for any capture behavior.
