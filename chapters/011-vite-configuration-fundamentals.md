# 11. Vite Configuration Fundamentals

## Goals
- Find and create a Vite config file.
- Understand how configuration can depend on the command and mode.
- Learn when to use defineConfig and loadEnv.
- Keep configuration small and explainable.

## 1. The config file

Vite searches for a supported config file in the project root, such as vite.config.js or vite.config.ts. A basic configuration can export an object:

~~~js
import { defineConfig } from 'vite';

export default defineConfig({
  // Add project-specific options only when needed.
});
~~~

defineConfig mainly improves editor assistance and TypeScript inference. It does not activate features by itself. Many projects need no custom config at the start.

A config file is executable JavaScript or TypeScript. Treat it as code: use imports, avoid side effects, and do not place secrets in it if it will be committed.

## 2. Configuration as a function

Vite can pass context to a config function. Use it when values depend on whether the command is serving or building:

~~~js
import { defineConfig } from 'vite';

export default defineConfig(({ command, mode, isSsrBuild }) => {
  return {
    define: {
      __APP_MODE__: JSON.stringify(mode)
    },
    build: {
      sourcemap: command === 'serve' ? false : true
    }
  };
});
~~~

Check the current config guide for the available context fields and their meanings. A function is useful when a setting genuinely changes with context; avoid branching every option without a reason.

## 3. Modes and environment files in config

Vite loads environment files for the selected mode. The config itself runs before application modules are transformed, so variables are not automatically present in process.env at config evaluation time in every situation.

When config needs mode-specific variables, use Vite's loadEnv helper:

~~~js
import { defineConfig, loadEnv } from 'vite';

export default defineConfig(({ mode }) => {
  const env = loadEnv(mode, process.cwd(), '');
  return {
    define: {
      __BUILD_LABEL__: JSON.stringify(env.BUILD_LABEL ?? 'local')
    }
  };
});
~~~

The empty prefix in loadEnv asks it to read all matching values for use inside config. Do not expose all of them to browser code. Only put intentionally public values into client-visible configuration.

## 4. Root and paths

The root option controls where Vite looks for the HTML entry. Relative paths in configuration often resolve from the project root or the config location according to the option. Read each option's path semantics before changing the root.

If a command is run from a different working directory, Vite may use a different root or config. Confirm the terminal's current directory and the printed server URL before debugging a missing entry.

## 5. Keep configuration maintainable

Prefer:
- the smallest config that solves a real requirement;
- comments that explain why a non-obvious option exists;
- official or well-maintained plugins for ecosystem integrations;
- explicit checks for command or mode conditions;
- version-matched documentation when an option is unfamiliar.

Avoid:
- copying a large config from a different Vite version;
- adding a plugin to solve an unrelated runtime bug;
- storing credentials in committed config;
- setting duplicate aliases or conflicting transforms;
- hiding configuration errors with broad try/catch blocks.

## Exercises

### Exercise 1: Add a config
Create a minimal config that enables editor typing support.

**Answer:** Import defineConfig from vite and export default defineConfig({}). It is optional if no settings are needed.

### Exercise 2: Mode-aware config
What value should the config callback inspect to know whether Vite is serving or building?

**Answer:** The command field from the callback context; the current guide documents its values.

### Exercise 3: Environment at config time
Why might config code use loadEnv instead of reading a variable from process.env?

**Answer:** Vite's .env files are loaded for the selected mode, and config evaluation happens before the application environment is transformed. loadEnv reads those files for config logic.

## Challenges

### Challenge 1: Add one justified setting
Choose a real project need, such as a path alias or server proxy, add only that setting, and write a short comment explaining it.

**Sample answer:** A project with a backend on port 3000 can add a development server proxy for /api. The comment should say where the backend runs and remind maintainers to configure production routing separately.

### Challenge 2: Compare modes
Create a config callback that logs command and mode while serving and building. Remove the log after observing the values.

**Sample answer:** The callback receives context from Vite; development runs use the serve command and build runs use build. Modes can vary with CLI flags and environment.

## Key takeaways
- A config file is optional and executable code.
- defineConfig improves tooling support.
- Config context can distinguish serving and building.
- Use loadEnv for mode-specific settings needed while evaluating config.
- Keep configuration focused and verify options against the installed Vite docs.

## References
- [Vite: Configuring Vite](https://vite.dev/config/)
- [Vite: Config Environment Variables](https://vite.dev/config/#using-environment-variables-in-config)
- [Vite: Shared Options](https://vite.dev/config/shared-options)
