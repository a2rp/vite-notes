# 33. Advanced Recipes and Capstone Project

## Goals
- Combine Vite fundamentals into a small complete application.
- Practice assets, CSS, modules, environment values, and lazy loading.
- Build, preview, and deploy to a subdirectory.
- Use a checklist to review quality before publishing.

## Capstone: a small recipe explorer

Build a static recipe explorer with a search form, recipe cards, a detail panel, and a saved-items list. Use plain JavaScript or a framework you already know. Keep the first version small enough to finish.

### Step 1: Create the project

Scaffold a vanilla Vite project, install dependencies, and inspect package.json. Keep the starter scripts. Organize source like this:

~~~text
src/
├── main.js
├── data/recipes.js
├── features/search.js
├── features/details.js
├── styles.css
└── assets/recipe-placeholder.svg
~~~

### Step 2: Add semantic HTML

Create a page title, main landmark, search form, results section, and a live status region for results. Label the search input. Use buttons for actions and links for navigation.

Example status element:

~~~html
<p id="status" role="status" aria-live="polite"></p>
~~~

### Step 3: Add a small data module

~~~js
export const recipes = [
  { id: 'soup', name: 'Simple soup', minutes: 25, tags: ['warm', 'easy'] },
  { id: 'salad', name: 'Garden salad', minutes: 15, tags: ['fresh', 'easy'] }
];
~~~

Keep rendering separate from data filtering. Write a small function that takes a list and a query and returns matching recipes. Pure functions are easier to test.

### Step 4: Import CSS and an asset

Import styles.css from main.js. Import the placeholder SVG as a module asset and use the resulting URL in created image elements. Add alt text that describes the useful image content; if an image is purely decorative, use empty alt text.

Do not put user-provided text directly into innerHTML. Create elements and assign textContent to avoid treating query text as markup.

### Step 5: Add search behavior

Read the form input on submit, filter the recipe list, render the results, and update the status message. Handle an empty search by showing all recipes. Do not reload the page when the form submits.

### Step 6: Lazy-load details

Load detail rendering only when a user opens a recipe:

~~~js
const details = await import('./features/details.js');
details.showRecipe(recipe, detailContainer);
~~~

Show a loading message while the module loads, and catch errors. The production build can place this code in a separate chunk.

### Step 7: Add an environment value carefully

If the app calls a public API, use a clearly named public base URL variable. Do not place an API secret in a VITE_ variable. Restart Vite after editing an env file, and test the variable in the production build.

### Step 8: Build and test

Run the project's lint, type-check, and test scripts if configured. Run npm run build and preview the result. Test search, empty results, keyboard navigation, direct page load, and mobile layout.

### Step 9: Deploy below a path

Configure Vite's base for the target path and configure any router accordingly. Build and test under that path. Confirm CSS, imported SVG, and lazy chunks request the correct URLs.

## Suggested tests

Example unit tests for filtering could check:
- a matching name returns the recipe;
- a tag can match if the feature supports tags;
- an empty query returns all items;
- case differences do not change the result;
- no match returns an empty list.

**Sample answers:** Searching for soup returns Simple soup; searching for a missing term returns an empty array; an empty query returns both sample recipes.

## Exercises

### Exercise 1: Add a recipe
Add a recipe object with a unique id, a name, preparation time, and tags. Render it in the results.

**Answer:** Add the object to recipes and ensure the render function uses its fields. Keep the id unique so saved-item behavior can refer to it reliably.

### Exercise 2: Empty results
What should the interface show when a search finds no recipes?

**Answer:** A clear message such as “No recipes found,” not an empty blank panel. Update the status region so assistive technology can announce the result.

### Exercise 3: Asset choice
Should the placeholder SVG be imported from source or placed in public?

**Answer:** Import it when a component uses it and you want Vite to process the dependency. Public is reasonable if it needs a stable exact URL.

## Challenges

### Challenge 1: Save favorites
Add a favorite toggle that works with the keyboard and visibly communicates its state.

**Sample answer:** Use a real button with an accessible name and aria-pressed state, update the saved IDs in application state, and render the current state. If persisting to localStorage, read it only in browser code and validate stored data.

### Challenge 2: Production quality pass
Build, preview, and inspect the app at its configured deployment path. Check failed requests, console errors, labels, focus, and initial JavaScript size.

**Sample completion:** All routes and assets load under the base path; search works by keyboard; no private credentials are shipped; optional detail code loads only when requested.

### Challenge 3: Replace local data with an API
Add a loading state, an error state, and input validation. Do not expose private credentials in client code.

**Sample answer:** Call a public or backend endpoint, show progress, handle non-success responses, and display a retry option. Keep authorization secrets in a server component.

## Capstone review checklist

- [ ] Project setup and package scripts are documented.
- [ ] App renders semantic HTML and supports keyboard use.
- [ ] Source assets and public files are placed intentionally.
- [ ] Imports and filename casing are correct.
- [ ] Environment values are public by design; secrets remain server-side.
- [ ] Tests, type checks, lint, build, and preview pass where configured.
- [ ] Deployment base and route fallback are verified.
- [ ] Errors and empty/loading states are understandable.
- [ ] Generated output is not manually edited.

## Key takeaways
- A project is a connected workflow, not just a build command.
- Keep data, rendering, styles, and loading boundaries understandable.
- Add accessibility and security as part of the feature, not afterward.
- Verify the production build and its actual deployment path.
- Measure performance and keep the smallest useful scope.

## References
- [Vite: Getting Started](https://vite.dev/guide/)
- [Vite: Static Asset Handling](https://vite.dev/guide/assets)
- [Vite: Build Guide](https://vite.dev/guide/build)
- [MDN: Form validation](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms/Form_validation)
- [W3C: Forms Tutorial](https://www.w3.org/WAI/tutorials/forms/)
