---
name: folder-structure
description: Defines the preferred code folder structure
---

The following defines a typical code folder structure:

```
├── components/ (#1)
├── graphql/ (#2)
│   ├── mocks/
│   │   ├── fragments.ts
│   │   ├── mutations.ts
│   │   ├── queries.ts
│   │   └── subscriptions.ts
│   ├── fragments.graphql
│   ├── mutations.graphql
│   ├── queries.graphql
│   └── subscriptions.graphql
├── lib/ (#3)
├── pages/screens/ (#4)
├── utils/ (#5)
├── constants.ts (#6)
└── types.ts (#7)
```

In addition, each "section" of an application should be divided into "domains", typically characterised by product teams. Each will manage their own domain, but may utilise shared code from core or other domains.

```
└── domains/
    ├── domain1/
    │   └── [repeat above folder structure]
    ├── domain2/
    │   └── [repeat above folder structure]
    └── domain3/
        └── [repeat above folder structure]
```

This pattern lives in the root folder and is repeated throughout domains.

# Key

1. `components` - Small, self-contained components. Typically multiple will be used to build a page/screen
2. `graphql` - All GraphQL operations and their related mocks. Operations are grouped by type (fragments, mutations, queries, subscriptions), with matching mocks in `mocks`, one `.ts` file per type mirroring the same grouping
3. `lib` - Thin wrappers and configuration around third-party libraries, so external dependencies are used consistently and can be swapped in one place
4. `pages/screens` - Top-level views, one per route. Composed from `components` and kept free of detailed logic. Use `pages` for web and `screens` for mobile
5. `utils` - Pure, reusable helper functions with no UI or application state
6. `constants.ts` - Static values shared within this domain (or the root, when at the top level)
7. `types.ts` - Shared types and interfaces for this domain (or the root, when at the top level)
