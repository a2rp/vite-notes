# 31. Migration and Upgrade Guidance

## Goals
- Upgrade Vite and plugins in a controlled way.
- Read migration notes for the exact version boundary.
- Test lockfile, Node, and plugin compatibility.
- Avoid mixing unrelated refactors into an upgrade.

## 1. Why migration notes matter

Major releases can change defaults, remove deprecated options, raise runtime requirements, or switch internal build tooling. A project that copies old config may continue to work with warnings until a later release makes the mismatch visible.

Before upgrading, identify the current Vite version and target version. Read every migration guide for the versions being crossed, along with the plugin compatibility notes.

## 2. A safe upgrade sequence

1. Create a branch or otherwise make a recoverable checkpoint.
2. Check supported Node.js versions and package-manager requirements.
3. Upgrade Vite and official plugins together when their compatibility matrix requires it.
4. Update the lockfile using the project's package manager.
5. Run unit tests, type checks, lint, build, and preview.
6. Search for deprecated config options and warnings.
7. Test deployment behavior and the supported browser matrix.

Do not upgrade the runtime, framework, test runner, and every application dependency at the same time unless there is a reason. Smaller changes are easier to debug.

## 3. Read warnings carefully

Warnings can signal a future breaking change, duplicate dependency, or unsupported plugin. Capture them before and after the upgrade. Fix deprecations using the migration guide, not a guessed replacement. Current Vite uses Rolldown-oriented build config, and older Rollup-named aliases may be deprecated; follow the installed version's guide.

## 4. Plugin compatibility

A Vite plugin can use internal behavior or hooks that change across major versions. Check its release notes and issue tracker. A successful install does not prove the plugin works at runtime. Run the exact workflows the plugin supports: dev, build, SSR, or preview.

## 5. Rollback plan

Keep a known-good branch or commit until the upgrade is verified. If the upgrade breaks a release, revert the upgrade commit or restore the lockfile and package declarations together. Avoid manually downgrading only one package while leaving incompatible plugin versions.

## Exercises

### Exercise 1: Before upgrade
Name three things to check before upgrading Vite.

**Answer:** Target version's Node requirements, migration guide, and plugin compatibility. Also check project tests and lockfile workflow.

### Exercise 2: Many warnings
Should deprecation warnings be ignored because the app builds today?

**Answer:** No. Read them and migrate while the behavior is understood, especially before a major version removes the option.

### Exercise 3: Lockfile
Why commit the changed lockfile with package.json?

**Answer:** It records the resolved versions from the upgrade so local and CI installs use the intended dependency graph.

## Challenges

### Challenge 1: Upgrade one major version
Follow the migration guide for the next major only. Record each change and run the project's checks after each group of changes.

**Sample completion:** The app builds and runs in preview; tests and type checks pass; no unexplained deprecation warnings remain.

### Challenge 2: Plugin regression
A plugin stops working after the Vite upgrade. Find its supported version range and make a minimal reproduction before replacing the plugin.

**Sample answer:** Verify the installed plugin release supports the target Vite major. Upgrade the plugin if available or pin a compatible Vite version while reporting a minimal reproducible issue.

## Key takeaways
- Follow version-specific migration docs and plugin compatibility guidance.
- Upgrade in small, recoverable steps.
- Run all relevant checks, not only installation.
- Address deprecations before they become removals.
- Keep Vite and its plugins on compatible versions.

## References
- [Vite: Migration Guide](https://vite.dev/guide/migration)
- [Vite: Releases](https://github.com/vitejs/vite/releases)
- [Vite: Plugins Guide](https://vite.dev/guide/using-plugins)
