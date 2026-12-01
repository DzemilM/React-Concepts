# Coding Exercise 17 — Dynamic Styling with Inline Styles

## Task

Style the `h1` dynamically, with inline styles, depending on which button was pressed:

- "Yes" pressed → `color: "green"`
- "No" pressed → `color: "red"`
- Nothing clicked yet → `color: "white"`

Use exactly `"green"`, `"red"` and `"white"`, not hex codes or other shades.

The Udemy workspace doesn't support importing hooks directly. Use `import React from 'react'` and
call `React.useState()`.

## Starter code (`App.js`)

```jsx
function App() {
  return (
    <div id="app">
      <h1>CSS is great!</h1>
      <menu>
        <li>
          <button>Yes</button>
        </li>
        <li>
          <button>No</button>
        </li>
      </menu>
    </div>
  );
}

export default App;
```

`index.css` is given and stays untouched.

### My solution

```jsx
import { useState } from 'react';

export default function App() {
  const [ btnColor, setBtnColor ] = useState("white");

function yes() {
  setBtnColor("green");
}

function no() {
  setBtnColor("red");
}
  return (
    <div id="app">
      <h1 style={{color : btnColor}}>CSS is great!</h1>
      <menu>
        <li>
          <button onClick={yes}>Yes</button>
        </li>
        <li>
          <button onClick={no}>No</button>
        </li>
      </menu>
    </div>
  );
}
```

### My answer

The state holds the `h1`'s color and starts as `"white"`. Each button's handler sets the color, and
`style={{ color: btnColor }}` puts the current value on the `h1`. `style` takes an object, so the
outer braces are the JSX value and the inner braces are the object literal.

Mistakes along the way: I put `useState` and the handlers outside the component (concept: hooks
run inside the component), and wrote `color = btnColor` instead of `color: btnColor` (syntax).
