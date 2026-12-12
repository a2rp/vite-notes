# 19. Assets, Code Splitting, and Preloading

## Goals
- Understand entry chunks, shared chunks, and dynamic chunks.
- Use dynamic imports for meaningful lazy loading.
- Recognize CSS splitting and preload behavior.
- Measure results instead of splitting code blindly.

## 1. What is a chunk?

A production build turns modules into output files often called chunks. Entry chunks start an application or page. Shared chunks can hold code used by multiple entries. Dynamic chunks can be loaded later when an asynchronous import runs.

The exact file layout is selected by the build tool and project graph. Avoid relying on a generated filename in application code; use imports and Vite's generated HTML or manifest mechanisms.

## 2. Dynamic import

A dynamic import returns a promise:

~~~js
async function openReports() {
  const reports = await import('./reports.js');
  reports.renderReports();
}
~~~

If the application does not need reports until the user opens that feature, the build can place it in a separate chunk. The browser downloads it when the import runs.

Use dynamic imports at meaningful feature or route boundaries. A lazy chunk adds a network request and loading delay, so splitting every helper can make the app slower or more complex.

## 3. Show loading and errors

Dynamic work should have visible loading and error states:

~~~js
async function loadReportButton(button, output) {
  button.disabled = true;
  output.textContent = 'Loading report...';

  try {
    const module = await import('./reports.js');
    await module.renderReports(output);
  } catch (error) {
    output.textContent = 'Could not load the report. Please try again.';
    console.error(error);
  } finally {
    button.disabled = false;
  }
}
~~~

A production deployment should serve old and new hashed assets consistently during releases. If HTML points at a chunk that has already been removed by a deployment, users may see a failed request. Hosting strategy and cache headers matter.

## 4. CSS and preloading

Vite can split CSS associated with asynchronous JavaScript chunks and load the CSS when that chunk is requested. It can also generate preload directives for important entry dependencies. These behaviors help coordinate resource loading but do not replace performance measurement.

Inspect the built HTML, asset sizes, browser waterfall, and user-facing loading behavior. A preload that is never needed may waste bandwidth; a missing preload may delay a critical route.

## 5. Chunk warnings and manual control

A chunk warning is a reason to investigate:
- identify large dependencies;
- remove unused imports;
- lazy-load an infrequent feature;
- check duplicate libraries;
- analyze compressed and uncompressed sizes.

Only use manual chunk control when measured output or a hosting requirement justifies it. Manual chunk boundaries can affect execution order, cache invalidation, and shared dependency duplication. Current Vite's low-level options use Rolldown-oriented configuration; verify the installed version before applying examples.

## Exercises

### Exercise 1: Lazy feature
What does await import('./editor.js') return?

**Answer:** A promise that resolves to a module namespace object containing the module's exports.

### Exercise 2: Split everything?
Why is creating a separate chunk for every tiny helper usually not a good goal?

**Answer:** It can add network requests and loading overhead without enough saved initial code.

### Exercise 3: Diagnose a stale deployment
HTML references a hashed chunk that the server no longer has. What deployment issue could cause this?

**Answer:** Old HTML or cached clients may outlive the asset files. Keep previous hashed assets available long enough or deploy assets and HTML in a coordinated way.

## Challenges

### Challenge 1: Lazy-load a route feature
Move a large, infrequently used feature behind a dynamic import and add loading/failure UI. Compare the output and browser network waterfall.

**Sample completion:** Initial route no longer needs the feature chunk; opening the route triggers it; failures show a usable message.

### Challenge 2: Evaluate a warning
Measure a large chunk and propose one targeted reduction before changing chunking configuration.

**Sample answer:** Inspect imports and remove an unused library or defer an optional feature. Rebuild and compare the actual output.

## Key takeaways
- Production files are generated from the import graph.
- Dynamic imports can defer feature code.
- Lazy loading needs loading and error states.
- Preload and CSS splitting are helpful defaults, not substitutes for measurement.
- Chunk boundaries affect caching and request patterns.

## References
- [Vite: Building for Production](https://vite.dev/guide/build)
- [Vite: Features and Preloading](https://vite.dev/guide/features#build-optimizations)
- [MDN: import()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/import)
