# Vue 3 Project Template — Structure + ESLint/Prettier (MD)

This file contains the full recommended folder structure, configs, and useful snippets for a Vue 3 + TypeScript + Pinia + Vue Router setup with ESLint (official Vue/TS preset) and Prettier. Copy-paste sections into your repo, or use the tree as a guide.

---

## 0) Install Tooling

```bash
pnpm add -D eslint eslint-plugin-vue @typescript-eslint/parser @typescript-eslint/eslint-plugin \
  @vue/eslint-config-typescript @vue/eslint-config-prettier prettier eslint-plugin-import \
  eslint-plugin-unused-imports
```

---

## 1) Project Structure

```
src/
  app/
    main.ts
    providers/
    config/
  ui/
    layout/
      AppLayout.vue
      AuthLayout.vue
      HeaderBar.vue
      SidebarNav.vue
      FooterBar.vue
    components/
      Button.vue
      Input.vue
      Modal.vue
      Table/
        Table.vue
        TableRow.vue
    modals/
      ConfirmDialog.vue
      EditItemModal.vue
    pages/
      home/
        HomePage.vue
        components/
          StatsCard.vue
          RecentActivity.vue
      parcels/
        ParcelsPage.vue
        components/
          ParcelFilters.vue
          ParcelList.vue
          ParcelRow.vue
      auth/
        SignInPage.vue
        components/
          SignInForm.vue
    styles/
      index.css
  router/
    index.ts
    routes.ts
  store/
    session.store.ts
    settings.store.ts
  composables/
    useDebounce.ts
    usePagination.ts
    useAuthGuard.ts
    usePersistState.ts
    index.ts
  directives/
    v-focus.ts
    v-intersect.ts
    index.ts
  api/
    http.ts
    auth.api.ts
    parcel.api.ts
    types.ts
  utils/
    money.ts
    date.ts
    validators.ts
  types/
    globals.ts
    entities.ts
    index.d.ts
  assets/
```

---

## 2) package.json — Scripts & Prettier

Add/merge these into your `package.json`.

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "lint": "eslint . --ext .ts,.vue",
    "lint:fix": "eslint . --ext .ts,.vue --fix",
    "format": "prettier --write ."
  },
  "prettier": {
    "semi": true,
    "singleQuote": true,
    "printWidth": 100,
    "tabWidth": 2,
    "trailingComma": "all",
    "arrowParens": "always",
    "endOfLine": "lf",
    "vueIndentScriptAndStyle": true
  }
}
```

### Optional: pre-commit autofix

```bash
pnpm add -D simple-git-hooks lint-staged
```

```json
{
  "scripts": {
    "prepare": "simple-git-hooks"
  },
  "simple-git-hooks": {
    "pre-commit": "pnpm lint-staged"
  },
  "lint-staged": {
    "*.{ts,vue,js,json,css,md}": [
      "eslint --fix",
      "prettier --write"
    ]
  }
}
```

---

## 3) ESLint Config

Create `.eslintrc.cjs`:

```js
/* eslint-env node */
module.exports = {
  root: true,
  env: { browser: true, es2022: true, node: true },
  parser: 'vue-eslint-parser',
  parserOptions: {
    parser: '@typescript-eslint/parser',
    ecmaVersion: 'latest',
    sourceType: 'module',
    extraFileExtensions: ['.vue'],
  },
  extends: [
    'plugin:vue/vue3-recommended',
    'plugin:@typescript-eslint/recommended',
    'plugin:import/recommended',
    'plugin:import/typescript',
    '@vue/eslint-config-typescript/recommended',
    '@vue/eslint-config-prettier', // let Prettier handle formatting rules
  ],
  plugins: ['unused-imports'],
  rules: {
    // Vue
    'vue/multi-word-component-names': 'off',
    'vue/no-mutating-props': 'warn',

    // TypeScript
    '@typescript-eslint/consistent-type-imports': ['warn', { prefer: 'type-imports' }],
    '@typescript-eslint/no-unused-vars': 'off', // handled by unused-imports
    'unused-imports/no-unused-imports': 'warn',
    'unused-imports/no-unused-vars': [
      'warn',
      { argsIgnorePattern: '^_', varsIgnorePattern: '^_' },
    ],

    // Imports
    'import/order': [
      'warn',
      {
        'newlines-between': 'always',
        alphabetize: { order: 'asc', caseInsensitive: true },
        groups: ['builtin', 'external', 'internal', 'parent', 'sibling', 'index'],
        pathGroups: [{ pattern: '@/**', group: 'internal', position: 'before' }],
        pathGroupsExcludedImportTypes: ['builtin'],
      },
    ],
  },
  settings: {
    'import/resolver': { typescript: true },
  },
  overrides: [
    { files: ['*.vue'], rules: { 'import/no-default-export': 'off' } }
  ],
}
```

`.prettierignore`:

```
dist
node_modules
coverage
```

If needed for type resolution: `tsconfig.eslint.json`

```json
{
  "extends": "./tsconfig.json",
  "include": ["src/**/*.ts", "src/**/*.tsx", "src/**/*.vue"]
}
```

---

## 4) TS & Vite Aliases

`tsconfig.json` — add paths:

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"],
      "@composables/*": ["src/composables/*"],
      "@directives/*": ["src/directives/*"],
      "@types/*": ["src/types/*"]
    }
  }
}
```

`vite.config.ts`:

```ts
import { defineConfig } from 'vite';
import vue from '@vitejs/plugin-vue';
import { fileURLToPath, URL } from 'node:url';

export default defineConfig({
  plugins: [vue()],
  resolve: {
    alias: {
      '@': fileURLToPath(new URL('./src', import.meta.url)),
      '@composables': fileURLToPath(new URL('./src/composables', import.meta.url)),
      '@directives': fileURLToPath(new URL('./src/directives', import.meta.url)),
      '@types': fileURLToPath(new URL('./src/types', import.meta.url))
    }
  }
});
```

---

## 5) Router

`src/router/routes.ts`:

```ts
import type { RouteRecordRaw } from 'vue-router';

export const routes: RouteRecordRaw[] = [
  {
    path: '/',
    component: () => import('@/ui/layout/AppLayout.vue'),
    children: [
      { path: '', name: 'home', component: () => import('@/ui/pages/home/HomePage.vue') },
      { path: 'parcels', name: 'parcels', component: () => import('@/ui/pages/parcels/ParcelsPage.vue') }
    ]
  },
  {
    path: '/auth',
    component: () => import('@/ui/layout/AuthLayout.vue'),
    children: [
      { path: 'sign-in', name: 'sign-in', component: () => import('@/ui/pages/auth/SignInPage.vue') }
    ]
  }
];
```

`src/router/index.ts`:

```ts
import { createRouter, createWebHistory } from 'vue-router';
import { routes } from './routes';

export const router = createRouter({
  history: createWebHistory(),
  routes
});
```

---

## 6) App Entry

`src/app/main.ts`:

```ts
import { createApp } from 'vue';
import { createPinia } from 'pinia';
import { router } from '@/router';
import AppLayout from '@/ui/layout/AppLayout.vue';
import { installDirectives } from '@directives';
import '@/ui/styles/index.css';

const app = createApp(AppLayout);
app.use(createPinia());
app.use(router);
installDirectives(app);
app.mount('#app');
```

---

## 7) Directives

`src/directives/index.ts`:

```ts
import type { App, Directive } from 'vue';
import vFocus from './v-focus';
import vIntersect from './v-intersect';

const directives: Record<string, Directive> = {
  focus: vFocus,
  intersect: vIntersect,
};

export function installDirectives(app: App) {
  Object.entries(directives).forEach(([name, dir]) => app.directive(name, dir));
}
```

`src/directives/v-focus.ts`:

```ts
import type { Directive } from 'vue';
const vFocus: Directive<HTMLElement> = {
  mounted(el) { el.focus(); }
};
export default vFocus;
```

`src/directives/v-intersect.ts`:

```ts
import type { Directive } from 'vue';

const vIntersect: Directive<HTMLElement, (isVisible: boolean) => void> = {
  mounted(el, binding) {
    const cb = binding.value;
    const io = new IntersectionObserver(([entry]) => cb?.(entry.isIntersecting));
    (el as any).__io = io;
    io.observe(el);
  },
  unmounted(el) {
    (el as any).__io?.disconnect();
  }
};
export default vIntersect;
```

---

## 8) Base Modal & Example Confirm Dialog

`src/ui/components/Modal.vue`:

```vue
<script setup lang="ts">
const props = withDefaults(defineProps<{ open: boolean }>(), { open: false });
const emit = defineEmits<{ (e: 'close'): void }>();
</script>

<template>
  <teleport to="body">
    <div v-if="props.open" class="fixed inset-0 z-50 grid place-items-center">
      <div class="fixed inset-0 bg-black/40" @click="emit('close')" />
      <div class="relative z-10 w-full max-w-lg rounded-xl bg-white p-4 shadow-xl">
        <slot />
      </div>
    </div>
  </teleport>
</template>
```

`src/ui/modals/ConfirmDialog.vue`:

```vue
<script setup lang="ts">
import Modal from '@/ui/components/Modal.vue';

const props = withDefaults(defineProps<{
  open: boolean; title?: string; message?: string;
  confirmText?: string; cancelText?: string;
}>(), { title: 'Confirm', message: '', confirmText: 'OK', cancelText: 'Cancel' });

const emit = defineEmits<{ (e:'confirm'):void; (e:'cancel'):void; (e:'close'):void }>();

function onConfirm(){ emit('confirm'); emit('close'); }
function onCancel(){ emit('cancel'); emit('close'); }
</script>

<template>
  <Modal :open="open" @close="onCancel">
    <h3 class="text-lg font-medium mb-2">{{ title }}</h3>
    <p class="text-sm text-gray-600 mb-4">{{ message }}</p>
    <div class="flex justify-end gap-2">
      <button class="px-3 py-2 rounded-lg border" @click="onCancel">{{ cancelText }}</button>
      <button class="px-3 py-2 rounded-lg bg-black text-white" @click="onConfirm">{{ confirmText }}</button>
    </div>
  </Modal>
</template>
```

---

## 9) Example Composables

`src/composables/useDebounce.ts`:

```ts
import { ref, watchEffect } from 'vue';

export function useDebounce<T>(value: () => T, delay = 300) {
  const debounced = ref<T>(value());
  let t: ReturnType<typeof setTimeout>;
  watchEffect(() => {
    clearTimeout(t);
    const v = value();
    t = setTimeout(() => (debounced.value = v), delay);
  });
  return debounced;
}
```

`src/composables/usePersistState.ts`:

```ts
import { ref, watch } from 'vue';

export function usePersistState<T>(key: string, initial: T) {
  const s = ref<T>(initial);
  try {
    const raw = localStorage.getItem(key);
    if (raw != null) s.value = JSON.parse(raw);
  } catch {}
  watch(s, v => localStorage.setItem(key, JSON.stringify(v)), { deep: true });
  return s;
}
```

---

## 10) Example Page Using Local Components & a Modal

`src/ui/pages/parcels/ParcelsPage.vue`:

```vue
<script setup lang="ts">
import ParcelList from './components/ParcelList.vue';
import ConfirmDialog from '@/ui/modals/ConfirmDialog.vue';
import { ref } from 'vue';

const open = ref(false);
function handleDeleteAll(){ /* call api / clear list */ }
</script>

<template>
  <section>
    <div class="flex items-center justify-between mb-4">
      <h1 class="text-2xl font-semibold">Parcels</h1>
      <button class="px-3 py-2 rounded-lg border" @click="open = true">Delete all</button>
    </div>

    <ParcelList />

    <ConfirmDialog
      :open="open"
      title="Delete all parcels?"
      message="Это действие нельзя отменить."
      confirmText="Delete"
      cancelText="Cancel"
      @confirm="handleDeleteAll"
      @close="open = false"
    />
  </section>
</template>
```

---

## 11) VS Code Settings (optional)

`.vscode/settings.json`:

```json
{
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.formatOnSave": true,
  "eslint.validate": ["javascript", "javascriptreact", "typescript", "vue"],
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true,
    "source.organizeImports": true
  }
}
```

---

## 12) Tips

- Keep pages "thin": compose UI + call stores/composables; move heavy logic to `store/` or `composables/`.
- Page-specific components always live under `ui/pages/<page>/components/`.
- Reusable components go to `ui/components/` and `ui/modals/`.
- Heavier layout/blocks like headers/sidebars live in `ui/layout/`.

Happy shipping 🚀
