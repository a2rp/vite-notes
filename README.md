# Vite Notes

A practical, beginner-friendly course for learning Vite from project setup through configuration, plugins, production builds, deployment, and advanced integrations. It focuses on understanding the workflow, not memorizing configuration values.

> **Progress:** 1 of 34 chapters completed. This course is being written one chapter at a time; completed chapters include explanations, examples, exercises, challenges, answers, and references.

## Who this is for

These notes are for learners who know basic HTML, CSS, and JavaScript and want to build or maintain modern frontend projects. You do not need prior Vite experience. Basic terminal use, ES module imports, and package-manager familiarity are useful; the setup chapters introduce the project workflow gradually.

## What you will learn

- Create and run Vite projects, understand the source tree, and use the CLI confidently.
- Work with HTML, JavaScript/TypeScript, CSS, assets, framework plugins, and environment variables.
- Configure the development server, module resolution, plugins, dependency optimization, and builds.
- Publish static sites and libraries, integrate with backends, and understand SSR workflows.
- Diagnose common issues, improve performance, and upgrade projects safely.

## How to study

1. Read the chapters in order the first time; later, use the contents list as a reference.
2. Type the examples into a small throwaway project instead of only reading them.
3. Attempt each exercise before opening its answer, then change one value and observe the result.
4. Use the official documentation for your installed Vite version when an option or default may have changed.
5. Keep secrets on a server. Any variable exposed to browser code must be treated as public.

## Prerequisites and setup

Install a supported Node.js version and a package manager, then create a project using the official Vite guide. A typical project provides scripts such as `dev`, `build`, and `preview`; inspect `package.json` because templates and scripts vary. Do not copy version-specific configuration blindly from an old tutorial.

```sh
npm create vite@latest
cd your-project
npm install
npm run dev
npm run build
npm run preview
```

## Course contents

| Chapter | Topic | Status |
| --- | --- | --- |
| [1. Vite Overview and Development Model](./chapters/001-vite-overview-and-development-model.md) | 1. Vite Overview and Development Model | Complete |
| [prerequisites and project setup](./chapters/002-prerequisites-and-project-setup.md) | prerequisites and project setup | Planned |
| [project structure and html entry](./chapters/003-project-structure-and-html-entry.md) | project structure and html entry | Planned |
| [cli commands and npm scripts](./chapters/004-cli-commands-and-npm-scripts.md) | cli commands and npm scripts | Planned |
| [development server and hot module replacement](./chapters/005-development-server-and-hot-module-replacement.md) | development server and hot module replacement | Planned |
| [javascript modules and typescript](./chapters/006-javascript-modules-and-typescript.md) | javascript modules and typescript | Planned |
| [css imports and preprocessors](./chapters/007-css-imports-and-preprocessors.md) | css imports and preprocessors | Planned |
| [static assets and public directory](./chapters/008-static-assets-and-public-directory.md) | static assets and public directory | Planned |
| [frameworks jsx and official plugins](./chapters/009-frameworks-jsx-and-official-plugins.md) | frameworks jsx and official plugins | Planned |
| [dependencies and package managers](./chapters/010-dependencies-and-package-managers.md) | dependencies and package managers | Planned |
| [vite configuration fundamentals](./chapters/011-vite-configuration-fundamentals.md) | vite configuration fundamentals | Planned |
| [modes environment variables and secrets](./chapters/012-modes-environment-variables-and-secrets.md) | modes environment variables and secrets | Planned |
| [path aliases and module resolution](./chapters/013-path-aliases-and-module-resolution.md) | path aliases and module resolution | Planned |
| [server options proxy and https](./chapters/014-server-options-proxy-and-https.md) | server options proxy and https | Planned |
| [multi page applications](./chapters/015-multi-page-applications.md) | multi page applications | Planned |
| [plugin system and plugin authoring](./chapters/016-plugin-system-and-plugin-authoring.md) | plugin system and plugin authoring | Planned |
| [dependency optimization and caching](./chapters/017-dependency-optimization-and-caching.md) | dependency optimization and caching | Planned |
| [production build and output options](./chapters/018-production-build-and-output-options.md) | production build and output options | Planned |
| [assets code splitting and preloading](./chapters/019-assets-code-splitting-and-preloading.md) | assets code splitting and preloading | Planned |
| [library mode and publishing packages](./chapters/020-library-mode-and-publishing-packages.md) | library mode and publishing packages | Planned |
| [web workers and worker builds](./chapters/021-web-workers-and-worker-builds.md) | web workers and worker builds | Planned |
| [server side rendering fundamentals](./chapters/022-server-side-rendering-fundamentals.md) | server side rendering fundamentals | Planned |
| [backend integration and build manifest](./chapters/023-backend-integration-and-build-manifest.md) | backend integration and build manifest | Planned |
| [previewing and deploying vite apps](./chapters/024-previewing-and-deploying-vite-apps.md) | previewing and deploying vite apps | Planned |
| [base paths and static hosting](./chapters/025-base-paths-and-static-hosting.md) | base paths and static hosting | Planned |
| [performance and build optimization](./chapters/026-performance-and-build-optimization.md) | performance and build optimization | Planned |
| [testing and tooling integration](./chapters/027-testing-and-tooling-integration.md) | testing and tooling integration | Planned |
| [monorepos and workspaces](./chapters/028-monorepos-and-workspaces.md) | monorepos and workspaces | Planned |
| [accessibility security and content security policy](./chapters/029-accessibility-security-and-content-security-policy.md) | accessibility security and content security policy | Planned |
| [debugging and common troubleshooting](./chapters/030-debugging-and-common-troubleshooting.md) | debugging and common troubleshooting | Planned |
| [migration and upgrade guidance](./chapters/031-migration-and-upgrade-guidance.md) | migration and upgrade guidance | Planned |
| [javascript api and programmatic usage](./chapters/032-javascript-api-and-programmatic-usage.md) | javascript api and programmatic usage | Planned |
| [advanced recipes and capstone project](./chapters/033-advanced-recipes-and-capstone-project.md) | advanced recipes and capstone project | Planned |
| [glossary and reference checklists](./chapters/034-glossary-and-reference-checklists.md) | glossary and reference checklists | Planned |

## Version awareness

Vite evolves, and plugin compatibility or defaults can change between major versions. Examples teach concepts; confirm exact options against the docs for the version in `package.json`. The course will call out version-sensitive behavior where it matters.

## References

- [Official Vite Guide](https://vite.dev/guide/)
- [Official Vite Configuration Reference](https://vite.dev/config/)
- [MDN Web Docs](https://developer.mozilla.org/) for browser, HTML, CSS, and JavaScript fundamentals
- [Node.js documentation](https://nodejs.org/docs/latest/api/) for runtime details
