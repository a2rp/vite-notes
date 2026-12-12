# 15. Multi-Page Applications

## Goals
- Distinguish a single-page app from a multi-page website.
- Organize multiple HTML entry documents.
- Understand that a client-side router is different from build entries.
- Verify each page in development and production.

## 1. What “multi-page” means

A multi-page application has multiple HTML documents, each with its own entry point. Examples include a marketing site with separate help pages, a small company site, or an app with independent sections that should load as separate documents.

A single-page app normally starts from one HTML file and uses JavaScript routing to change views. It may have many routes but still one HTML build entry. Decide based on navigation, server behavior, metadata, and application architecture rather than counting URL paths alone.

## 2. A simple structure

~~~text
project/
├── index.html
├── contact/index.html
├── help/index.html
└── src/
    ├── main.js
    ├── contact.js
    └── help.js
~~~

Each HTML file can load a different module script and have its own page title and metadata. Use semantic links between documents so navigation works without client-side JavaScript.

## 3. Configure production entries

Vite serves HTML pages in development from the project root. For a production build with named entry files, configure the build inputs using the current documented Vite option for the installed version. Current Vite documentation is moving from older Rollup-named configuration toward Rolldown terminology; avoid copying an obsolete build.rollupOptions example without checking your version.

The key idea is to give the build system each HTML entry. Vite then processes each page's script and style dependencies and writes the resulting pages and assets into the output directory.

## 4. Shared code and page-specific code

Pages can share modules:

~~~js
// src/shared/header.js
export function renderHeader() {
  return '<header><a href="/">Home</a></header>';
}
~~~

Only import shared code when it is actually used. Build output can share chunks for common dependencies, while each page keeps its own entry logic. Inspect the production output and network requests rather than guessing how the bundler divided files.

## 5. Routes and hosting

A static host must serve the generated HTML files at the URLs the site uses. For a client-side router, the host often needs a fallback to the main HTML document for unknown routes. For a multi-page app, make sure the expected page files exist at the corresponding paths.

These are different hosting setups. Configure the fallback carefully so a missing asset does not incorrectly return HTML with a success status.

## Exercises

### Exercise 1: Choose a model
A site has a homepage, a separate contact page, and a documentation section with independent metadata. Which model might fit?

**Answer:** A multi-page build can fit because each area can have its own HTML document. A client-side app is also possible if product requirements favor it; choose deliberately.

### Exercise 2: Router or HTML entry?
A React app has /settings and /profile routes but uses one index.html. Is it necessarily a multi-page build?

**Answer:** No. It may be a single-page app with client-side routes.

### Exercise 3: Production-only failure
Both pages work in development, but one is missing from dist. What should you inspect?

**Answer:** Inspect the multi-page build inputs and the output directory; ensure the missing HTML file is configured as an entry.

## Challenges

### Challenge 1: Build a two-page site
Create index.html and help/index.html with different titles and entry scripts. Configure both as production inputs.

**Sample completion:** Both pages open during development and both generated HTML files are present in dist. Each loads only the code it needs.

### Challenge 2: Add shared navigation
Add links between the pages and verify direct navigation by entering each path in the browser address bar.

**Sample answer:** Use ordinary anchor links to the site paths and ensure the host serves each built HTML document directly.

## Key takeaways
- Multiple browser routes do not automatically mean multiple HTML entries.
- Multi-page apps have multiple documents and build inputs.
- Verify current input configuration because Vite bundler options evolve.
- Hosting must match the routing model.
- Test direct URL access to every built page.

## References
- [Vite: Building for Production, Multi-Page App](https://vite.dev/guide/build.html#multi-page-app)
- [Vite: Build Options](https://vite.dev/config/build-options)
- [MDN: HTML links](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/a)
