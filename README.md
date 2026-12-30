# sv

Everything you need to build a Svelte project, powered by [`sv`](https://github.com/sveltejs/cli).

## Creating a project

If you're seeing this, you've probably already done this step. Congrats!

```sh
# create a new project
npx sv create my-app
```

To recreate this project with the same configuration:

```sh
# recreate this project
pnpm dlx sv@0.17.1 create --template minimal --types ts --add prettier eslint vitest="usages:unit,component" playwright tailwindcss="plugins:typography,forms" paraglide="languageTags:en, es+demo:no" ai-tools="ide:claude-code,gemini,vscode+delivery:plugin+tools:mcp,svelte-code-writer,svelte-core-bestpractices,svelte-file-editor+mcpSetup:remote" --install pnpm .
```

## Developing

Once you've created a project and installed dependencies with `npm install` (or `pnpm install` or `yarn`), start a development server:

```sh
npm run dev

# or start the server and open the app in a new browser tab
npm run dev -- --open
```

## Building

To create a production version of your app:

```sh
npm run build
```

You can preview the production build with `npm run preview`.

> To deploy your app, you may need to install an [adapter](https://svelte.dev/docs/kit/adapters) for your target environment.

## Signature

The footer and this README are signed by Cookie. How the signature looks and where it goes is defined in the [FluxerDevs/signature](https://github.com/FluxerDevs/signature) repository, which must be used for any change to it. `AGENTS.md` says where each part lives in this project.

---

<a href="https://cookie.fluxer.name"><img src="src/lib/assets/cookie.png" width="24" height="24" align="center" alt=""> made by Cookie</a>

Baked by the community, for the community. This project is not run by, endorsed by, or affiliated with Fluxer Platform AB.
