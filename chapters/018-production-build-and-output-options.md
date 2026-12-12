# 18. Production Build and Output Options

## Goals
- Create and inspect a production build.
- Understand the output directory and build settings.
- Choose browser targets and source-map policy deliberately.
- Avoid copying outdated bundler configuration.

## 1. Build the application

Run the build script, commonly npm run build. Vite processes the project entry points and writes deployable output, usually into dist.

~~~sh
npm run build
~~~

Inspect the result. It often contains HTML, JavaScript chunks, CSS, and assets. Hashed filenames help browsers cache immutable assets when content has not changed. Do not manually edit generated files; update source and rebuild.

## 2. Important output settings

Common build settings include:
- outDir: where files are written;
- emptyOutDir: whether the output directory is cleared before a build;
- assetsDir: directory for generated assets;
- sourcemap: whether source maps are emitted;
- target: browser syntax compatibility target;
- cssCodeSplit: whether CSS can be split for async chunks;
- manifest: whether a mapping manifest is produced for integrations.

Read the current build options reference because defaults and names may change across releases.

## 3. Browser target

The target controls how modern the generated JavaScript can be. A newer target can allow smaller, more modern output but excludes older browsers. Set a custom target only when the product's browser-support policy requires it. Confirm that every required browser supports the syntax and web APIs your app uses; transpiling syntax does not polyfill every API.

## 4. Source maps

Source maps help map generated code back to source when debugging. Public source maps can reveal source structure, so choose whether to publish them based on your debugging and security policy. Hidden maps may be uploaded to an error-monitoring service without placing a sourceMappingURL reference in the public bundle, depending on your workflow.

Do not treat hiding a source map as a security boundary. Minified client code is still visible to users.

## 5. Rolldown configuration and version awareness

Current Vite build documentation uses Rolldown. Some options remain compatible aliases from older Rollup-oriented Vite releases, and names such as build.rollupOptions may be deprecated in current documentation. Prefer the option names and migration guidance for the Vite version actually installed.

Avoid advanced bundler settings until the defaults fail a measured requirement. Custom output naming, externalization, and chunk strategies can affect browser loading, package resolution, and caching.

## 6. Build warnings

A large-chunk warning is a prompt to inspect the application, not an automatic instruction to split code. Check the uncompressed size, dynamic import opportunities, third-party packages, and user flows. A chunk-size threshold only changes the warning; it does not make the bundle faster.

## Exercises

### Exercise 1: Output directory
Where should you inspect after npm run build?

**Answer:** The configured output directory, commonly dist.

### Exercise 2: Browser target
Should a team set the newest possible target without checking supported browsers?

**Answer:** No. Choose a target that matches product support requirements and verify needed browser APIs separately.

### Exercise 3: Source maps
Do hidden source maps make the minified application secret?

**Answer:** No. Browser code is public. Hidden maps only affect how the map is referenced or distributed.

## Challenges

### Challenge 1: Production verification
Build the app, run preview, test a main route, inspect image requests, and note console errors.

**Sample completion:** Build succeeds, preview loads, assets return successfully, and critical flows work without console errors.

### Challenge 2: Investigate a large chunk
Identify the largest generated JavaScript file and choose one possible user-flow boundary for a dynamic import.

**Sample answer:** A rarely used report editor can be loaded when its route opens. Measure again after the change; do not split tiny utilities arbitrarily.

## Key takeaways
- A production build creates files for a host; inspect those files and preview them.
- Browser targets and source-map policies are product decisions.
- Current Vite uses Rolldown-oriented build configuration; check version-specific names.
- Raising warning limits does not optimize output.
- Change advanced output settings only to satisfy a measured requirement.

## References
- [Vite: Building for Production](https://vite.dev/guide/build)
- [Vite: Build Options](https://vite.dev/config/build-options)
- [Vite 8: Migration Guide](https://vite.dev/guide/migration)
