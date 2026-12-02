# Debugging React Apps — overview

Udemy lectures 126–131 + Coding Exercise 20. These are explanation files only. The practice is
in the Udemy exercise and in every bug you hit from now on.

## The one idea underneath all of it

There are two kinds of bug, and each kind needs a different tool:

| Kind | What you see | Tool |
|------|--------------|------|
| **Crash** | a red error, and the app stops or a part goes blank | **read the error message**: it says *what* broke and *where* |
| **Logical error** | no error, but the screen shows the wrong thing | **look at the real values** at runtime: debugger, `console.log`, React DevTools |

Strict Mode helps with both. It makes some hidden bugs show up early, while you develop,
before a user finds them.

This unit links to everything before it. Most bugs you'll debug are your own known weak spots:
`undefined` from `.find()`, a prop name that doesn't match, `event.target.value` being a string,
a mutated array. Debugging is how you *find* them when you can't spot them by reading.

## The folders

| # | Folder | Lecture | One line |
|---|--------|---------|----------|
| 0 | Error Messages | 128 | The first line says what, the stack trace says where. Find *your* file in it. |
| 1 | Browser Debugger | 129 | Pause the code on a line and read the real values. |
| 2 | Strict Mode | 130 | In development, React runs each component twice so impure code shows itself. |
| 3 | React DevTools | 131 | See the component tree with each component's props and state, and edit them live. |

## The debugging order

1. **Is there an error?** Read it (folder 0).
2. **No error, wrong output?** Find where the value first goes wrong. Use the DevTools to see which
   component holds the wrong prop or state (folder 3). Then use breakpoints or `console.log` in
   that component to see which line makes it wrong (folder 1).
3. **Something happens twice, or more each time?** Something is being changed during render (folder 2).
