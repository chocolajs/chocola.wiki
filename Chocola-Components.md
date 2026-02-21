In Chocola, everything you build is a component. A component is a combination of HTML, CSS, and JavaScript logic that gets compiled and rendered into your app automatically. Components make your app modular, reusable, and easy to maintain.

Each component is just a JS module that exports three things:

1. `body` – the HTML template.
2. `styles` – the CSS for the component.
3. `script` – the JS logic that interacts with the component.

Let’s build a simple counter component to see it in action.

## Create an HTML template

For this example, create `src/lib/html/counter.html`:

```html
<button>{text}</button>

<div class="main">
  <div class="number">${count}</div>
</div>
```

* Standard HTML with template variables.
* **Component static context**: `{var}` - rendered once at initialization.
* **Component dynamic context**: `${var}` - updates in real-time whenever the value changes.

## Create a scoped CSS

Create `src/lib/css/counter.css`:
```css
.main {
  font-size: 16px;
}
```

This CSS only affects the Counter component, keeping styles isolated.

## Set up your component

Create `src/lib/Counter.js`. Remember, Chocola requires **PascalCase** for component names:
```js
import HTML from "./html/counter.html";
import CSS from "./css/counter.css";

function RUNTIME(self, ctx) {
  self.querySelector("button").addEventListener("click", () => {
    ctx.count++;
  })
}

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
* `ctx` is an object to store state inside the component.

---

Once exported, Chocola injects your component into the `<app>` element in your `index.html`. You can add as many components as you like, and each one stays isolated and reusable.

> Tip: `styles` and `script` are optional, but every component must have a `body`.