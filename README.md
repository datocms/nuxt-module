<!--datocms-autoinclude-header start-->

<a href="https://www.datocms.com/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://www.datocms.com/brand/datocms-wordmark-white.svg"><img src="https://www.datocms.com/brand/datocms-wordmark-dark.svg" height="40" alt="DatoCMS"></picture></a>

[Visit the DatoCMS homepage](https://www.datocms.com) or see [What is DatoCMS?](#what-is-datocms)

---

<!--datocms-autoinclude-header end-->

# DatoCMS Nuxt Module

[![npm version][npm-version-src]][npm-version-href]
[![npm downloads][npm-downloads-src]][npm-downloads-href]
[![License][license-src]][license-href]

[npm-version-src]: https://img.shields.io/npm/v/@datocms/nuxt-module/latest.svg
[npm-version-href]: https://npmjs.com/package/@datocms/nuxt-module

[npm-downloads-src]: https://img.shields.io/npm/dt/@datocms/nuxt-module.svg
[npm-downloads-href]: https://npmjs.com/package/@datocms/nuxt-module

[license-src]: https://img.shields.io/npm/l/@datocms/nuxt-module.svg
[license-href]: https://npmjs.com/package/@datocms/nuxt-module

> A Nuxt.js module that helps you to work faster with [DatoCMS](https://www.datocms.com/) with Nuxt.

## Features

This module makes components and composables from [vue-datocms](https://github.com/datocms/vue-datocms) easily available in Nuxt.

This module takes care of authentication for you: once the module is installed and properly configured, you're free to use components and composables without worrying about the token. Refer to `vue-datocms` documentation for usage.

[Components](https://vuejs.org/guide/essentials/component-basics.html):

- [`<DatocmsImage />`](https://github.com/datocms/vue-datocms/tree/master/src/components/Image)
- [`<DatocmsStructuredText />`](https://github.com/datocms/vue-datocms/tree/master/src/components/StructuredText)

[Composables](https://vuejs.org/guide/reusability/composables.html):

- [`useQuerySubscription`](https://github.com/datocms/vue-datocms/tree/master/src/composables/useQuerySubscription)
- [`useSiteSearch`](https://github.com/datocms/vue-datocms/tree/master/src/composables/useSiteSearch)

## Setup

1. Add `@datocms/nuxt-module` dependency to your project

```bash
npm install @datocms/nuxt-module # or yarn add @datocms/nuxt-module
```

2. Add `@datocms/nuxt-module` to the `modules` section of `nuxt.config.js`

```js
export default {
  modules: [
    // Simple usage
    '@datocms/nuxt-module',

    // With options
    ['@datocms/nuxt-module', { /* module options */ }]
  ]
}
```

### Using top level options

```js
export default {
  modules: [
    '@datocms/nuxt-module'
  ],
  /* DatoCMS module options */
  datocms: {
    /* The token is mandatory: you find the token in the settings of your DatoCMS project */
    token: 'YOUR TOKEN',
  }
}
```

## Options

### token

- Type: `String`
- Default: `process.env.NUXT_ENV_DATOCMS_API_TOKEN`

The token is exposed as `runtimeConfig.public.datocms.token`, so it can also be provided (or overridden) at runtime through the `NUXT_PUBLIC_DATOCMS_TOKEN` environment variable. If no token is available at build time the module logs a warning instead of failing the build.

### environment

- Type: `String`
- Default: `process.env.NUXT_ENV_DATOCMS_ENVIRONMENT`

### endpoint

- Type: `String`
- Default: `https://graphql.datocms.com`

## Development

Requires Node.js 22.19+ (or 24.11+).

- Copy `playground/.env.example` to `playground/.env` and set `NUXT_PUBLIC_DATOCMS_TOKEN` to a read-only API token of your DatoCMS project.
- Run `npm run dev:prepare` to generate type stubs.
- Use `npm run dev` to start [playground](./playground) in development mode.
- Use `npm run build` to build the playground for production.

### Deploying the playground to Vercel

The repository is ready to be deployed to Vercel as-is: import it with the repository root as the project root and Vercel will run `npm run build` (see [`vercel.json`](./vercel.json)). Nitro detects the Vercel environment and emits the [Build Output](https://vercel.com/docs/build-output-api) bundle in `.vercel/output` at the repository root.

Set `NUXT_PUBLIC_DATOCMS_TOKEN` in the Vercel project's environment variables; no token is committed to the repository.

## License

[MIT License](./LICENSE)

Copyright (c) - DatoCMS



<!--datocms-autoinclude-footer start-->

---

# What is DatoCMS?

<a href="https://www.datocms.com/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://www.datocms.com/brand/datocms-wordmark-white.svg"><img src="https://www.datocms.com/brand/datocms-wordmark-dark.svg" height="40" alt="DatoCMS"></picture></a>

[DatoCMS](https://www.datocms.com/) is a headless CMS for the modern web. Trusted by 25,000+ businesses, agencies, and individuals, it gives your team one place to manage content and ship it to any website, app, or device via API.

**New here?** [Get started](https://dashboard.datocms.com/signup) and read the [documentation](https://www.datocms.com/docs). Stuck? Ask the [community](https://community.datocms.com/). To see what’s new, read the [product updates](https://www.datocms.com/product-updates).

**Building with AI:** [agent skills](https://www.datocms.com/docs/agent-skills) turn coding assistants (Claude Code, Cursor) into expert DatoCMS developers, with full read and write access through the CLI. No local terminal? Use the [MCP server](https://www.datocms.com/docs/mcp-server).

**Talking to DatoCMS from code:**
- [Content Delivery API](https://www.datocms.com/docs/content-delivery-api) (CDA): the fast, read-only GraphQL API that your website or app uses to fetch published content.
- [Content Management API](https://www.datocms.com/docs/content-management-api) (CMA): the REST API that creates and updates content, models, and project settings, for scripts, migrations, and integrations.
- [CLI](https://www.datocms.com/docs/cli): the terminal tool for schema migrations, and for imports from Contentful and WordPress.

**Framework guides:** recipes that go from start to end for fetching content, rendering Structured Text, optimizing images and video, handling SEO, and setting up live preview with visual editing in [Next.js](https://www.datocms.com/docs/next-js), [Nuxt](https://www.datocms.com/docs/nuxt), [Svelte](https://www.datocms.com/docs/svelte), and [Astro](https://www.datocms.com/docs/astro).

**Want a head start?** Browse our [starter projects](https://www.datocms.com/starters): sites that are ready to deploy, for the popular frameworks.


<!--datocms-autoinclude-footer end-->
