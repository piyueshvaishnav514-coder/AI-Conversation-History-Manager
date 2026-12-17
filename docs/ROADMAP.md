# Product Roadmap

The roadmap is intentionally staged. Prove that users can safely import, find, and control their own conversation archive before expanding to automatic capture or cloud features.

## Phase 0 — Product definition

- [x] Define the problem and product principles.
- [x] Choose a privacy-first, user-controlled MVP direction.
- [ ] Interview potential users about their current AI-history workflow.
- [ ] Define supported import formats using real, user-provided sample exports.
- [ ] Write acceptance criteria and threat model before handling sensitive data.

**Exit criteria:** A concise product specification, validated user needs, and sample files for parser tests.

## Phase 1 — Local-first MVP

- [ ] Create the web app shell and accessible navigation.
- [ ] Implement ChatGPT official-export upload flow, with clear explanation of what will be imported.
- [ ] Validate archive structure and show an import preview before saving.
- [ ] Normalize conversations into a provider-neutral schema.
- [ ] Store imported conversations locally (IndexedDB).
- [ ] Build conversation list and detail reader.
- [ ] Add keyword search across titles and message text.
- [ ] Add provider/date filters and basic sorting.
- [ ] Support export of a conversation and export of the full archive.
- [ ] Support deletion of one conversation and deletion of all local data.
- [ ] Add tests for parsing, malformed files, duplicate imports, search, export, and deletion.

**MVP success measure:** A user can import their own supported archive, find an old conversation, export it, and delete it without creating an account or sending archive contents to a server.

## Phase 2 — Import quality and portability

- [ ] Improve duplicate detection and re-import behavior.
- [ ] Add clear import error reports and partial-import recovery.
- [ ] Document the internal archive format and version it.
- [ ] Evaluate additional provider export formats only where official user exports are available.
- [ ] Add backup/restore with explicit user action.

## Phase 3 — Browser extension (carefully scoped)

- [ ] Prototype a Chrome/Edge extension using supported extension APIs.
- [ ] Make capture opt-in per supported site and clearly visible.
- [ ] Require a user action to save a conversation unless the user has explicitly enabled a clearly described rule.
- [ ] Avoid collecting credentials, cookies, unrelated page content, or hidden data.
- [ ] Review each provider's terms, technical restrictions, and applicable policies before enabling capture.
- [ ] Provide pause, disable, inspect, export, and delete controls.

**Release gate:** Do not ship a provider-specific capture integration until its method has been reviewed for terms compliance, security, and user transparency.

## Phase 4 — Optional sync and accounts

- [ ] Conduct a privacy and security review before adding a backend.
- [ ] Design encryption and key management; do not claim end-to-end encryption until independently reviewed.
- [ ] Make cloud sync opt-in and explain what leaves the device.
- [ ] Add account data export and account deletion.
- [ ] Define retention, backup deletion, incident response, and access-control policies.

## Phase 5 — Better retrieval

- [ ] Add semantic search only after reliable keyword search.
- [ ] Make embeddings optional and explain where processing occurs.
- [ ] Add source links, timestamps, and citations back to the original saved conversation.
- [ ] Consider cross-conversation summaries as an optional feature with clear provenance.

## Non-goals for the first release

- No silent background collection.
- No password, cookie, or session-token collection.
- No bypassing provider access controls or rate limits.
- No promise to save every conversation from every AI service.
- No cloud upload by default.
