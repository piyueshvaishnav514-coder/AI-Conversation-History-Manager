# Platform Integration Strategy

The product may eventually support conversations from multiple AI assistants, but support must be added provider by provider. A provider name in the roadmap does not mean an integration currently exists.

## Preferred integration order

1. **Official user export** — user downloads their archive from the provider and imports it into this app.
2. **Official API** — use only documented APIs with the required authorization and permissions. An API may not expose a user's full chat history.
3. **User-triggered browser extension workflow** — consider only when permitted by the provider's current terms and technically safe.
4. **Manual import** — support documented user-owned formats where practical.

## Initial target: ChatGPT export import

- Ask the user to request their data through the official ChatGPT data-export controls.
- Let the user select the downloaded archive locally.
- Inspect the actual export structure and implement a parser against fixtures.
- Show an import preview and clearly report unsupported records.
- Do not ask the user for their ChatGPT password or session cookie.

Export formats can change. Keep parsing code versioned and covered by fixtures.

## Other possible providers

Potential future sources include Claude, Gemini, Grok, DeepSeek, and Perplexity. For each one, first investigate:
- Whether an official conversation export exists.
- Whether a documented API provides the required data and permissions.
- Whether automated capture is allowed by current terms and policies.
- What user consent and privacy disclosures are required.
- Whether the data format can be tested with user-supplied examples.

Do not promise availability until an integration has been implemented and tested.

## Extension design requirements

If a browser extension is approved for a provider:
- Request the minimum host permissions possible.
- Clearly explain which site and content can be accessed.
- Make saving user-triggered by default.
- Show a visible saved/not-saved state.
- Do not read credentials, cookies, or unrelated tabs.
- Provide pause/disable and deletion controls.
- Keep provider adapters isolated and independently disableable.

## Important limitation

Provider websites, APIs, and terms change. This project must not scrape private pages, bypass technical restrictions, or represent unofficial methods as official integrations. Re-check the current provider documentation and terms before every integration release.
