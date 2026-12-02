# Coding Exercise 19 — Dynamic Styles

This comes at the end of the Tailwind section, but the task is about inline styles.

## Task

Apply an inline style (through the `style` prop) to `<p>Style me!</p>`:

- Initially → `color: white`
- First click on the button → `color: red`
- Next click → back to `color: white`

The button **toggles** between the two: white ⇄ red.

## Starter code (`App.js`)

```jsx
import React from 'react';

// don't change the Component name "App"
export default function App() {
  return (
    <div>
      <p>Style me!</p>
      <button>Toggle style</button>
    </div>
  );
}
```

### My solution

```jsx
import { useState } from 'react';

export default function App() {

const [ isRed, setIsRed] = useState(false);
const color = isRed ? "red" : "white";

function toggle() {
  setIsRed(!isRed)
}

  return (
    <div>
      <p style={{color : color}}>Style me!</p>
      <button onClick={toggle}>Toggle style</button>
    </div>
  );
}
```

### My answer

The state is a boolean `isRed` that starts as `false`, and the click flips it. The color string is
**derived** above the `return` (`isRed ? "red" : "white"`), not stored in state. The style object
puts it under the `color` key: `{{ color: color }}`, where the left `color` is the CSS property name
and the right `color` is my variable.

Where I got stuck: writing the ternary straight inside the style object. I kept writing `===` or
`=` where the object needs `:`. Computing the value above the `return` first made it click.
