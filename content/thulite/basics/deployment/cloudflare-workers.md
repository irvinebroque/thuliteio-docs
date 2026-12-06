---
title: "Cloudflare Workers"
description: "Deploy Thulite to Cloudflare Workers using the cf CLI or Git-connected Workers Builds, with automatic configuration, custom 404 handling, and local preview."
summary: "Deploy Thulite to Cloudflare Workers using the cf CLI or Git-connected Workers Builds, with automatic configuration, custom 404 handling, and local preview."
date: 2026-12-06T00:00:00+00:00
lastmod: 2026-12-06T00:00:00+00:00
draft: false
weight: 282
params:
  toc: true
  seo:
    title: "" # custom title (optional)
    description: "" # custom description (recommended)
    canonical: "" # custom canonical URL (optional)
    robots: "" # custom robot tags (optional)
---

Deploy your Thulite site to [Cloudflare Workers](https://developers.cloudflare.com/workers/static-assets/) to serve static assets globally from Cloudflare's network, with the option to add server-side logic or bindings later.

## Prerequisites

To get started, you need:

- A Cloudflare account. If you do not already have one, you can create a free account during setup.
- Node.js LTS (already required by Thulite).

## Deploy with the `cf` CLI

Use the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/) to configure, preview, and deploy your Thulite site from the terminal.

{{< steps >}}
{{< step >}}
Install the [`cf` CLI](https://developers.cloudflare.com/cf/):

{{< tabs "install-cf" >}}
{{< tab "npm" >}}

```bash
npm install --global cf
```

{{< /tab >}}
{{< tab "pnpm" >}}

```bash
pnpm add --global cf
```

{{< /tab >}}
{{< tab "Yarn" >}}

```bash
yarn global add cf
```

{{< /tab >}}
{{< /tabs >}}

You can also run `cf` without a global install using `npx cf`.
{{< /step >}}
{{< step >}}
Sign in to your Cloudflare account:

```bash
cf auth login
```

{{< /step >}}
{{< step >}}
Build your Thulite site so the static output is generated in `./public`:

{{< tabs "run-build" >}}
{{< tab "npm" >}}

```bash
npm run build
```

{{< /tab >}}
{{< tab "pnpm" >}}

```bash
pnpm run build
```

{{< /tab >}}
{{< tab "Yarn" >}}

```bash
yarn run build
```

{{< /tab >}}
{{< /tabs >}}

{{< /step >}}
{{< step >}}
Initialize automatic configuration or deploy the `./public` directory directly:

- **Auto-configure your project:** Run `cf init .` to detect your built `./public` directory, install `cf` as a dev dependency, generate [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/), and add a `deploy` script to `package.json`:

  ```bash
  cf init .
  cf deploy
  ```

- **Deploy `./public` directly:** Skip configuration files and publish your built output directory in one command:

  ```bash
  cf deploy ./public
  ```

  When `cloudflare.config.ts` exists in your project, `cf deploy ./public` also applies its Worker settings (such as the Worker name and `assets` options).

{{< /step >}}
{{< /steps >}}

Because Thulite builds static output with Hugo (`npm run build`), run your build step before deploying — or combine both in `package.json`:

```json {title="package.json"}
{
  "scripts": {
    "deploy": "npm run build && cf deploy ./public"
  }
}
```

Add `.cloudflare/` to your `.gitignore` file so local build output and generated types are not committed.

### Custom 404 pages and `cloudflare.config.ts`

If your Thulite site includes a `public/404.html` page, configure `assets.notFoundHandling` to `"404-page"` in `cloudflare.config.ts` so unmatched requests return your custom 404 page with an HTTP `404` status (install `cf` as a dev dependency with `npm install --save-dev cf` if you did not run `cf init .`).

```ts {title="cloudflare.config.ts"}
import { defineConfig } from "cf/config";

export default defineConfig({
  worker: {
    name: "my-thulite-site",
    compatibilityDate: "2026-11-27",
    observability: {
      enabled: true,
    },
    assets: {
      notFoundHandling: "404-page",
    },
  },
});
```

{{< callout context="note" icon="bulb" >}}
- If your Thulite project lists `vite` in `devDependencies` (for `vite preview --outDir public`), `cf init .` may detect Vite and default `notFoundHandling` to `"single-page-application"`. Update it to `"404-page"` for Hugo/Thulite static sites.
- Set `"type": "module"` in `package.json` to avoid Node.js module-type warnings when loading `cloudflare.config.ts`.
- `cloudflare.config.ts` controls runtime asset behavior rather than setting an `assets.directory` path — static files come from `cf init .` or passing `./public` to `cf deploy ./public`.
{{< /callout >}}

### Preview locally with `cf dev`

After running `npm run build` and `cf init .`, you can test your built site locally in the Workers runtime (including `404.html` routing):

```bash
cf dev
```

## Deploy with Git (Workers Builds)

Connect your repository to [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/) to build and deploy automatically on every push.

{{< steps >}}
{{< step >}}
Push your Thulite project to a [GitHub](https://github.com/) or [GitLab](https://about.gitlab.com/) repository.
{{< /step >}}
{{< step >}}
Log in to the [Cloudflare dashboard](https://dash.cloudflare.com/), go to **Workers & Pages**, and select **Create application**.
{{< /step >}}
{{< step >}}
Select **GitHub** or **GitLab**, authorize your Git account if prompted, and choose the repository to import.
{{< /step >}}
{{< step >}}
Configure your build settings:

- **Build command:** `npm run build`
- **Deploy command:** `npx cf deploy ./public` (or `npx cf deploy` if you committed configuration from `cf init .`)
- **Preview command** *(optional)*: `npx cf previews deploy ./public`

{{< /step >}}
{{< step >}}
Select **Save and Deploy**.
{{< /step >}}
{{< /steps >}}

Workers Builds creates production deployments from your production branch and [Preview URLs](https://developers.cloudflare.com/workers/previews/) for pull requests and non-production branches.

## Troubleshooting

The [Workers Builds build image](https://developers.cloudflare.com/workers/ci-cd/builds/build-image/) preinstalls Node.js and Hugo Extended. If a build fails due to a version mismatch, set `NODE_VERSION` or `HUGO_VERSION` under **Settings** > **Build** > **Build variables and secrets** in the Cloudflare dashboard (or add a `.nvmrc` / `.node-version` file) to match your local environment.

## Learn more

<!-- markdownlint-disable MD034 -->

{{< card-grid >}}
{{< link-card src="svgs/simple-icons/cloudflareworkers.svg" title="Cloudflare Workers Static Assets" description="Official Cloudflare guide for hosting static assets on Workers." href="https://developers.cloudflare.com/workers/static-assets/" target="_blank" >}}
{{< link-card src="svgs/simple-icons/cloudflare.svg" title="Cloudflare CLI (cf)" description="Configure, preview, and deploy Workers projects with the cf CLI." href="https://developers.cloudflare.com/cf/" target="_blank" >}}
{{< /card-grid >}}

<!-- markdownlint-enable MD034 -->
