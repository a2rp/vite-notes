# 26. Performance and Build Optimization

## Goals
- Separate development-server speed from deployed application speed.
- Measure before changing configuration.
- Improve loading through code, assets, and lazy boundaries.
- Diagnose slow startup, HMR, or builds systematically.

## 1. Ask which performance is slow

Different symptoms point to different causes:
- slow server startup may come from many plugins or dependency scanning;
- slow HMR may come from expensive transforms or large dependency graphs;
- slow page loading may come from large images, JavaScript, fonts, or network latency;
- slow interaction may come from expensive browser work after load;
- slow builds may come from costly plugins, source maps, or filesystem access.

Measure the specific workflow before changing settings.

## 2. Browser performance

Use browser developer tools:
- Network panel for transfer size, request count, and waterfall;
- Performance panel for scripting, rendering, and long tasks;
- Coverage or bundle inspection tools to find unused code;
- Lighthouse or equivalent audits as diagnostic signals.

Reduce image dimensions and use suitable formats. Remove unused dependencies, split genuinely optional features, and avoid loading large data before it is needed. Keep accessibility and user experience in mind when adding loading states.

## 3. Development performance

For a slow dev server:
- temporarily disable nonessential plugins to find a bottleneck;
- inspect plugin transforms and filesystem work;
- reduce unnecessary broad globs;
- check dependency optimization logs;
- keep virtual module generation efficient;
- verify whether the environment is a slow network filesystem.

Vite plugins can run in request and transform paths; expensive work there affects perceived performance.

## 4. Production output

Run a production build and inspect its output. Build warnings help locate oversized chunks but do not tell the whole story. Check compressed and uncompressed sizes, route behavior, and actual network transfer.

Dynamic imports can defer optional code. Asset compression and CDN caching belong to the deployment stack as well as the build pipeline. Avoid setting a larger warning threshold as if that reduced bytes.

## 5. Profile, don't guess

Collect a baseline before changes. Change one cause at a time, repeat the same measurement, and document the result. Vite's troubleshooting guide describes profiling options for startup or build performance; use them when ordinary logs are not enough.

## Exercises

### Exercise 1: Choose a tool
Which browser panel helps identify long JavaScript tasks?

**Answer:** The Performance panel.

### Exercise 2: Dev or app?
Does a slow dev startup prove that deployed visitors have a slow page load?

**Answer:** No. Startup and deployed browser performance are different measurements.

### Exercise 3: Chunk warning
Will raising the chunk warning limit reduce the generated file size?

**Answer:** No. It changes the warning threshold only.

## Challenges

### Challenge 1: Measure one improvement
Record a baseline network size, defer one optional feature, rebuild, and compare initial transfer and feature load behavior.

**Sample completion:** Initial route transfers less JavaScript; opening the optional feature loads its chunk; measurements are repeatable.

### Challenge 2: Find a slow plugin
Use a controlled experiment to identify whether one plugin slows dev startup.

**Sample answer:** Record startup time with the plugin, disable it temporarily, repeat under the same conditions, and inspect the plugin's work if the difference is consistent.

## Key takeaways
- Identify the slow phase before optimizing.
- Browser tools measure real page load and runtime behavior.
- Plugin transforms can affect development responsiveness.
- Chunk warnings are clues, not a measure of complete user experience.
- Change one thing at a time and compare against a baseline.

## References
- [Vite: Performance Guide](https://vite.dev/guide/performance)
- [Vite: Troubleshooting and Profiling](https://vite.dev/guide/troubleshooting)
- [Chrome DevTools: Performance](https://developer.chrome.com/docs/devtools/performance/)
- [web.dev: Learn Performance](https://web.dev/learn/performance/)
