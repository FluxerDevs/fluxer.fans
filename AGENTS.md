## Project Configuration

- **Language**: TypeScript
- **Package Manager**: pnpm
- **Add-ons**: prettier, eslint, vitest, playwright, tailwindcss, paraglide, ai-tools

## Commit Convention

Commit messages follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/):

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

- Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.
- Description is imperative and lowercase, with no trailing period (e.g. `feat(scene): add crowd wave`).
- Breaking changes use `!` after the type/scope and/or a `BREAKING CHANGE:` footer.

## Signature

This site is signed by Cookie, like the other projects Cookie makes for Fluxer. The signature is the one part they share, so people can tell who made them; everything else about the site keeps its own look.

- The [FluxerDevs/signature](https://github.com/FluxerDevs/signature) repository (private) is the source of truth. Read it before touching the signature, and change the rules, wording, icon or colors there first, never only here.
- On the site it's `src/lib/components/CookieMark.svelte`, placed once, in the last row of `FinePrint.svelte` with the unofficial line. It's always the last item on the page, or on the same row as the last items when they fit. Don't add it anywhere else on the page.
- Its text stays in English on `/es/`, so it's written in the component and not in `messages/`. The unofficial line is translated: it's `unofficial_line` in `messages/`, with the exact English and Spanish words from that repository.
- The icon is `src/lib/assets/cookie.png`, a copy of the one in that repository, and the red is `--color-cookie` in `src/routes/layout.css`.
- `README.md` ends with the signature too. Keep it last.

---

You are able to use the Svelte MCP server, where you have access to comprehensive Svelte 5 and SvelteKit documentation. Here's how to use the available tools effectively:

## Available Svelte MCP Tools:

### 1. list-sections

Use this FIRST to discover all available documentation sections. Returns a structured list with titles, use_cases, and paths.
When asked about Svelte or SvelteKit topics, ALWAYS use this tool at the start of the chat to find relevant sections.

### 2. get-documentation

Retrieves full documentation content for specific sections. Accepts single or multiple sections.
After calling the list-sections tool, you MUST analyze the returned documentation sections (especially the use_cases field) and then use the get-documentation tool to fetch ALL documentation sections that are relevant for the user's task.

### 3. svelte-autofixer

Analyzes Svelte code and returns issues and suggestions.
You MUST use this tool whenever writing Svelte code before sending it to the user. Keep calling it until no issues or suggestions are returned.

### 4. playground-link

Generates a Svelte Playground link with the provided code.
After completing the code, ask the user if they want a playground link. Only call this tool after user confirmation and NEVER if code was written to files in their project.
