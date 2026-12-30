



















































































































# Lose_reactivity

<p>
  <a href="https://github.com/drylikov/Lose_reactivity/actions/workflows/ci.yml">
    <img src="https://github.com/drylikov/Lose_reactivity/actions/workflows/ci.yml/badge.svg?branch=drylikov" alt="CI" />
  </a>
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" />
  </a>
  <a href="https://nuxt.com/">
    <img src="https://img.shields.io/badge/Nuxt-3.10-00DC82.svg?logo=nuxt.js&logoColor=white" alt="Nuxt: 3.10" />
  </a>
  <a href="https://vuejs.org/">
    <img src="https://img.shields.io/badge/Vue-3.4-4FC08D.svg?logo=vue.js&logoColor=white" alt="Vue: 3.4" />
  </a>
</p>

Minimal Nuxt 3 + Vue 3 + TypeScript example showing how to avoid losing reactivity when passing props into composables such as `useSeoMeta` and `watch`.

## Example Overview

* **`pages/index.vue`**: Declares a reactive `ref` (`title`), updates it via `title.value`, passes it to `<AppTitle :title="title" />`, and binds it to an `<input v-model="title">` field.
* **`components/AppTitle.vue`**: Receives typed props via `defineProps<{ title: string }>()` and wraps `props.title` in a reactive getter (`() => props.title`) inside `useSeoMeta` so the page metadata stays in sync whenever the prop changes.

```ts
useSeoMeta({
  title: () => props.title,
})
```

## Getting Started

Install dependencies with `pnpm`:

```bash
pnpm install
```

Start the development server:

```bash
pnpm dev
```

Build for production:

```bash
pnpm build
```

Preview the production build locally:

```bash
pnpm preview
```

## License
  
[MIT](./LICENSE) © [Denis Rylikov](https://github.com/drylikov)
