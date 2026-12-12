# 24. Previewing and Deploying Vite Apps

## Goals
- Distinguish development, preview, and production hosting.
- Prepare a clean production build.
- Verify deployment output and routing.
- Plan environment-specific configuration safely.

## 1. The three environments

- Development: Vite serves source modules and provides HMR.
- Preview: Vite locally serves the latest build to check its behavior.
- Production: a web host, CDN, or application server serves the deployed artifacts.

Preview is useful, but it is not designed as a production hosting service. It does not replace a production server's security, scaling, logging, or deployment controls.

## 2. Build and inspect

A common release check is:

~~~sh
npm ci
npm run build
npm run preview
~~~

Use the clean install command appropriate for the package manager and lockfile. Then inspect the build output, open preview, test critical user flows, and check the browser console and Network panel.

If the app depends on environment variables or a non-root base path, build with the production settings intended for deployment. A successful build at the project root does not prove a subpath deployment works.

## 3. Static hosting

For a static client application, deploy the generated output directory. Configure the host to:
- serve index.html at the site root;
- serve generated assets with correct content types;
- set cache headers that suit hashed asset filenames;
- handle client-side routes with the correct fallback;
- avoid returning HTML for missing asset files.

For server-rendered or backend-integrated apps, follow that runtime's deployment model instead of uploading only the client output directory.

## 4. Environment and secrets

A Vite build embeds client-exposed environment values into generated files. Never put a secret into a browser-exposed variable. Use server-side configuration for private credentials.

Build per environment when necessary, and label public API endpoints clearly. Do not assume you can change a compiled client variable on the server after building; build-time values have already been substituted.

## 5. Deployment validation

After deployment, test:
1. the site root;
2. direct navigation to important routes;
3. refresh on a nested route;
4. images, CSS, fonts, and API requests;
5. mobile viewport and keyboard interactions;
6. expected cache behavior after a new release.

Use preview to catch some issues before publishing, then test the real host because rewrites, headers, and base paths can differ.

## Exercises

### Exercise 1: Preview versus production
Why should preview not be treated as the production host?

**Answer:** It is a local verification server, not a hardened service for public traffic, scaling, operations, or production security.

### Exercise 2: Clean install
What file makes a clean install reproducible?

**Answer:** The package manager's lockfile, used with the corresponding clean-install command.

### Exercise 3: Runtime env
Can a server change a VITE_API_URL value inside a built JS bundle without rebuilding?

**Answer:** Usually no; client values are statically replaced at build time. Use a deliberate runtime configuration endpoint if the app needs post-build configurability.

## Challenges

### Challenge 1: Make a release checklist
Write a checklist that covers clean install, tests, build, preview, deployment, and smoke tests.

**Sample answer:** Install from lockfile; run lint/typecheck/tests; build; preview; deploy the configured output; visit root and nested routes; inspect errors and asset requests.

### Challenge 2: Broken refresh
A nested client-side route works when clicked but returns a 404 after refresh on the host. What should be configured?

**Answer:** Configure the host's route fallback to serve the app entry for application routes, while preserving real 404s for missing assets and files.

## Key takeaways
- Dev, preview, and production are distinct.
- Deploy the generated output that matches the app's hosting model.
- Verify routes, assets, environment values, and headers on the actual host.
- Build-time client variables are not private or automatically runtime-editable.
- Preview helps, but real-host validation remains necessary.

## References
- [Vite: Deploying a Static Site](https://vite.dev/guide/static-deploy)
- [Vite: Preview Options](https://vite.dev/config/preview-options)
- [Vite: Env Variables and Modes](https://vite.dev/guide/env-and-mode)
