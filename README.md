<div align="center">

# 📏 Cursor Rules Collection

### Production-Ready Rules for Every Tech Stack

**44+ Rules · 6 Categories · Copy & Paste Ready**

The most comprehensive, community-driven collection of `.cursorrules` and `.mdc` files
for [Cursor IDE](https://cursor.sh) — the AI-first code editor.

---

[![Stars](https://img.shields.io/github/stars/hoangatg/cursor-rules-collection?style=for-the-badge&logo=github&color=yellow)](https://github.com/hoangatg/cursor-rules-collection/stargazers)
[![Forks](https://img.shields.io/github/forks/hoangatg/cursor-rules-collection?style=for-the-badge&logo=github&color=blue)](https://github.com/hoangatg/cursor-rules-collection/network)
[![Issues](https://img.shields.io/github/issues/hoangatg/cursor-rules-collection?style=for-the-badge&logo=github&color=green)](https://github.com/hoangatg/cursor-rules-collection/issues)
[![Last Commit](https://img.shields.io/github/last-commit/hoangatg/cursor-rules-collection?style=for-the-badge&logo=github&color=purple)](https://github.com/hoangatg/cursor-rules-collection/commits)

[**Quick Start**](#-quick-start) · [**Browse Rules**](#-browse-rules) · [**Contributing**](#-contributing) · [**FAQ**](#-faq)

</div>

---

## ⚡ Why This Collection?

Most AI coding assistants give **generic** responses. With the right `.cursorrules`, Cursor becomes a **domain expert** that understands your stack's conventions, best practices, and patterns.

| Without Rules | With Rules |
|:---:|:---:|
| Generic code suggestions | Stack-specific patterns |
| Ignores project conventions | Follows your architecture |
| Basic error handling | Production-ready resilience |
| Default styling | Design system aware |

> 💡 **Think of rules as "system prompts" for your coding assistant** — they tell Cursor exactly how to write code for YOUR project.

---

## 🚀 Quick Start

### Method 1: Copy a Single Rule (Fastest)

1. Browse the [rules directory](#-browse-rules) below
2. Click on the rule you need
3. Copy the contents into your project's `.cursorrules` file or `.cursor/rules/` directory

### Method 2: Clone the Collection

```bash
# Clone the full collection
git clone https://github.com/hoangatg/cursor-rules-collection.git

# Copy specific rules to your project
cp cursor-rules-collection/rules/frontend/react.mdc your-project/.cursor/rules/
```

### Method 3: Cherry-Pick with npx (Coming Soon)

```bash
# Interactive picker — select the rules you need
npx cursor-rules-collection init
```

### Where to Place Rules

```
your-project/
├── .cursorrules          ← Single rule file (simple)
└── .cursor/
    └── rules/            ← Multiple rule files (recommended)
        ├── react.mdc
        ├── typescript.mdc
        └── tailwindcss.mdc
```

> 📝 **Tip**: Use `.cursor/rules/` directory for multiple rules. Cursor loads all `.mdc` files automatically.

---

## 📚 Browse Rules

### 🎨 Frontend (12 rules)

| Rule | Tech | Description |
|------|------|-------------|
| [react.mdc](rules/frontend/react.mdc) | React 19 | Hooks, Server Components, performance patterns |
| [nextjs.mdc](rules/frontend/nextjs.mdc) | Next.js 15 | App Router, Server Actions, streaming, caching |
| [vue.mdc](rules/frontend/vue.mdc) | Vue 3 | Composition API, composables, Pinia |
| [angular.mdc](rules/frontend/angular.mdc) | Angular 18 | Signals, standalone components, modern control flow |
| [svelte.mdc](rules/frontend/svelte.mdc) | Svelte 5 | Runes, reactivity, SvelteKit |
| [astro.mdc](rules/frontend/astro.mdc) | Astro 4 | Islands, content collections, hybrid rendering |
| [typescript.mdc](rules/frontend/typescript.mdc) | TypeScript 5 | Advanced types, generics, strict mode |
| [javascript.mdc](rules/frontend/javascript.mdc) | JavaScript ES2024 | Modern syntax, async patterns, modules |
| [tailwindcss.mdc](rules/frontend/tailwindcss.mdc) | Tailwind CSS v4 | Utility classes, design tokens, custom plugins |
| [css-modules.mdc](rules/frontend/css-modules.mdc) | CSS Modules | Scoped styles, naming conventions, theming |
| [htmx.mdc](rules/frontend/htmx.mdc) | HTMX | Hypermedia, progressive enhancement |
| [shadcn-ui.mdc](rules/frontend/shadcn-ui.mdc) | shadcn/ui | Accessible components, Radix primitives |

### ⚙️ Backend (10 rules)

| Rule | Tech | Description |
|------|------|-------------|
| [nodejs.mdc](rules/backend/nodejs.mdc) | Node.js 22 | Async patterns, error handling, streams |
| [express.mdc](rules/backend/express.mdc) | Express.js | Middleware, routing, error handling |
| [fastapi.mdc](rules/backend/fastapi.mdc) | FastAPI | Async, Pydantic v2, dependency injection |
| [django.mdc](rules/backend/django.mdc) | Django 5 | ORM, views, REST framework, security |
| [golang.mdc](rules/backend/golang.mdc) | Go 1.22 | Concurrency, error handling, project structure |
| [rust.mdc](rules/backend/rust.mdc) | Rust 1.75 | Ownership, async, axum, error handling |
| [java-spring.mdc](rules/backend/java-spring.mdc) | Spring Boot 3 | JPA, Security, reactive, microservices |
| [php-laravel.mdc](rules/backend/php-laravel.mdc) | Laravel 11 | Eloquent, Blade, Livewire, API Resources |
| [graphql.mdc](rules/backend/graphql.mdc) | GraphQL | Schema design, resolvers, federation |
| [trpc.mdc](rules/backend/trpc.mdc) | tRPC v11 | Type-safe APIs, React Query integration |

### 📱 Mobile (2 rules)

| Rule | Tech | Description |
|------|------|-------------|
| [react-native.mdc](rules/mobile/react-native.mdc) | React Native | Navigation, native modules, Expo |
| [flutter.mdc](rules/mobile/flutter.mdc) | Flutter 3 | Widgets, state management, platform channels |

### 🗄️ Data & Infrastructure (8 rules)

| Rule | Tech | Description |
|------|------|-------------|
| [prisma.mdc](rules/data-infra/prisma.mdc) | Prisma ORM | Schema, migrations, relations, transactions |
| [drizzle.mdc](rules/data-infra/drizzle.mdc) | Drizzle ORM | Type-safe SQL, schema, relational queries |
| [supabase.mdc](rules/data-infra/supabase.mdc) | Supabase | Auth, Realtime, Edge Functions, RLS |
| [mongodb.mdc](rules/data-infra/mongodb.mdc) | MongoDB | Aggregation, indexes, Mongoose patterns |
| [docker.mdc](rules/data-infra/docker.mdc) | Docker | Multi-stage builds, Compose, security |
| [kubernetes.mdc](rules/data-infra/kubernetes.mdc) | Kubernetes | Deployments, services, Helm charts |
| [terraform.mdc](rules/data-infra/terraform.mdc) | Terraform | Modules, state, multi-environment |
| [aws.mdc](rules/data-infra/aws.mdc) | AWS | Lambda, S3, DynamoDB, CDK patterns |

### 🤖 AI & Specialized (8 rules)

| Rule | Tech | Description |
|------|------|-------------|
| [ai-coding.mdc](rules/ai-specialized/ai-coding.mdc) | AI Coding | Meta-rules for AI-assisted development |
| [langchain.mdc](rules/ai-specialized/langchain.mdc) | LangChain | Chains, agents, RAG, memory |
| [openai-sdk.mdc](rules/ai-specialized/openai-sdk.mdc) | OpenAI SDK | Chat, streaming, function calling, vision |
| [testing-jest.mdc](rules/ai-specialized/testing-jest.mdc) | Jest | Unit tests, mocking, snapshots, coverage |
| [testing-playwright.mdc](rules/ai-specialized/testing-playwright.mdc) | Playwright | E2E testing, page objects, assertions |
| [security.mdc](rules/ai-specialized/security.mdc) | Security | OWASP Top 10, input validation, auth |
| [performance.mdc](rules/ai-specialized/performance.mdc) | Performance | Core Web Vitals, profiling, optimization |
| [accessibility.mdc](rules/ai-specialized/accessibility.mdc) | Accessibility | WCAG 2.2, ARIA, keyboard navigation |

### 🏗️ Full-Stack Templates (6 rules)

| Rule | Tech | Description |
|------|------|-------------|
| [t3-stack.mdc](rules/fullstack-templates/t3-stack.mdc) | T3 Stack | Next.js + tRPC + Prisma + Tailwind + Auth |
| [mern-stack.mdc](rules/fullstack-templates/mern-stack.mdc) | MERN | MongoDB + Express + React + Node.js |
| [nextjs-fullstack.mdc](rules/fullstack-templates/nextjs-fullstack.mdc) | Next.js Full | App Router + Server Actions + DB |
| [saas-starter.mdc](rules/fullstack-templates/saas-starter.mdc) | SaaS | Auth, billing, dashboard, multitenancy |
| [landing-page.mdc](rules/fullstack-templates/landing-page.mdc) | Landing Page | Hero, features, pricing, CTA, SEO |
| [chrome-extension.mdc](rules/fullstack-templates/chrome-extension.mdc) | Chrome Ext | Manifest V3, content scripts, popup |

---

## 🧩 Stack Combinations

Combine multiple rules for your specific stack:

```bash
# Next.js Full-Stack
cp rules/frontend/react.mdc rules/frontend/nextjs.mdc rules/frontend/typescript.mdc rules/frontend/tailwindcss.mdc .cursor/rules/

# Python API
cp rules/backend/fastapi.mdc rules/ai-specialized/security.mdc rules/data-infra/docker.mdc .cursor/rules/

# Mobile App
cp rules/mobile/react-native.mdc rules/frontend/typescript.mdc rules/ai-specialized/testing-jest.mdc .cursor/rules/
```

### Popular Combos

| Stack | Rules to Combine |
|-------|------------------|
| **Next.js + Supabase** | `nextjs` + `typescript` + `tailwindcss` + `supabase` |
| **T3 Stack** | `t3-stack` + `typescript` + `prisma` + `trpc` |
| **Python ML API** | `fastapi` + `langchain` + `docker` |
| **Vue Enterprise** | `vue` + `typescript` + `testing-playwright` + `security` |
| **Mobile** | `react-native` + `typescript` + `testing-jest` |

---

## 📖 Rule Format

Each rule follows a consistent `.mdc` format:

```markdown
---
description: When to apply this rule
globs: **/*.tsx, **/*.ts
alwaysApply: false
---

# [Technology] Rules

## Architecture
- [Key architectural decisions]

## Code Style
- [Naming, formatting, patterns]

## Best Practices
- [DO this, DON'T do that]

## Common Patterns
- [Code examples and templates]
```

### Fields Explained

| Field | Description |
|-------|-------------|
| `description` | When Cursor should activate this rule |
| `globs` | File patterns this rule applies to |
| `alwaysApply` | If `true`, always active (use sparingly) |

---

## 🤝 Contributing

We welcome contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

### Quick Contribution Guide

1. **Fork** this repository
2. Create a new `.mdc` file in the appropriate category folder
3. Follow the [rule format](#-rule-format) above
4. Submit a **Pull Request**

### What Makes a Great Rule?

- ✅ Specific to a technology/framework
- ✅ Includes real-world best practices
- ✅ Has clear DO/DON'T examples
- ✅ Uses the latest stable version
- ❌ Too generic ("write clean code")
- ❌ Contradicts official documentation

---

## ❓ FAQ

<details>
<summary><b>What's the difference between .cursorrules and .mdc files?</b></summary>

`.cursorrules` is the legacy single-file format. `.mdc` (Markdown Cursor) is the newer format used in `.cursor/rules/` directory, allowing multiple rules per project.

</details>

<details>
<summary><b>Do these rules work with other AI editors?</b></summary>

These rules are optimized for Cursor but the principles apply to any AI coding assistant. The `.mdc` format is Cursor-specific, but the content can be adapted for Claude, Copilot, etc.

</details>

<details>
<summary><b>Can I use multiple rules at once?</b></summary>

Yes! Place multiple `.mdc` files in `.cursor/rules/` and Cursor will load all of them. Use the `globs` field to scope rules to specific file types.

</details>

<details>
<summary><b>How do I customize a rule?</b></summary>

Copy the rule to your project and modify it. These are starting points — tailor them to your team's conventions.

</details>

<details>
<summary><b>Are these rules kept up to date?</b></summary>

Yes! We regularly update rules to match the latest framework versions and best practices. Check the commit history for updates.

</details>

---

## 🌟 Related Projects

| Project | Description |
|---------|-------------|
| [AI Agent Toolkit](https://github.com/hoangatg/ai-agent-toolkit) | 43 Agents · 95 Skills · 37 Workflows for AI coding assistants |

---

<div align="center">

### ☕ Support This Project

If these rules save you time, consider supporting the collection!

[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20Me-F16061?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/hoangatg)

---

### ⭐ Star this repo if it helps your workflow!

**Every star helps developers discover better AI coding rules.**

---

**Built with ❤️ for the Cursor community**

[Report Bug](https://github.com/hoangatg/cursor-rules-collection/issues) · [Request Rule](https://github.com/hoangatg/cursor-rules-collection/issues) · [Discussions](https://github.com/hoangatg/cursor-rules-collection/discussions)

</div>
