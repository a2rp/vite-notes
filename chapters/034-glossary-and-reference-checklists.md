# 34. Glossary and Reference Checklists

## Goals
- Review core Vite terms in plain language.
- Use repeatable development and release checklists.
- Know which official references to consult for common tasks.
- Finish the course with a practical self-assessment.

## Glossary

- **Asset:** A file such as an image, font, or stylesheet used by an app.
- **Base path:** The public URL prefix where a site is hosted.
- **Build:** The process that generates deployable output from source.
- **Chunk:** A generated JavaScript or CSS output file.
- **CLI:** Command-line interface used to run Vite commands.
- **Config:** Project options in a Vite configuration file.
- **Dependency graph:** Modules connected through import statements and HTML entries.
- **Dev server:** Local server that serves source and development features.
- **Environment variable:** A named setting provided to a process or loaded from an env file.
- **ES module:** JavaScript module using import and export.
- **HMR:** Hot Module Replacement; development-time updates for changed modules.
- **HTML entry:** An HTML document that starts a page's module graph.
- **Library mode:** Build mode for producing reusable packages rather than a website.
- **Manifest:** A mapping from source entries to generated asset files.
- **Mode:** A named Vite environment such as development or production.
- **Monorepo:** A repository that contains multiple related packages.
- **Plugin:** An extension that adds transformations or integrations to Vite.
- **Pre-bundling:** Development-only dependency preparation for browser compatibility and request efficiency.
- **Preview:** Local server for checking a production build.
- **Public directory:** Files served/copied with stable paths and without normal import processing.
- **Rolldown:** The bundler used by current Vite build workflows; consult version-specific docs.
- **SSR:** Server-Side Rendering, generating HTML on a server.
- **Source map:** Mapping from generated output back to source for debugging.
- **Type checking:** Static analysis of TypeScript types; separate from merely stripping type syntax.
- **Virtual module:** Plugin-provided module that does not correspond to a normal source file.
- **Worker:** Browser thread that runs JavaScript away from the page's main thread.

## Daily development checklist

- [ ] Use the project's supported Node version and package manager.
- [ ] Install from the lockfile and keep it in sync with the manifest.
- [ ] Start the dev server from the expected project root.
- [ ] Read terminal and browser errors rather than ignoring them.
- [ ] Keep secrets out of frontend source and VITE_ variables.
- [ ] Restart the server after changing env files or Vite config.

## Before committing

- [ ] Run formatting, lint, and type checking if configured.
- [ ] Run unit/integration tests.
- [ ] Run the production build.
- [ ] Check that no generated output or local secret file was added accidentally.
- [ ] Review the actual diff and confirm only intended changes are included.

## Before release

- [ ] Preview the production build.
- [ ] Test root and nested routes directly.
- [ ] Verify the deployment base path.
- [ ] Check images, CSS, fonts, lazy chunks, and API requests.
- [ ] Review browser console and server logs.
- [ ] Test keyboard navigation, labels, focus, and reduced motion where relevant.
- [ ] Confirm public environment values contain no credentials.
- [ ] Confirm host cache and fallback rules match the deployment.
- [ ] Keep rollback or previous release assets available as appropriate.

## Where to look next

| Task | Primary reference |
| --- | --- |
| Start a project | [Getting Started](https://vite.dev/guide/) |
| Change configuration | [Configuring Vite](https://vite.dev/config/) |
| Server flags | [Server Options](https://vite.dev/config/server-options) |
| Environment values | [Env Variables and Modes](https://vite.dev/guide/env-and-mode) |
| CSS and assets | [Features](https://vite.dev/guide/features) and [Asset Handling](https://vite.dev/guide/assets) |
| Production output | [Build Guide](https://vite.dev/guide/build) and [Build Options](https://vite.dev/config/build-options) |
| Plugins | [Plugin API](https://vite.dev/guide/api-plugin) |
| SSR | [SSR Guide](https://vite.dev/guide/ssr) |
| Static deployment | [Static Deployment](https://vite.dev/guide/static-deploy) |
| Errors and performance | [Troubleshooting](https://vite.dev/guide/troubleshooting) and [Performance](https://vite.dev/guide/performance) |

## Self-assessment

Try to explain each idea without reading the earlier chapters:
1. What is the difference between Vite dev server and production build?
2. Why are browser-visible environment variables not secrets?
3. When should an asset go in public rather than be imported?
4. How does a dynamic import change loading?
5. Why can Vite transform TypeScript without type-checking it?
6. What does a manifest do in backend integration?
7. Why can an app fail when hosted below the domain root?
8. What are the differences among SPA routes, multiple HTML entries, and SSR?

**Sample answers:**
1. Dev serves source with development features; build generates deployable files.
2. Users can inspect the delivered browser code.
3. Use public for a stable standalone path; import source assets when they should join the module graph.
4. It defers downloading/executing a module until the import runs.
5. Transforming removes type syntax; a type checker performs a separate analysis.
6. It maps source entries to hashed built assets.
7. Root-relative URLs can point outside the app's mount path.
8. SPA routes are client-side views; multi-page apps use multiple HTML documents; SSR renders HTML on a server.

## Exercises

### Exercise 1: Pick the right reference
You need to configure the development server's port. Which reference should you open?

**Answer:** The Vite Server Options reference.

### Exercise 2: Explain public env values
A teammate puts a private credential in a VITE_ variable. What should you tell them?

**Answer:** VITE_ values can be included in browser code. Move the credential to a server-side environment and rotate it if it was already exposed.

### Exercise 3: Choose where to debug
An imported image returns 404 only after deployment under a subdirectory. Which topics should you revisit?

**Answer:** Asset handling, base paths, and static hosting configuration.

## Challenges

### Challenge 1: Teach the workflow
Write a one-page checklist that lets a new developer install, run, test, build, preview, and deploy a Vite project.

**Sample answer:** Include supported Node and package-manager versions, lockfile install, dev script, lint/typecheck/test commands, production build, preview, route and asset checks, environment safety, and deployment base path.

### Challenge 2: Course review
Pick a small project and explain its entry graph, configuration, environment values, dependency optimization, production output, deployment path, and quality checks.

**Sample completion:** The explanation identifies the HTML entry and imports, justifies each non-default config, treats browser values as public, verifies build output and routes, and documents testing and deployment.

## Course completion challenge

Choose a small frontend idea and build it from scaffold to deployment. Explain your Vite config, source graph, environment policy, testing, output directory, and hosting path. Then ask another developer to follow your README and reproduce the build.

**Sample answer checklist:** The other developer can install from the lockfile, run dev, run tests, build, preview, and understand how to deploy. No secret is required in browser code, and critical routes and assets work from the deployed path.

## Final takeaways
- Vite provides a development server, build pipeline, configuration, and plugin API.
- Good results depend on browser fundamentals, application design, testing, and deployment setup.
- Current defaults evolve; consult documentation for the installed version.
- Use the checklists as a starting point and adapt them to the project.
- Keep learning through small experiments and measured results.

## References
- [Official Vite Guide](https://vite.dev/guide/)
- [Official Vite Config Reference](https://vite.dev/config/)
- [MDN Web Docs](https://developer.mozilla.org/)
- [Web Accessibility Initiative Tutorials](https://www.w3.org/WAI/tutorials/)
