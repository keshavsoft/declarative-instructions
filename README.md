# declarative-instructions

A versioned JSON catalog of instructions for assembling JSON UI specifications.

[![LIVE DOCS](https://img.shields.io/badge/LIVE-DOCUMENTATION-0284c7?style=for-the-badge)](https://keshavsoft.github.io/declarative-instructions/)
[![NPM](https://img.shields.io/badge/NPM-PACKAGE-CB3837?style=for-the-badge&logo=npm)](https://www.npmjs.com/package/declarative-instructions)
[![GITHUB](https://img.shields.io/badge/GITHUB-REPOSITORY-181717?style=for-the-badge&logo=github)](https://github.com/keshavsoft/declarative-instructions)

## The story

A renderer needs to know where to read values, which transformation to apply, which template to use, and where to place the result. This package records those decisions as data so a compatible consumer can inspect and execute them.

The package exports the V4 instruction catalog from its entry point ([src/index.js](src/index.js) → [src/v4/index.js](src/v4/index.js)). It does not run the instructions, own the input state, or mount browser DOM.

The V4 catalog covers table construction and features (`serial`, `search`, `options`), forms, selects, datalists, accordions, cards, lists, and menus. Entries can describe one operation or an ordered array of operations, and are paired with a sample `base` + `data` JSON payload ([src/v4/data.json](src/v4/data.json)).

## How an instruction describes work

The fields depend on the operation, but commonly include:

- <code>sourcePath</code> locates input values in the consumer’s state.
- <code>func</code> names the transformation to apply. A null function is used for direct template actions.
- <code>templateKey</code> selects a template from the spec catalog. Two-dimensional operations can name separate row and column templates.
- <code>destinationPath</code> identifies where the result is written. Static actions can also specify an action such as <code>push</code> or <code>unshift</code>.
- <code>skipIf</code> is an optional condition for skipping an operation when matching content already exists.

For example, the V4 body instruction reads row data and column metadata, builds table rows from two templates, and targets the table body:

```json
{
  "buildBody": {
    "type": "rowOnColumn",
    "narration": "Build table body",
    "sourcePath": {
      "rows": "$.data.data",
      "columns": "$.data.columns"
    },
    "destinationPath": {
      "jsonPath": "$..*[?@.attributes['data-role'] == 'table-body'].children"
    },
    "templateKey": {
      "rowKey": "buildBodyTr",
      "columnKey": "buildBodyCell"
    },
    "func": "rowOnColumn"
  }
}
```

## Use the catalog

```js
import instructions from "declarative-instructions";

const bodyInstruction = instructions.buildBody;
console.log(bodyInstruction);
```

The catalog is data for a consumer that understands this instruction contract. Execution and DOM rendering belong to other parts of an application.

## Data links (`docs/json/`)

All four JSON files in `docs/json/` are available as live URLs (click the copy icon on any code block to copy):

- **V4 Instructions** ([open](https://keshavsoft.github.io/declarative-instructions/json/v4/instructions.json))

```text
https://keshavsoft.github.io/declarative-instructions/json/v4/instructions.json
```

- **V4 Sample Data** ([open](https://keshavsoft.github.io/declarative-instructions/json/v4/data.json))

```text
https://keshavsoft.github.io/declarative-instructions/json/v4/data.json
```

## Install

Install from [npm (`declarative-instructions`)](https://www.npmjs.com/package/declarative-instructions):

```bash
npm install declarative-instructions
```

## License

MIT © KeshavSoft.
