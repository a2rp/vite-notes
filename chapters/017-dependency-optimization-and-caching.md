# 17. Dependency Optimization and Caching

## Goals
- Explain why Vite pre-bundles dependencies during development.
- Recognize when dependency optimization may rerun.
- Use optimizeDeps options only when diagnostics justify them.
- Refresh caches safely.

## 1. Why pre-bundle dependencies?

Vite serves source modules as native ES modules during development. Packages from node_modules may be CommonJS or UMD, or may contain hundreds of small internal modules. Pre-bundling helps make those packages usable as browser ESM and reduces excessive browser requests.

This optimization is for development. The production build follows its own bundle and optimization pipeline.

## 2. Automatic discovery

Vite scans application source for package imports, prepares dependencies, and caches the result. When a newly discovered dependency appears after the server starts, Vite may optimize again and reload the page. This can explain a one-time reload after adding a package.

The cache is typically under node_modules/.vite. Vite considers the lockfile, configuration, patches, and environment when deciding whether the cache is stale.

## 3. When to configure optimizeDeps

Most projects should rely on automatic discovery. Use optimizeDeps.include when a dependency cannot be discovered early, is imported dynamically by a plugin transform, or needs explicit handling. Use exclude only when the dependency is already suitable for direct browser loading and excluding it is documented as appropriate.

~~~js
import { defineConfig } from 'vite';

export default defineConfig({
  optimizeDeps: {
    include: ['some-large-esm-package']
  }
});
~~~

Do not add packages to include just because a page appears slow. First determine whether the delay comes from dependency optimization, application code, network conditions, or an unrelated server error.

## 4. Force re-optimization

If a dependency cache is stale, stop and restart Vite with the force option. You can also remove only the generated Vite dependency cache when necessary. Avoid deleting the lockfile or all dependencies as the first troubleshooting step; that changes more than the cache and can introduce new differences.

For linked workspace dependencies, Vite may treat a package as source code. If it is not valid ESM, the docs explain when to include it for optimization. Restart with force after changing linked dependency behavior.

## 5. Browser caching

Vite uses long-lived cache headers for optimized dependencies during development. If you are inspecting a package while editing it locally, disable browser cache in developer tools, restart Vite with force, and reload. This is a diagnostic technique, not a reason to disable caching for every user.

## Exercises

### Exercise 1: Purpose
Name two reasons for development dependency pre-bundling.

**Answer:** Convert some CommonJS/UMD dependencies into browser-compatible ESM and reduce the number of browser requests for packages with many internal files.

### Exercise 2: Production
Does optimizeDeps create the production bundle?

**Answer:** No. It is a development optimization; production uses the build pipeline.

### Exercise 3: Cache refresh
What is a focused first step if an optimized dependency appears stale?

**Answer:** Restart the dev server with the force option, then reload with browser cache disabled if needed.

## Challenges

### Challenge 1: Diagnose a second reload
After importing a package in a running app, Vite re-optimizes and reloads once. Explain why this may be normal.

**Answer:** The dependency was discovered after the initial dependency scan, so Vite updated its optimized dependency set.

### Challenge 2: Avoid needless config
A project starts quickly and all dependencies load correctly. Should you add optimizeDeps entries preemptively?

**Answer:** No. Keep automatic discovery unless a measured issue or documented warning needs a specific override.

## Key takeaways
- Dependency pre-bundling improves development compatibility and request efficiency.
- Automatic discovery is the normal path.
- optimizeDeps configuration should address a diagnosed case.
- Cache refresh should target Vite's generated dependency cache.
- Development dependency optimization is separate from production bundling.

## References
- [Vite: Dependency Pre-Bundling](https://vite.dev/guide/dep-pre-bundling)
- [Vite: Dependency Optimization Options](https://vite.dev/config/dep-optimization-options)
- [MDN: JavaScript modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules)
