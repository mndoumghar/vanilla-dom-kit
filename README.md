# vanilla-dom-kit

Lightweight DOM helpers for projects built with plain JavaScript. Work with regular browser DOM elements—without a component system, virtual DOM, or framework dependency.

## Installation

Install the package from npm:

```bash
npm install vanilla-dom-kit
```

## Quick start

Import the helpers directly from the package:

```js
import { h, appendChildren, hide, show } from "vanilla-dom-kit";

const app = document.querySelector("#app");

if (!app) {
  throw new Error('Could not find the "#app" element.');
}

const message = h("p", {
  className: "message",
  text: "Ready to go.",
});

const button = h(
  "button",
  {
    type: "button",
    onClick: () => {
      if (message.hidden) {
        show(message);
        button.textContent = "Hide message";
      } else {
        hide(message);
        button.textContent = "Show message";
      }
    },
  },
  "Hide message",
);

appendChildren(app, [message, button]);
```

The helpers return and operate on native DOM elements. You can continue using browser APIs such as `textContent`, `classList`, and `addEventListener`.

## API

### `h(tag, props = {}, children = [])`

Creates an element with `document.createElement()`.

```js
const card = h(
  "article",
  {
    className: "card",
    dataset: { itemId: "42" },
    onClick: () => console.log("Card clicked"),
  },
  h("h2", { text: "A simple card" }),
);
```

Supported props:

| Prop | Behaviour |
| --- | --- |
| `className` | Sets the element's `className`. |
| `dataset` | Copies the provided values to `element.dataset`. |
| `onEvent` | Adds an event listener when the value is a function. For example, `onClick` or `onInput`. |
| `text` | Appends a text node. |
| Any other key | Sets an HTML attribute with that name. A value of `true` creates an empty attribute. |

Props with a value of `null`, `undefined`, or `false` are skipped. The optional `children` argument is appended after the text provided through the `text` prop.

### `appendChildren(parent, children)`

Appends one child or an array of children to `parent`.

- DOM nodes are appended as nodes.
- Other values are converted to text.
- `null`, `undefined`, and `false` are skipped.

```js
appendChildren(list, [
  h("li", { text: "First item" }),
  "Plain text",
  h("li", { text: "Second item" }),
]);
```

### `setChildren(element, children)`

Removes the current child nodes, then appends the new content.

```js
setChildren(list, [
  h("li", { text: "Updated item" }),
]);
```

### `clear(element)`

Removes every child node, including text nodes.

```js
clear(list);
```

### `show(element)` and `hide(element)`

Set the element's native `hidden` property to `false` or `true`.

```js
hide(message);
show(message);
```

## Development

Clone the repository and install the development dependencies:

```bash
git clone https://github.com/mndoumghar/vanilla-dom-kit.git
cd vanilla-dom-kit
npm install
npm test
```

Tests use Vitest and jsdom.

## Project structure

```text
src/
  index.js       Public exports
  element.js     Element creation
  children.js    Child management
  visibility.js  Visibility helpers

tests/
  element.test.js
  children.test.js
  visibility.test.js
```

## Requirements

The helpers expect a browser DOM, including `document` and `Node`.
