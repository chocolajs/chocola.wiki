To get your first Chocola app up and running, follow these steps:

## 1. Set up your directory

```
my-app/
├── src/
│   ├── lib/
│   │   └── html/
│   ├── styles/
│   └── index.html
├── chocola.config.json
├── chocola.server.js
└── index.js
```

## 2. Install Chocola

```sh
npm install chocola
```

## 3. Create a `chocola.config.json` config file

```json
{
  "bundle": {
    "srcDir": "/src",
    "outDir": "/dist",
    "libDir": "/lib",
    "emptyOutDir": true
  },
  "dev": {
    "hostname": "localhost",
    "port": 3000
  }
}
```

## 4. Create `index.js`
```js
import { app } from "chocola";
import path from "path";
import { fileURLToPath } from "url";

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

app.build(__dirname);
```

## 5. Create `chocola.server.js`
```js
import { dev } from "chocola";
import path from "path";
import { fileURLToPath } from "url";

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

dev.server(__dirname);
```

## 6. Initialize your index page
Write something in your `src/index.html` index page.
Remember to include an `<app>` element! That's where Chocola will apply its magic.
For now, let's write something like this:
```html
<html>
  <head>
    <title>My Chocola App</title>
  </head>

  <body>
    <app>
      Hello World!
    </app>
  </body>
</html>
```

---

Now you’re all set! Run node `chocola.server.js` to see your app in the browser. Next, we’ll learn how Chocola components work.

---

### Previus
**[Home](https://github.com/sad-gabi/chocola/wiki)**

### Next
**[Chocola Components](https://github.com/sad-gabi/chocola/wiki/Chocola-Components)**