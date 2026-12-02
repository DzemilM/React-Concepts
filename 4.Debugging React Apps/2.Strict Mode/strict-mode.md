# React's Strict Mode (lecture 130)

## The one idea

A component must be **pure**: the same props and state always give the same JSX, and rendering
**changes nothing outside the component**. Strict Mode checks this in a blunt way. **In
development it runs every component function twice.** A pure component gives the same result
both times, so you see nothing. An impure one shows the bug right away.

## Turning it on

It's a component that wraps your app, usually in `main.jsx` / `index.js`:

```jsx
import { StrictMode } from 'react';

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

- It renders **nothing visible**. It's only a check.
- It works **only in development**. In the production build it does nothing and costs nothing.
- You can wrap only part of the tree, but wrapping all of `<App />` is the normal choice.

## The bug it catches

An array that lives **outside** the component and gets pushed to **during render**:

```jsx
const results = [];                       // outside: created once, shared by every render

function Results({ input }) {
  calculateResults(input, results);       // pushes rows into that shared array
  return <ul>{results.map(...)}</ul>;
}
```

Every render adds rows to the *same* array, so the list keeps growing. Without Strict Mode you'd
only notice after a few renders. With it, the **first** render already shows every row twice, and
a duplicate-key warning appears.

The fix: create the array **inside** the component, so each render starts fresh. The render now
changes nothing outside the component.

The same rule you learned in State applies here: **never mutate during render**. Strict Mode is
how React makes you notice when you do.

## Side effects you'll notice

- **`console.log` inside a component prints twice.** That's Strict Mode, not a bug. React DevTools
  shows the second log greyed out.
- Later, in the effects unit: Strict Mode also runs effects twice (setup → cleanup → setup). It's
  the same idea, testing that your code survives being repeated.

## Check yourself

1. Your `console.log('render')` prints twice on load. Is your app broken?
2. Does Strict Mode slow down your app for real users?
3. Why does running a component twice expose the `results` bug above?

<details><summary>Answers</summary>

1. No. In development, Strict Mode runs each component twice on purpose.
2. No. It only works in development and does nothing in production.
3. The array is outside the component, so both runs push into the same array. A pure component
   would give the same result twice. This one doubles its rows.

</details>
