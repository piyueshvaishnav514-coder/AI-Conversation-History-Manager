# Recall AI — AI Conversation History Manager

A privacy-first workspace for saving, organizing, searching, and revisiting AI conversations you choose to keep.

**Current status:** MVP foundation committed. This is an early-stage project and has not yet been production-tested.

## What works in this MVP

- Import a user-selected ChatGPT official export file (`conversations.json`).
- Normalize supported text messages into a provider-neutral format.
- Store conversations in browser IndexedDB on the current device.
- Search conversation titles and message text.
- Filter by provider and open a conversation detail view.
- Export all or filtered conversations as JSON.
- Delete one conversation or clear the local archive.

## Important privacy behavior

The current MVP is local-first. It has no app backend, user accounts, analytics, or cloud sync. Imported conversation content stays in the browser's IndexedDB on this device. Clearing browser site data may remove it, so export backups of important records.

Never upload private conversation data to a third-party service unless you understand and explicitly approve that transfer.

## Run locally

Requirements: Node.js 20+ and npm.

```bash
npm install
npm run dev
```

Open the local URL printed by Vite.

Create a production build:

```bash
npm run build
npm run preview
```

## Import ChatGPT conversations

1. In ChatGPT, request your data export using the official account data export flow.
2. Download and extract the archive on your device.
3. Select the `conversations.json` file in Recall AI.
4. Your supported text conversations will be stored locally in this browser.

The parser supports common text messages in the export mapping structure. Some tool messages, branches, attachments, images, audio, and other multimodal content may be skipped or not fully represented yet.

## Provider support

| Provider | Current support |
|---|---|
| ChatGPT | Initial official-export JSON importer |
| Claude | Planned; not implemented |
| Gemini | Planned; not implemented |
| Grok | Planned; not implemented |
| DeepSeek | Planned; not implemented |
| Perplexity | Planned; not implemented |

Official APIs generally do not provide unrestricted access to a user's existing native chat history. Future integrations will use documented APIs, official exports, or other methods permitted by the provider and explicitly authorized by the user. We will not build hidden scraping or access-control bypasses.

## Roadmap and docs

- [Product roadmap](docs/ROADMAP.md)
- [Technical architecture](docs/ARCHITECTURE.md)
- [Privacy and security](docs/PRIVACY-AND-SECURITY.md)
- [Platform integration strategy](docs/PLATFORM-INTEGRATIONS.md)

## Tech stack

- React + TypeScript + Vite
- IndexedDB via `idb`
- Lucide icons
- CSS responsive UI

## Project principles

- **User-controlled:** Save only data the user intentionally imports or chooses to save.
- **Privacy-first:** Local storage by default; cloud sync must be opt-in.
- **Transparent:** Make storage, export, and deletion behavior clear.
- **Portable:** Use documented export formats.
- **Provider-respectful:** Follow current provider terms and API documentation.

## Disclaimer

This is an independent project and is not affiliated with or endorsed by OpenAI, Anthropic, Google, xAI, DeepSeek, or Perplexity.
