# Initial Technical Architecture

This document describes a proposed architecture for the MVP. Validate choices with prototypes before treating them as final.

## High-level components

1. **Web application** — import, browse, search, inspect, export, and delete saved conversations.
2. **Import pipeline** — accepts a user-selected archive, validates it, parses provider-specific structures, and converts them to a common schema.
3. **Provider adapters** — isolated parsers for each supported export format. An adapter must fail safely and report unsupported structures.
4. **Local data store** — IndexedDB for browser-based MVP persistence.
5. **Search service** — starts with indexed keyword search; semantic retrieval is a later optional phase.
6. **Optional extension** — a separate component, only after provider-specific compliance and security review.
7. **Optional sync service** — out of MVP scope; requires a separate threat model and explicit opt-in.

## Data flow for MVP

1. User selects an export file.
2. App checks file type, size, and expected structure.
3. Parser converts supported records into normalized conversation objects.
4. App displays an import preview and explains local storage behavior.
5. User confirms import.
6. Records are written to IndexedDB.
7. Search and browsing run locally.
8. User can export or delete records at any time.

Do not upload raw archives to a server in the local-first MVP.

## Suggested normalized data model

```ts
type Provider =
  | "chatgpt"
  | "claude"
  | "gemini"
  | "grok"
  | "deepseek"
  | "perplexity"
  | "other";

interface Conversation {
  id: string;
  provider: Provider;
  title: string;
  createdAt?: string; // ISO 8601 when available
  updatedAt?: string; // ISO 8601 when available
  messages: Message[];
  sourceFormat: string;
  importedAt: string;
  metadata?: Record<string, unknown>;
}

interface Message {
  id: string;
  role: "system" | "user" | "assistant" | "tool" | "other";
  content: ContentPart[];
  createdAt?: string; // ISO 8601 when available
  parentId?: string;
  metadata?: Record<string, unknown>;
}

interface ContentPart {
  type: "text" | "image" | "file" | "other";
  text?: string;
  name?: string;
  mimeType?: string;
  // Store references/metadata where possible; avoid embedding huge binary data in records.
}
```

Treat imported metadata as untrusted input. Validate fields, cap sizes, and avoid rendering imported HTML as executable content.

## Suggested repository layout

```
.
├── README.md
├── docs/
│   ├── ROADMAP.md
│   ├── ARCHITECTURE.md
│   ├── PRIVACY-AND-SECURITY.md
│   └── PLATFORM-INTEGRATIONS.md
├── apps/
│   └── web/
├── packages/
│   ├── conversation-schema/
│   ├── importers/
│   └── search/
└── tests/
```

The folders are a proposed future structure; they do not exist yet.

## Engineering practices

- Keep provider-specific parsing isolated from the core schema.
- Version the schema and import formats.
- Use deterministic parser fixtures with anonymized or synthetic test data.
- Handle malformed archives without crashing or silently dropping data.
- Never log conversation contents, access tokens, or uploaded archive contents.
- Add automated tests before supporting each new export format.
- Keep export and delete operations understandable and testable.
