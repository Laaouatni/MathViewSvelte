# MathViewSvelte
![Repository views](https://visitor-badge.laobi.icu/badge?page_id=Laaouatni/MathViewSvelte)

MathViewSvelte is a small Svelte component experiment that turns a text arithmetic expression into a visual, two-dimensional layout. Instead of evaluating the expression, it displays its structure: additions and other non-division operations are arranged in rows, while division is drawn as a stacked fraction.

The project is useful as a learning exercise in parsing arithmetic into a tree and rendering that tree recursively with Svelte components. It is not a calculator, a symbolic algebra system, or a full-featured mathematical typesetting library.

## Example

```svelte
<script>
  import MathView from "mathview-svelte";
</script>

<MathView value="(1+1/(1/2+1/(3+1/(1/4+1/5))))" />
```

The repository's original example rendering is preserved here:

![Nested arithmetic displayed with MathViewSvelte](https://user-images.githubusercontent.com/87947051/215276401-f7c36458-cabf-4134-a018-d10a62a3c2df.png)

## How it works

1. `Math.svelte` accepts an expression string through its `value` prop and passes it to `mathToJson`.
2. `mathToJson.js` tokenizes and parses the expression into nested operation objects. It uses operator precedence, parentheses and unary signs to build the tree; it does not use JavaScript `eval`.
3. `Math.svelte` chooses a column layout for a division at the root and a row layout for other root operations.
4. `MathRow.svelte` and `MathColumn.svelte` recursively render child operations. Division is presented vertically with a horizontal rule; other operations are shown in sequence with their operator.
5. `MathCard.svelte`, `Number.svelte` and `Operation.svelte` provide the basic presentation and styling.

## Supported expression syntax

The parser recognizes numeric literals, parentheses, unary `+` and `-`, and the binary operators `+`, `-`, `*` and `/`. It accounts for the conventional precedence of multiplication and division over addition and subtraction. Numeric tokens support decimal notation; scientific notation is not a documented or fully handled input format.

The expression must be syntactically valid and should be provided as a string. This is a deliberately small parser and renderer: it does not calculate results, simplify expressions, support variables or functions, or provide a general-purpose LaTeX/MathML output format.

## Install and Tailwind setup

The original README documents installing the package with `npm i mathview-svelte`. Its components rely on Tailwind CSS utility classes, so a SvelteKit consumer needs Tailwind configured and must include the package's Svelte files in Tailwind's content scan. With the Tailwind 3 configuration used by this project, add the dependency glob:

```js
// tailwind.config.cjs
module.exports = {
  content: [
    "./src/**/*.{html,js,svelte,ts}",
    "./node_modules/**/*.svelte"
  ],
  theme: {
    extend: {}
  },
  plugins: []
};
```

Install Tailwind in the consuming SvelteKit project using the [Tailwind CSS SvelteKit guide](https://tailwindcss.com/docs/guides/sveltekit). The package metadata and README reflect an older SvelteKit/Svelte/Tailwind toolchain; compatibility with current framework versions is not guaranteed.

## Develop this repository

The Svelte package source and demo app are in [`MathView/`](MathView/):

```bash
cd MathView
npm install
npm run dev
```

The demo page in `src/routes/+page.svelte` renders the nested-fraction example. Build the package with:

```bash
npm run build
```

The build script runs SvelteKit synchronization and `svelte-package`. The project has no test script.

## Project history

The commit history shows a focused burst of work in January 2023:

- **Expression layout experiments (January 24):** Began with one-dimensional addition, moved to nested/multidimensional additions, then added division and refined the recursive display. The commits titled “finished” mark milestones in that exploration, not a claim that the library covers all mathematical notation.
- **Packaging and build correction (January 27):** Moved the parser into the library source structure after a production-build issue, and fixed an operation-layout bug where the root expression was always treated as a row.
- **Documentation and presentation (January 28–29):** Added package-use instructions, corrected repository metadata, and refined hover/active visual styling.

That progression is the project's main story: exploring how to convert a simple expression into structured data, render nested operations recursively, and make the result work as a Svelte package build.

## License

This project is distributed under the MIT License. See [`LICENSE`](LICENSE).
