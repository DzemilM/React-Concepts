# Understanding React error messages (lecture 128)

## The one idea

An error message is not noise. It has two parts, and each part answers one question:

- **The first line tells you *what* went wrong.** Read it word by word.
- **The stack trace tells you *where*.** It is the list of function calls under the first line.

## Where to find it

- The **browser console**: F12 → Console. In StackBlitz, use the console panel under the preview.
- An **error overlay** on the page itself: Vite and StackBlitz show the error over the app.
- **Red** = an error. That code stopped running.
  **Yellow** = a warning. The app still runs, but something is wrong (a missing `key`, for example).

## Reading the stack trace

```
Uncaught TypeError: Cannot read properties of undefined (reading 'name')
    at ProductCard (ProductCard.jsx:7:24)
    at renderWithHooks (react-dom.development.js:16305)
    at mountIndeterminateComponent (react-dom.development.js:20074)
    ...
```

- Most lines are React's own files (`react-dom...`). Skip them. The bug is almost never in React.
- Look for **the first line that names one of your files**: `ProductCard.jsx:7:24` means
  file `ProductCard.jsx`, line 7, column 24. Go there.
- The line it points to is where the program *crashed*. Sometimes the *cause* is earlier. For example,
  a parent passed `undefined` down, and line 7 only crashed because it used that value.

## The messages you'll meet most

### `Cannot read properties of undefined (reading 'name')`

The most common one. It does **not** mean "`name` is missing". It means **the thing to the left
of `.name` is `undefined`**. So `x.name` crashed because `x` is `undefined`.

Ask: *which variable is left of the dot, and why is it `undefined`?* Usually it is one of these:

- `.find()` found nothing: `const item = items.find(...)` → `item.name` crashes.
- An empty array: `results[0].value` when `results` is `[]`.
- A prop name that doesn't match: the parent passes `product=`, the child reads `{ item }`.

(`reading 'map'` is the same message: the thing before `.map` is `undefined`.)

### `x.map is not a function`

Something exists, but it's not an array. It might be an object, a string or a number. Check what
`x` really is.

### `ReferenceError: total is not defined`

The name doesn't exist where you used it. This is usually a typo, a missing import, or an orphan
left from a rename (`Total` vs `total`, or the old name after you renamed it).

### `Too many re-renders. React limits the number of renders to prevent an infinite loop.`

A setter is being **called during render** instead of passed:

```jsx
<button onClick={setCount(0)}>   // called while rendering → sets state → re-render → calls again...
<button onClick={() => setCount(0)}>   // passed: runs only on click
```

This is the pass-vs-call rule from Events.

### `Objects are not valid as a React child (found: object with keys {id, name})`

You put a whole object between tags, `<p>{product}</p>`. React can draw strings, numbers, JSX and
arrays of those, but not a plain object. You meant one of its fields, `{product.name}`.

### Warning: `Each child in a list should have a unique "key" prop.`

This is yellow, a warning. The list still renders. The fix is a `key` on whatever the `.map()`
callback returns.

## The silent one: no message at all

**A forgotten `return` shows no error.** The component returns `undefined` and React renders
nothing there. A blank space with no error in the console is a hint: check the `return`.

## Check yourself

1. The error says `Cannot read properties of undefined (reading 'price')`. What is `undefined`?
2. The stack trace lists ten lines and only the fourth is one of your files. Which line do you open?
3. Why does `onClick={setOpen(true)}` crash with "Too many re-renders"?

<details><summary>Answers</summary>

1. Whatever is to the left of `.price`. `price` itself was never reached.
2. The fourth one, your file. The lines from React's files are where React called your code, not
   where the bug is.
3. `setOpen(true)` is called during render. That causes a re-render, which calls it again, and so on
   with no end. Wrap it, `() => setOpen(true)`, so it only runs on click.

</details>
