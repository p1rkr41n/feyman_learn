# Sources Policy: {{TOPIC_NAME}}

<!--
Edit this file to control where Stage 1 research gathers primary sources, then re-run `/feynman research <topic>`.
- Search Order: Read specific entries in `## Allow` first. Fall back to broader Internet search ONLY if `## Allow` sources are insufficient AND `Internet` is not blocked by `## Deny`.
- Conflict Precedence:
  1. Exact same target in both `## Allow` and `## Deny` (e.g., `Internet` in both) -> `Deny` wins.
  2. Specific `Allow` overrides broad `Deny` (e.g., `Deny: Internet` + `Allow: ./internal-docs/` for local-only, or `Allow: https://spec.example.org/` for whitelist-only, staying strictly within the whitelisted host/prefix). Specific `Deny` overrides broad `Allow: Internet`.
- Entry Formats: local workspace file/folder (`./docs/architecture.md`, `./internal-docs/`), URL or domain (`https://spec.example.org/`, `example-blog.com`), organization/vendor name (`Acme Corp`), or `Internet`.
-->

## Allow

- Internet
<!-- Add preferred local paths, URLs, domains, or organizations (one per bullet):
- ./docs/architecture.md
- ./internal-docs/
- https://spec.example.org/
- Example Org
-->

## Deny

<!-- Add blocked websites/domains, organization names, or `Internet` (one per bullet):
- Internet
- example-blog.com
- Acme Corp
-->
