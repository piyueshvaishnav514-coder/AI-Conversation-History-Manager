# AI Conversation History Manager

A privacy-first workspace for saving, organizing, searching, and revisiting conversations from multiple AI assistants.

**Project status:** Planning / MVP design  
**Initial goal:** Build a user-controlled conversation archive. The first release should prioritize reliable import, local storage, search, export, and deletion before attempting broad integrations.

## The problem

People use several AI assistants—such as ChatGPT, Claude, Gemini, Grok, DeepSeek, and Perplexity—but their conversations are spread across separate products. Finding an older answer or keeping a personal, searchable record can be difficult.

## Product vision

Give users one place to keep the AI conversations they choose to save, with clear consent and control over their data.

## Core principles

- **User-controlled:** Save only after a clear user action or an explicitly enabled setting.
- **Privacy-first:** Prefer local storage for the MVP; make any cloud sync optional and explain it clearly.
- **Transparent:** Show what is saved, where it is stored, and how to export or delete it.
- **Respect platform rules:** Use official exports and supported APIs. Do not silently scrape private pages or bypass access controls.
- **Portable:** Support export in documented, usable formats.

## MVP scope

1. Import a conversation archive supplied by the user (start with ChatGPT's official export format).
2. Parse and normalize conversations into a provider-neutral data model.
3. Store data locally in the user's browser/device.
4. Search conversation titles and message text.
5. Browse conversations by provider, date, and title.
6. Export selected conversations and delete individual or all stored records.

## Proposed technology (to validate)

- Web app: TypeScript + React
- Browser extension: TypeScript, built for Chrome/Edge using supported extension APIs
- Local persistence: IndexedDB in the browser; evaluate SQLite for desktop/mobile clients later
- Optional backend: add only when sync or account features are needed
- Testing: unit tests for import parsers, data model, search, and deletion

These are starting recommendations, not fixed implementation decisions.

## Documentation

- [Product roadmap](docs/ROADMAP.md)
- [Technical architecture](docs/ARCHITECTURE.md)
- [Privacy and security](docs/PRIVACY-AND-SECURITY.md)
- [Platform integration strategy](docs/PLATFORM-INTEGRATIONS.md)

## Development status

This repository currently contains planning documents. No production app, browser extension, or provider integration has been implemented yet.

## Important

This project is independent and is not affiliated with or endorsed by OpenAI, Anthropic, Google, xAI, DeepSeek, or Perplexity. Product names are used only to identify possible data sources. Always review each provider's current terms and supported export/API options before implementing an integration.
