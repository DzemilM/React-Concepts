# React DevTools (lecture 131)

## The one idea

The browser's Elements tab shows the **DOM**: `div`s, `li`s and `button`s. Your components are not in it.
React DevTools adds tabs that show the **component tree**: `App` → `UserInput` → `Results`, with
the **props and state** of each one. When the screen is wrong, this tells you which component
holds the wrong value.

## Installing

Install the browser extension **React Developer Tools** (Chrome Web Store / Firefox Add-ons).
After that, two new tabs appear in DevTools on any React page: **⚛️ Components** and **⚛️ Profiler**.
(StackBlitz: open the preview in its own tab if the tabs don't show up.)

## The Components tab

Click a component in the tree, and the right panel shows:

- **props**: what the parent passed. Here you can see a name mismatch: the parent passed `product`,
  so `product` is the prop that shows, while the child reads `item`, which isn't there.
- **hooks**: its state. `useState` values show as **`State`**, numbered in the order they're
  called. React doesn't know your variable names, only the order.
- **rendered by**: the parent chain that rendered this component.

Useful buttons:

- **Select-element picker** (top-left arrow): click something on the page to jump to the
  component that rendered it.
- **Search** box: find a component by name in a big tree.
- **Edit values**: double-click a prop or state value and type a new one. The component re-renders
  with that value. This is good for testing "what does this look like when the list is empty?"
  without clicking through the app.

## The Profiler tab (short)

Record, use the app, then stop. It shows which components re-rendered and how long each took.
It's for performance questions, which aren't the focus yet.

## Which tool when

| Question | Tool |
|----------|------|
| Which component has the wrong value? | React DevTools → Components |
| Which line makes it wrong? | Breakpoint / `console.log` in that component |
| What does this look like with state X? | React DevTools → edit state |

## Check yourself

1. You have three `useState` calls in a component. How does DevTools label them, and why?
2. A card shows "undefined" for the price. How do you check, without changing code, whether the
   prop even arrived?
3. Why can't the Elements tab answer "what state does `Cart` have"?

<details><summary>Answers</summary>

1. As `State`, `State`, `State`, in the order they're called. React tracks hooks by call order, not
   by variable name.
2. Select the card in the Components tab and look at its props. If the price isn't there, the bug is
   in the parent, where the prop is passed or misnamed.
3. The Elements tab shows only the DOM that was produced. Components and their state don't exist
   in the DOM.

</details>
