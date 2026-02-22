In Chocola, everything you build is a component. A component is a combination of HTML, CSS, and JavaScript logic that gets compiled and rendered into your app automatically. Components make your app modular, reusable, and easier to maintain.

Each component is just a JS module that exports three things:

1. `body` – the HTML template.
2. `styles` – the CSS for the component (optional).
3. `script` – the JS logic that runs for the component (optional).

```js
// Chocola supports importing HTML and CSS directly
import HTML from "path/to/body.html";
import CSS from "path/to/styles.css";

function RUNTIME(self, ctx) {
  // isolated component logic
}

// export your component
export default function Counter() {
  return {
    body: HTML,
    styles: CSS,
    script: RUNTIME
  }
}
```

* `HTML` is your markup.
* `CSS` is your styling.
* `RUNTIME` is the behavior for your component.
* `ctx` is an object to store state that persists across renders.
* `self` is the root DOM element of the component.

Once exported, Chocola automatically injects your component into the <app> element of your index.html. You can create as many components as you want, and each one stays isolated and reusable.

> Tip: Every component must have a `body`. `styles` and `script` are optional.

---

## HTML Templates

HTML templates are pieces of HTML that follow Chocola’s syntax. They can contain bindings to insert dynamic content:

```html
<div>
  <button title={title}>{text}</button>

  <div class="main">
    <div class="number">${count}</div>
  </div>
</div>
```

Chocola supports two types of bindings:
* {var} → evaluated once before the component renders (one-time substitution).
* ${var} → reactive binding: automatically updates in the DOM whenever the variable’s value changes.

---

## Scoped CSS

CSS imported into a component is scoped to that component:

```css
button {
  /* this will only affect <button> elements in this component */
  color: chocolate;
}
```

> Chocola ensures that styles don’t leak between components.

---

## JS RUNTIME

The `RUNTIME` function runs when the component is rendered. It receives:
* `self` → the root DOM element of the component.
* `ctx` → an object to store and update state.

```js
function RUNTIME(self, ctx) {
  // Access the button inside this component
  const button = self.querySelector("button");

  button.addEventListener("click", () => {
    // Any ${count} binding in the HTML updates automatically
    ctx.count++;
  });
}
```

---

### Previus
**[Getting Started](https://github.com/sad-gabi/chocola/wiki/Getting-Started)**

### Next
**[Using Components](https://github.com/sad-gabi/chocola/wiki/Using-Components)**