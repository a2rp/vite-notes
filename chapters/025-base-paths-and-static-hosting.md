# 25. Base Paths and Static Hosting

## Goals
- Understand why an app hosted below the domain root needs a base path.
- Use base-aware asset URLs.
- Coordinate Vite and client-side router paths.
- Test the actual production subdirectory.

## 1. Root hosting versus subpath hosting

A root-hosted site might live at https://example.test/. A project site might live at https://example.test/my-project/. An absolute URL beginning with / points to the domain root, not automatically to the project subdirectory.

This is why an app that works at localhost:5173 can have missing scripts or images when deployed below a path.

## 2. Configure Vite base

Vite's base option sets the public base path used for generated URLs:

~~~js
import { defineConfig } from 'vite';

export default defineConfig({
  base: '/my-project/'
});
~~~

Use the exact path and trailing-slash format required by the deployment. For a site hosted at the root, the default is generally appropriate. For an unknown mount path, Vite supports a relative base strategy, but verify how every HTML and asset URL behaves.

Vite exposes the resolved base as import.meta.env.BASE_URL. Use it when constructing URLs that must follow the configured base.

## 3. Router basename

A client-side router may need its own base or basename setting. Vite's asset base controls built asset URLs; the router's base controls application navigation. Configure both consistently if the app is mounted below root.

A mismatch can cause assets to load while routes fail, or routes to work while refresh requests go to the wrong location.

## 4. Public files and root paths

A public asset referenced as /logo.svg points to the domain root. If deployed under /my-project/, that may be the wrong URL. Use a base-aware URL for public files when appropriate or import the asset so Vite can rewrite its output path.

Avoid hard-coded root-relative paths throughout the app. Centralize path construction where possible and test on the real base.

## 5. Static host routing

For client-side routes, configure the host to serve index.html when a valid application route is requested directly. Preserve normal 404 behavior for missing static assets; otherwise a missing script might return HTML and produce confusing MIME or parse errors.

## Exercises

### Exercise 1: Find the wrong path
An app at /docs/ requests /assets/logo.svg. Where does the browser request?

**Answer:** It requests the domain-root path /assets/logo.svg, not /docs/assets/logo.svg.

### Exercise 2: Vite and router
Does setting Vite base automatically configure every router library?

**Answer:** No. The client-side router may require its own basename or base setting.

### Exercise 3: Missing JS
A missing JavaScript URL returns index.html and the browser reports an unexpected token. What host setting may be too broad?

**Answer:** The route fallback may be serving HTML for missing asset paths. Limit the fallback to application routes and return a real missing-file response for assets.

## Challenges

### Challenge 1: Deploy to a project path
Set base to /demo/, build, and serve the output beneath that path. Inspect generated HTML and network requests.

**Sample completion:** Scripts, CSS, and imported images request URLs under /demo/ and load successfully.

### Challenge 2: Audit hard-coded URLs
Search source for root-relative paths. Decide which are domain-root paths and which should follow the app base.

**Sample answer:** Keep genuinely domain-root paths intentional; convert app-relative assets and routes to use base-aware helpers or imports.

## Key takeaways
- Absolute root URLs point to the domain root.
- Vite base affects generated public paths.
- Router base and asset base are separate settings.
- Test the built app under its deployment subdirectory.
- Do not let route fallbacks mask missing asset errors.

## References
- [Vite: Shared Options - base](https://vite.dev/config/shared-options#base)
- [Vite: Static Deployment](https://vite.dev/guide/static-deploy)
- [Vite: BASE_URL](https://vite.dev/guide/env-and-mode#built-in-constants)
