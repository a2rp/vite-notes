# 30. Debugging and Common Troubleshooting

## Goals
- Use logs and browser tools to locate Vite issues.
- Separate resolution, transformation, runtime, and deployment failures.
- Apply focused cache and dependency fixes.
- Record a clear reproduction before changing configuration.

## 1. Find which phase failed

A Vite problem usually appears in one of these phases:
1. startup/config loading;
2. module resolution or transformation;
3. browser runtime;
4. production build;
5. deployed hosting.

Read the first useful error, not only the last stack-trace line. The terminal reports server and transform problems; the browser console reports runtime problems; the Network panel shows failed requests; CI logs reveal environment differences.

## 2. Cannot resolve an import

Check:
- exact path and capitalization;
- whether the package is installed;
- whether its package exports allow that path;
- whether an alias is configured in both Vite and TypeScript where needed;
- whether the workspace package exports compatible ESM.

Do not work around every resolution issue by adding a broad alias or editing node_modules. Find the source of the mismatch.

## 3. Stale or repeated dependency optimization

If Vite reports a dependency optimization issue, read the warning first. For a stale generated cache, restart with the force flag. If needed, remove only node_modules/.vite after stopping the server. Keep the lockfile and source files intact.

If a linked package causes the problem, inspect its module format and follow current optimizeDeps guidance. A restart may be required after changing a linked package.

## 4. Build succeeds, page fails

A clean build does not prove that the app is correct. Preview the result. Check:
- missing asset URLs and base path;
- runtime exceptions;
- API requests;
- browser support;
- client-side route fallback;
- case-sensitive paths;
- public environment values and production configuration.

A failed script request returning HTML often indicates a bad URL or host fallback.

## 5. HMR stops working

Check for syntax errors, plugin incompatibility, websocket proxies, VPN interference, and file watcher limitations. If the page reloads instead of applying an HMR update, the module boundary may not support safe replacement. Test a clean reload before concluding that the app is broken.

## 6. Slow or opaque failures

Create a minimal reproduction by removing unrelated plugins and modules. Record Vite version, Node version, package manager, operating system, exact command, and error text. Reinstall from the committed lockfile only if dependency state is actually suspect.

Avoid deleting the lockfile, node_modules, and config at once. That removes evidence and makes the cause harder to isolate.

## Exercises

### Exercise 1: Missing module
The browser shows a failed request for /src/card.js, but the actual file is Card.js. What is the likely cause?

**Answer:** Filename casing differs; update the import to match the exact filename.

### Exercise 2: Where to look
Where do you look for a JavaScript runtime exception, a missing network file, and a config load error?

**Answer:** Browser console; Network panel; Vite terminal output.

### Exercise 3: Cache cleanup
What should you avoid deleting when refreshing Vite's dependency cache?

**Answer:** Avoid deleting the lockfile or source; target only the generated Vite dependency cache if needed.

## Challenges

### Challenge 1: Write a useful bug report
Record the versions, command, smallest reproduction, expected behavior, actual behavior, and exact error.

**Sample answer:** “Node version..., Vite version..., command npm run dev. Opening /demo triggers ... Expected ... Actual ... Reproduces in a minimal project with ...”

### Challenge 2: Diagnose production-only asset failure
Reproduce with preview, identify the failed URL, inspect the configured base and host path, then fix one cause at a time.

**Sample answer:** A root-relative asset path ignored the deployment subdirectory; use the configured base-aware path and rebuild.

## Key takeaways
- Identify the failed phase before changing config.
- Use terminal, console, Network, and preview for different evidence.
- Refresh only generated caches when needed.
- Preserve lockfiles and narrow down problems with minimal reproductions.
- A successful build still needs browser and deployment checks.

## References
- [Vite: Troubleshooting](https://vite.dev/guide/troubleshooting)
- [Vite: Dependency Pre-Bundling](https://vite.dev/guide/dep-pre-bundling)
- [Chrome DevTools: Network panel](https://developer.chrome.com/docs/devtools/network/)
