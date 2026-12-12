# 7. CSS Imports and Preprocessors

## Goals
- Load CSS through HTML or JavaScript imports.
- Use CSS modules and preprocessors appropriately.
- Understand PostCSS and the difference between a preprocessor and a framework.
- Troubleshoot missing styles and asset URLs.

## 1. Basic CSS

A stylesheet may be linked from HTML:

~~~html
<link rel="stylesheet" href="/src/style.css" />
~~~

Or imported by JavaScript:

~~~js
import './style.css';
~~~

Both approaches let Vite process CSS in development and production. Importing CSS from an application entry makes the stylesheet part of that entry's dependency graph. Choose one organization style and keep related styles easy to find.

CSS examples:

~~~css
:root {
  font-family: system-ui, sans-serif;
  color: #20242a;
  background: #f6f7f9;
}

.card {
  max-width: 42rem;
  margin: 2rem auto;
  padding: 1.5rem;
  border-radius: 0.75rem;
  background: white;
}
~~~

## 2. CSS modules

A CSS module scopes class names to a module, reducing accidental collisions:

~~~css
/* Card.module.css */
.card {
  border: 1px solid #ddd;
  padding: 1rem;
}
~~~

~~~js
import styles from './Card.module.css';

const element = document.createElement('section');
element.className = styles.card;
~~~

Frameworks usually use the imported class map in their component syntax. The actual generated class name is transformed; refer to the property from the imported object rather than hard-coding the transformed value.

## 3. Preprocessors

Vite supports common preprocessors when the matching package is installed. For Sass, install sass, then import a .scss file:

~~~scss
$space: 1rem;

.panel {
  padding: $space;
  border-radius: 0.5rem;

  &:focus-within {
    outline: 2px solid royalblue;
  }
}
~~~

The source is Sass; the browser receives CSS. A preprocessor can offer variables, nesting, or functions, but modern CSS also has native custom properties and other capabilities. Use a preprocessor when its features help the project, not because every stylesheet needs one.

## 4. PostCSS

PostCSS is a tool for transforming CSS with plugins. A project may use it for autoprefixing, CSS nesting, or other processing. PostCSS is distinct from Sass: they solve overlapping but different transformation needs and may be used together.

Inspect the actual PostCSS configuration and installed plugins before assuming a feature is active. Configuration is often discovered from a PostCSS config file. Avoid enabling multiple plugins that perform the same transform without a reason.

## 5. CSS, URLs, and production

Vite processes URL references in CSS, including relative image or font references. Use a source import for assets that should be part of the module graph, or use a public asset when it should keep a stable path. See the asset chapter for the difference.

In production, CSS may be extracted and split based on how modules are used. A code-split JavaScript feature can have its CSS loaded when that feature is loaded. Do not assume that every CSS file becomes one global stylesheet.

## 6. Troubleshoot styles

- Confirm the stylesheet is actually linked or imported.
- Check the browser Network panel for a failed CSS request.
- Inspect computed styles to see whether another selector overrides yours.
- Confirm the class name matches the CSS module export.
- Check the terminal for a missing preprocessor package or syntax error.
- Restart after editing build configuration.

## Exercises

### Exercise 1: Load a stylesheet
What is one valid way to load src/style.css from a Vite project?

**Answer:** Link it from HTML with a valid path or import it from a JavaScript module with import './style.css'.

### Exercise 2: CSS module
Why might styles.card be safer than a global class name card?

**Answer:** CSS modules scope the generated class to the module, reducing collisions with unrelated styles.

### Exercise 3: Sass dependency
A .scss import fails because Sass is not installed. What should you do?

**Answer:** Add the Sass package using the project's package manager, then restart the dev server. Confirm the installed Vite version supports the documented integration.

## Challenges

### Challenge 1: Build a card
Create a Card.module.css stylesheet and a component that imports and applies its card class.

**Sample answer:** Define .card in the CSS module, import the styles object in the component, and set the element class to styles.card. Verify it in the browser inspector.

### Challenge 2: Choose a CSS tool
A tiny project only needs a few colors and spacing values. Should it add Sass immediately?

**Answer:** Not necessarily. CSS custom properties may be enough. Add a preprocessor when the project's syntax or architecture benefits from it.

## Key takeaways
- CSS can be linked from HTML or imported from JavaScript.
- CSS modules provide scoped class names.
- Preprocessors require their package and add syntax beyond native CSS.
- PostCSS uses plugins to transform CSS and should be configured deliberately.
- Inspect requests, computed styles, and terminal errors to debug styling.

## References
- [Vite: CSS Features](https://vite.dev/guide/features#css)
- [Vite: CSS Pre-processors](https://vite.dev/guide/features#css-pre-processors)
- [MDN: CSS](https://developer.mozilla.org/en-US/docs/Web/CSS)
- [Sass: Documentation](https://sass-lang.com/documentation/)
