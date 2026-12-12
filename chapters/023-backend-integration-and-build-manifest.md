# 23. Backend Integration and Build Manifest

## Goals
- Understand when a traditional backend serves HTML while Vite serves assets.
- Configure development and production entry points at a high level.
- Use a build manifest to connect backend templates to hashed assets.
- Keep development-only scripts and public asset URLs correct.

## 1. Why integrate with a backend?

A project may use Rails, Laravel, Django, or another server to render pages and handle authentication, database access, and routes, while Vite manages frontend JavaScript and CSS. In that setup, the backend remains responsible for HTML responses and Vite supplies frontend assets.

Before writing custom integration, check whether the backend ecosystem has an established Vite integration package. An integration can coordinate hot reload, entry points, manifest paths, and development server behavior.

## 2. Development workflow

During development, the backend template may include Vite's client script and a frontend entry served by the dev server. The exact tags and helper functions depend on the backend integration.

Conceptually:

~~~html
<script type="module" src="http://localhost:5173/@vite/client"></script>
<script type="module" src="http://localhost:5173/src/main.js"></script>
~~~

Do not copy these raw tags into production templates. They point to a local development server. Use the integration's environment-aware helpers or documented manual setup.

## 3. Production manifest

A production build can emit a manifest mapping source entries to hashed output files. The backend reads the manifest and renders the correct script and stylesheet tags for a source entry.

A simplified conceptual record might map src/main.js to assets/main-a1b2.js and its CSS. The actual manifest shape is version-specific. Use the official build option and inspect a real generated manifest rather than hard-coding field names from a tutorial.

The manifest allows hashed filenames to change safely between builds. The backend should read it from the deployed build directory and serve the matching assets.

## 4. Origins and CORS in development

If the backend page is served from a different origin than Vite, configure the Vite server origin and CORS according to the official guide or integration package. Limit allowed origins to the local backend that needs access. Do not enable broad CORS in production to make development work.

The dev server client also needs a reachable websocket URL for HMR. Remote containers, HTTPS, and proxies may require additional setup.

## 5. Deployment responsibilities

The backend deployment must include:
- the compiled frontend output;
- the manifest when used;
- backend template code that reads manifest entries;
- correct public asset URL configuration;
- cache headers and fallback behavior appropriate to the host.

Vite does not deploy the backend or automatically make its production manifest available. The application release pipeline must coordinate backend and frontend artifacts.

## Exercises

### Exercise 1: Dev or production?
Should a production page include a script pointing to localhost:5173?

**Answer:** No. That is a local development server URL. Production should use built asset URLs from the manifest or integration helper.

### Exercise 2: Manifest purpose
Why use a manifest instead of hard-coding main.js?

**Answer:** Production filenames may be content-hashed and change across builds. The manifest maps source entries to the current generated files.

### Exercise 3: CORS scope
Should a custom integration allow every origin to access the dev server?

**Answer:** No. Restrict access to the origins that need it and follow the integration's security guidance.

## Challenges

### Challenge 1: Trace an entry
Choose a frontend source entry and document how the backend references it in development and resolves it in production.

**Sample answer:** Development uses the integration helper to load the dev server entry; production reads the manifest entry and emits hashed script and stylesheet URLs.

### Challenge 2: Verify a release
Build, deploy the backend template and output directory together, then inspect the rendered page's asset requests.

**Sample completion:** The manifest resolves, every generated CSS/JS request succeeds, and no request points to localhost.

## Key takeaways
- Backend integrations split responsibilities between the server framework and Vite.
- Prefer maintained integration packages when available.
- Development script tags and HMR differ from production assets.
- A manifest maps source entries to generated names.
- Deploy the manifest and output coherently with the backend.

## References
- [Vite: Backend Integration](https://vite.dev/guide/backend-integration)
- [Vite: Build Manifest Option](https://vite.dev/config/build-options#build-manifest)
- [MDN: CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)
