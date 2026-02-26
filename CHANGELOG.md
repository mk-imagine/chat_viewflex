# Changelog

## [0.6] - 2026-02-26

### Fixed
- **Claude**: Added support for the page container element (`max-w-2xl`) that caused the chat window to remain narrow on initial page load. The extension now overrides its `max-width` to match the configured conversation width.

## [0.5] - Initial release

- Flexible conversation width control for Google Gemini, ChatGPT, and Claude
- Per-site width settings persisted via browser storage
- MutationObserver-based approach to handle SPA navigation and dynamic content
