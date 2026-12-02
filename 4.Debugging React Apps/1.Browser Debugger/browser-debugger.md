# The browser debugger & breakpoints (lecture 129)

## The one idea

A logical error has no message. The app runs but shows the wrong thing. To find it, **stop the
code on a line and look at the real values**. Don't guess what a variable holds. Check it.

## Setting a breakpoint

1. F12 → **Sources** tab (Chrome) / **Debugger** tab (Firefox).
2. **Ctrl+P** → type your file name (`UserInput.jsx`). Thanks to source maps you see your own JSX
   code, not the compiled output.
3. **Click the line number.** A blue marker appears. That's the breakpoint.
4. Use the app (type, click). When the code reaches that line, everything **pauses**.

Or write `debugger;` on a line in your code. It works the same way while DevTools is open.

> StackBlitz: if the preview's code is hard to find in Sources, open the preview in its own tab
> (the "open in new tab" button) and use DevTools there.

## While paused

- **Hover** over any variable to see its value.
- The **Scope** panel lists every variable in this function with its current value.
- The step buttons:

| Button | Key | What it does |
|--------|-----|--------------|
| Resume | F8 | Run until the next breakpoint. |
| Step over | F10 | Run this line and stop on the next one. |
| Step into | F11 | Go *inside* the function this line calls. |
| Step out | Shift+F11 | Finish this function and stop where it was called from. |

## The lecture's kind of bug

```jsx
function handleChange(inputId, newValue) {
  setUserInput((prev) => ({ ...prev, [inputId]: newValue }));
}
```

Later this is calculated: `initialInvestment + annualInvestment` gives `"1000" + 1200` →
`"10001200"`. No error, just wild numbers. Pause on that line and hover `initialInvestment`.
The value shows **with quotes**, `"1000"`. That's a string.

You already know the cause from Two-Way Binding: **`event.target.value` is always a string.**
The fix converts it where it comes in: `+newValue` or `Number(newValue)`.

The debugger didn't tell you the fix. It showed you the real value, and you knew what that meant.

## Debugger vs `console.log`

- `console.log('total', total)` is fast and fine for one value.
- Use the debugger when you don't yet know *which* value is wrong. One pause shows them all, and
  you can step line by line to see where a value first goes bad.
- Remove the `console.log`s and `debugger;` lines when you're done.

## Check yourself

1. You hover a variable and see `"5"`. What do the quotes tell you?
2. You're paused on a line that calls `calculateTotal(items)`. You want to see what happens inside
   it. Which button?
3. The screen shows a wrong total but no error. Why won't reading the console help?

<details><summary>Answers</summary>

1. It's a string, not the number 5. So `+` will join strings instead of adding.
2. Step into (F11).
3. A logical error throws nothing, so there's nothing in the console. You have to look at the values
   yourself.

</details>
