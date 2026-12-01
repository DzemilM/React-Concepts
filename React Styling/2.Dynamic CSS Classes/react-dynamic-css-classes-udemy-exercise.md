# Coding Exercise 18 — Dynamic Styling with CSS Classes

## Task

Clicking the buttons changes the styling of the `h1`:

- "Yes" clicked → the `h1` gets the class `highlight-green`
- "No" clicked → the `h1` gets the class `highlight-red`
- Nothing clicked yet → the `h1` gets **no** class

Both classes are already defined in `index.css`.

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

### My solution

```jsx
import { useState } from 'react';

export default function App() {

const [ className, setClassName ] = useState(undefined);

function yes() {
  setClassName("highlight-green");
}

function no() {
  setClassName("highlight-red");
}

  return (
    <div id="app">
      <h1 className={className}>CSS is great!</h1>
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

The state holds the class name as a string and starts as `undefined`, so before any click React
leaves the `class` attribute off the `h1` completely. Each button sets the class name it needs, and
`className={className}` puts the current value on the `h1`. Right on the first try.
