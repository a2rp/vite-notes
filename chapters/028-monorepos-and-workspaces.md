# 28. Monorepos and Workspaces

## Goals
- Understand how a Vite app fits into a workspace repository.
- Work with linked local packages and shared dependencies.
- Diagnose symlink and dependency optimization issues.
- Keep package boundaries and CI commands clear.

## 1. What is a monorepo?

A monorepo stores multiple related packages in one version-controlled repository. A workspace package manager can install dependencies once and link local packages together.

Example:

~~~text
repo/
├── package.json
├── apps/
│   └── web/
└── packages/
    ├── ui/
    └── shared/
~~~

The Vite app might import a component from packages/ui. The workspace package should have clear package metadata and exports just like a published package.

## 2. Linked dependencies

Vite detects linked dependencies in many common workspace setups and treats them as source code. This supports fast iteration but means the package may need to expose valid ESM. If not, the dependency optimization guide describes when optimizeDeps.include is appropriate.

When a workspace package changes, HMR may work if its source and exports are configured correctly. Some changes require restarting Vite or forcing dependency optimization.

## 3. Root boundaries

The Vite project root, workspace root, and package manager root may differ. Understand which directory each command uses. Config paths, environment files, and output directories should be explicit enough that a developer running from the repository root gets predictable behavior.

Vite may restrict filesystem serving outside the project root for safety. When a monorepo needs a shared package outside the app directory, use the documented server filesystem options rather than weakening all restrictions.

## 4. Shared dependencies

If two packages use the same framework, ensure they resolve a compatible single runtime when required. Duplicate UI runtimes can cause hooks or context errors. Vite's resolve dedupe option can help in specific setups, but first inspect package manager dependency output and package exports.

Avoid sharing source through fragile relative paths across packages. Prefer workspace package names and documented exports so package boundaries remain visible.

## 5. CI and affected packages

A monorepo CI pipeline can run checks for all packages or only packages affected by a change. Whichever approach is chosen, verify that the web app build includes the linked package and that the workspace lockfile is committed.

## Exercises

### Exercise 1: Workspace purpose
What does a package manager workspace provide?

**Answer:** A way to manage related packages together and link local packages during development.

### Exercise 2: Linked package format
Why might a linked dependency need valid ESM for Vite's default handling?

**Answer:** Vite may treat it as source rather than pre-bundling it; its module format needs to work in the browser-oriented dev pipeline.

### Exercise 3: Duplicate runtime
What might cause a framework hook error only when importing a local shared UI package?

**Answer:** The app and package may resolve separate copies of the framework runtime or have incompatible versions.

## Challenges

### Challenge 1: Create a workspace library
Create a small workspace package and import its public export from a Vite app.

**Sample completion:** The package is declared in the workspace, exports a public entry, and the app builds without a cross-package private file path.

### Challenge 2: Diagnose a linked dependency
A linked package works after force optimization but fails on normal startup. Inspect its module format, exports, package dependencies, and Vite warning before changing config.

**Sample answer:** Identify whether the package is ESM, CommonJS, or mixed; use documented dependency optimization settings only if that format requires it.

## Key takeaways
- Monorepos have several roots: repository, workspace, and Vite app.
- Linked dependencies need intentional exports and module formats.
- Use package boundaries instead of fragile deep relative imports.
- Dedupe only after diagnosing duplicate framework resolution.
- Test workspace builds in CI from the same root developers use.

## References
- [Vite: Dependency Pre-Bundling - Monorepos](https://vite.dev/guide/dep-pre-bundling#monorepos-and-linked-dependencies)
- [Vite: Server fs Options](https://vite.dev/config/server-options#server-fs-allow)
- [npm: Workspaces](https://docs.npmjs.com/cli/using-npm/workspaces)
- [pnpm: Workspaces](https://pnpm.io/workspaces)
