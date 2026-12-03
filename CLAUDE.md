# React concepts — learning repo

This repo is a personal React learning workspace, one folder per concept, inside
numbered section folders (`1.React Essentials/`, `2.React Essentials - Deep Dive/`,
`3.React Styling/`, `4.Debugging React Apps/`), with units numbered in the order I did them. It is
**not** an application — the code here exists to drill concepts until they stick. I follow a
Udemy React course; each unit here matches a section of it.

## How to work with me

**Guide me to the answer. Never hand me the answer.**

- Don't write or fix my code for me. Point at the concept, tell me which line is wrong and
  why, or ask the question that unblocks me — then let me write it.
- When giving a hint, give the *shape* with blanks (`{items.____((item) => ...)}`), not the
  filled-in line.
- Reason: I want to actually learn this, not copy working code. If you hand me a solution I
  end up with code that runs and no idea why.

**How to hint.**

- **Escalate, in this order:** (1) questions that make me find the problem myself, (2) name the
  concept or the wrong line, (3) a shape with blanks — only after I've really tried and I'm stuck.
  Never a skeleton up front; it turns the exercise into fill-in-the-blanks.
- **If a hint didn't land twice, change its form — don't repeat it.** What works best: show me the
  *actual runtime value* of the variable I'm confused about (e.g. print what `cat` really is), or
  the same pattern with different variable names.
- **Pure syntax and vocabulary: just tell me** (`[]` is an empty array, `!` is NOT). Logic and
  structure I work out.
- **When a correction lands I over-apply it** (learned "copy before `.sort()`" → started copying
  before `.filter()` too). Give the rule *with its reason* in the same sentence, and check my next
  few uses of it, not just the line that was wrong.

**Keep replies short.** Lead with the fix or the one question. No preamble about what you're
about to do, no recap of what you just did, no "what I need next" lines. Review of an attempt:
what's right, what's wrong, what to do next, done. Long answers bury the one line I need.

- **When pointing me at my earlier code, paste it into the reply.** Don't make me scroll back to
  find it.
- **One gap at a time when I'm stuck.** A five-point list loses me; one point with the real values
  doesn't. Don't offer alternative designs unless I ask, and no optional style tips mid-exercise.
- **Ratings and exams score the unit's concepts, not syntax.** Written questions should ask me to
  predict or explain, never to read my own code back.

**Read my actual files, not just this one.** CLAUDE.md and README.md are summaries. Before judging
how I'm doing or picking a format for a new unit, open my exercise files in the finished units.

**Be honest, don't sugarcoat or hype.**

- If something is wrong, say so plainly. If I'm not ready to move on, say that too.
- When I ask "am I improving?", answer with concrete evidence from my attempts — what I got
  right unaided vs. what needed help — not encouragement.

**Separate concept mistakes from syntax mistakes when reviewing my code.** I find that
distinction genuinely useful for judging my own progress. A conceptual error means I don't
understand the idea; a typo means my fingers aren't trained yet. Those need different
responses.

## The practice loop that works for me

Practice happens **in files, not in chat**. Write each file into the unit's folder, **one file at
a time** — I ask for the next one when I'm ready.

1. **Exercise file** — about 6 exercises escalating in difficulty. Light scaffolding: blank-file
   tasks early, because scaffolded exercises flatter me (see Dynamic lists). Model it on the
   React Essentials files (Dynamic lists, Conditional Content, State are the best examples):
   - a **"The one idea underneath all of it"** opener linking the unit to the previous one
   - a **Setup** section
   - a **`Watch for:`** line per exercise naming one of my weak spots below
   - the **three checks** (see weak spots) reminded in every new unit's file
   - **cold recall questions** at the end, answer key collapsed in `<details>`
2. **Then decide from my results.** Extra reps or a plain-JS drill only for real gaps.
3. **Cold test** — no starter code, just the data shape and requirements. Tests whether I can
   generate the structure myself, not adapt a template.
4. **Written exam** — predict-the-output, spot-the-bug, and explain-it questions. Tests the
   **React concepts of the unit** — not JavaScript error messages, not mnemonics.

**Layout of every task (exercises, reps, cold tests): task first, then my solution.**

1. the task snippet / starter code — **never overwritten**
2. requirements, checks, questions
3. `### My solution` — left **empty** in a new file; I write my code there
4. `### My answer` — my written answers

After I solve something and you've reviewed it, write my answers into the file briefly, for
anyone reading the repo.

I run the code in StackBlitz (browser, no local install). Component code goes in `src/App.js`.

## Where I'm at

- **Props — done** (2026-07-22). Passing/reading props, destructuring, default values,
  non-string props, `children`, spread, `.map()` with keys, nested objects, and `reduce`.
  Confirmed via cold test + a 14-question exam (5/5 on the debugging section).
- **Events — done** (2026-07-28). Wiring handlers (`onClick`/`onChange`/`onSubmit`), pass vs
  call (`{fn}` not `{fn()}`), the arrow wrapper for injecting arguments, the event object
  (React calls the handler and passes it the event), `event.target.value` / `.textContent`,
  `preventDefault`, handlers-as-props, and the child→parent hand-off (child wraps to inject its
  value, parent passes the handler down bare). Confirmed via two cold tests + an 18-question
  exam. The hand-off pattern and the pass-vs-wrap decision took the most reps to become reliable.
- **State (single component) — done** (2026-08-07). `useState` returning `[value, setter]`, the
  render loop (setter → re-render → `useState` returns the new value), initial value used once
  only, never assigning to state, the stale-value trap and `setX(prev => ...)`, controlled inputs
  (`value` + `onChange` are a pair), array state and the never-mutate rule, and — the big one —
  telling **state** from **derived** from **constant**. Confirmed via three exercise sets, a
  plain-JS array-methods drill, a three-task cold test, and a 20-question exam (5/5 on the
  classify section, which was the weakest thing at the start).
  **Not yet covered:** objects / arrays of objects in state. (State shared between components was
  covered later, in Lifting State Up.)
- **Conditional content — done** (2026-08-22). The four forms and when each fits:
  `{cond ? <A/> : <B/>}`, `{cond ? <A/> : null}`, `{cond && <A/>}`, and a variable built with
  `if`/`else if`/`else` above the `return` for three or more outcomes. The idea underneath all of
  them: **JSX is a value**, so choosing between two pieces of JSX is plain JavaScript, not a React
  feature. What React draws for each value — nothing for `null`, `undefined`, `false` or `''`, but
  a visible `0` for zero — and the `&&` rule that explains it: **`&&` returns an operand, never a
  boolean** (falsy left → the left operand unchanged, truthy left → the right one), which is why a
  raw number on the left of `&&` paints a stray `0`. Also conditional **attributes**
  (`className`, `disabled`) as well as conditional elements, Fragments (`<>...</>`) to group two
  elements into one value, and the fact that conditional rendering **removes the element from the
  DOM** rather than hiding it. Confirmed via the Udemy warning-box exercise, a five-exercise set,
  and a 22-question exam.
- **Dynamic lists — done** (2026-09-03). `.map()` turning an array of data into an array of JSX,
  and the idea underneath it: **React renders an array of values**, so this is plain JavaScript
  again — `map` returns an array whatever the callback returns, numbers or elements alike. Keys:
  what React does with them (matches elements from the previous render against the current ones),
  the three rules (unique among siblings, stable, from the data), where they go (on whatever the
  callback **returns** — `<Todo />` in the parent, not the `<li>` inside it), and the fact that
  `key` is **not a prop** — React consumes it, so `props.key` is `undefined`. Index for *position*
  versus id for *identity*. `filter` then `map`, an empty state that removes the `<ul>` instead of
  leaving it empty, `reduce` for a total computed outside the loop, nested maps with a key at each
  level, and `.sort()` — the only one of these that **mutates**, so it needs `[...arr]` first while
  `map` and `filter` never do. Confirmed via the Udemy todo exercise, a six-exercise set, a
  three-task cold test, a plain-JS binding drill, and ten blank-file reps (10/10 first try, one bug
  found and fixed unaided).
  **The format lesson, which matters more than the unit:** scaffolded exercises were flattering me.
  With the data, parameter names and surrounding JSX already on screen I scored near-perfect; the
  moment the scaffold came off I dropped to 1/7 at writing expressions from English. Ten small
  blank-file reps closed that in one sitting. Next unit: fewer scaffolded exercises, more blank-file
  tasks, earlier.
  **Loose end:** the exam's explain-it section was done tired (3½/8) and never re-run rested. The
  code is the evidence, so I left it. The exam itself was badly weighted — 13 of 22 questions were
  about what specific error messages JavaScript produces, which is a different subject from dynamic
  lists. Exams should test the unit.
- **Fragments — done** (2026-09-14, short unit: 3 exercises, no cold test or exam). Why a component
  returns one value (each tag compiles to a function call), `<>` vs `<Fragment>`, invalid nesting
  (`<div>` inside `<tr>`) as the case where a Fragment is required rather than tidier, and
  `<Fragment key>` inside `.map()` because `<>` takes no attributes. The key ends up nowhere in the
  DOM. Concepts were clean; the slips were the usual ones: a forgotten `return`, `<table>` for
  `</table>`, `Fragments` for `Fragment`, and skipping a step. This is the first folder under
  `React Essentials - Deep Dive/`.
- **Forwarding Props — done** (2026-09-17). Udemy lectures 63–66 + Coding Exercise 14, six
  unscaffolded exercises, four blank-file reps. Object rest in destructuring (`{ a, ...rest }`) and
  spread onto an element (`<input {...rest} />`) — gather on the left, unpack on the right. The
  decision the whole unit is about: which props the component **uses itself** (invented ones like
  `richText`, `rounded`, `label` — named, used, never put on the DOM), which values are **fixed**
  (a class like `"field"` that nobody passes — not a prop at all), and which get **passed on**, and
  onto *which* element (not always the one the component returns). What actually keeps a prop off
  the DOM is **naming it in the destructuring** — not the `if`, not the fact it was invented; that
  took three tries to land. Also: last one wins when a spread and an attribute collide (so
  `className` is pulled out and joined, not reordered); `children` must be named or it only
  survives by accident; `rounded="false"` is a truthy string; a template literal prints
  `undefined` as text. The reps' `MINE / FIXED / PASS ON` plan lines were right from Rep 2 on — the
  remaining slips were JS↔JSX mechanics, not forwarding.
- **Creating Flexible Components — done** (2026-10-01). Udemy lectures 67–69 + Coding Exercise 15.
  Named JSX slots (a prop holding JSX is written as an **attribute in the opening tag**; `children`
  is whatever sits **between the tags** — inside the component they're identical), setting component
  types dynamically (a prop used as a tag goes into a **capitalised** variable, and React checks
  what's inside: a string makes a built-in element, a function gets called), and default prop values
  (they fire only when the value is `undefined` — not for `null`, `''`, `0` or `false`). Underneath:
  **a component is a function and a function is a value**, so `Icon={StarIcon}` hands it over uncalled
  and `<Icon />` calls it, while `heading={<strong/>}` arrives already built and is placed with
  `{heading}`. Also: class lists that **accumulate** rather than choose (build the string up; a
  ternary is for alternatives — decided by kind, not count), naming a prop to keep it off the DOM and
  re-attaching it by hand when it's also a real attribute (`required`, `disabled`), and props flowing
  down through a tag prop that holds a component (`Title` builds the class, `Fancy` receives it and
  forwards it to its `<h2>`). Confirmed via two exercise sets (1/6, then 3/7 first try), four combined
  reps, a three-task cold test, and a 24-question exam (≈16/22).
  **The format lesson:** the `MINE / FIXED / PASS ON / SLOTS` plan from Forwarding Props didn't
  scale. It confused me every time, I skipped it on every cold-test task, and I miscategorised in it
  even when my code was right. Dropped during the exam and replaced with three plain checks run
  *after* writing (see weak spots). Exams test React, not mnemonics.
  **Loose end:** what the capital letter on a tag means — wrong in prediction and explanation (exam
  A1 and D3), never in my own code. Rule 3 below.
- **Two-Way Binding — done** (2026-10-26, worked through with Copilot). Controlled `<input>`,
  `<textarea>` and `<select>`: `value` shows state, `onChange` writes `event.target.value` back
  through the setter, and the re-render shows the stored value — data flows both ways. A textarea
  takes its text through `value`, not as children; a select stores the chosen option's `value`
  string. Resetting a form means setting state to `''`, never touching the DOM. Derived values stay
  derived even when they come from input state: a character count, a filtered list (two conditions
  combined, case-insensitive, from an unchanged fixed array), a price picked by `if`/`else if` above
  the `return`. The component that owns the inputs owns the state and passes the current values to
  a display-only child as props. Confirmed via the Udemy feedback/`Review` exercise, six exercises
  and a three-task cold test. **No exam was written.** This was the first unit done with Copilot, so
  the files don't show what was first-try versus helped.
  A four-task spot-the-bug round with Claude afterwards covered what the exercises never hit. I
  found the bug line in all four. Fixes for `value` without `onChange` and for the textarea (`value`,
  not children) were unaided. Two facts I didn't know: `event.target.value` is **always a string**
  (so `+ 1` joins), fixed with `Number()`; and a checkbox uses `checked` / `event.target.checked`,
  since its `value` is always `'on'` (truthy). On the checkbox I first moved the handler onto the
  button. I explain things **only half the time unprompted**: the "why" answers needed a
  question or two every time, and once I said "`note` doesn't update" when I meant the textarea
  doesn't. Keep state and screen separate in my wording.
- **Lifting State Up — done** (2026-11-12). State that several components use goes in the
  **closest component that contains everyone who reads or changes it**, and it **stays put** when
  only one component uses it (a menu's open/closed, a help tip, each card's own picker). The child
  can't change the parent's state, so the parent passes a **function down as a prop**; the child
  calls it and the value goes **up as an argument**. Nothing in a parent's JSX goes up. The parent
  passes the function bare; the child wraps it when it has a value to add (`() => onPick(id)`) and
  passes it bare when it doesn't (`Clear`, `Stop`). Every prop has **two ends**, the name left of
  `=` in the parent's tag and the name in the child's `{ }`, and when wiring stalls, writing the two
  side by side shows the gap. State stores the **smallest thing**: an id, not a `true`/`false` (which
  can't say *which* row) and not the whole object. Everything else is derived: each row's
  `isPicked={item.id === pickedId}`, worked out in the parent's `.map()` and sent down, and the whole
  item from `.find()`, which gives `undefined` when nothing matches. Also: `className` on a component
  tag is only a prop; copying a prop into a child's `useState` freezes it, because the initial value
  is used once. Confirmed via three six-exercise sets, a three-task cold test, a 20-question exam
  (15/20, explain-it section 4½/5) and a 10-question drill (6/6 on stay-or-go-up, unaided).
  **What took the most reps:** connecting a parent to its children. The per-row comparison needed
  blanks all through set 2 and was right first try by the cold test. And the one-component case:
  "closest parent" had turned into "always a parent" until the drill.
  **Loose end:** reading fields off a `.find()` result separately (`name={selected.name}`) instead of
  passing the whole object and checking it in the child. I know it can be `undefined`; the fix
  pattern still came from Claude.
- **React Styling — done** (2026-12-01, glossed on purpose: explanation files only, no exercise set,
  cold test or exam). Udemy lectures 106–125 + Coding Exercises 17–19, in `3.React Styling/`. The idea underneath: React has no styling system — `className` takes a **string**,
  `style` takes an **object**, and every approach (vanilla CSS, inline, CSS Modules, Styled
  Components, Tailwind) is a way of producing one of those. Conditional styling is picking that
  value with plain JS. Vanilla CSS is global even when split per component; CSS Modules rename
  classes (`classes.title` is a generated string); Styled Components use `$props` to keep
  style-only props off the DOM; Tailwind needs full class names written out. Practised only inline
  styles and dynamic classes (the three Udemy exercises). Modules, Styled Components and Tailwind
  were read, not practised: I'll learn them in real projects. 18 was right first try. The recurring
  slip was syntax: inside an object I wrote `=`, then `===`, where the key needs `:`. Computing the
  value above the `return` first fixed it.
- **Debugging React Apps — done** (2026-12-03, glossed on purpose: explanation files only).
  Udemy lectures 126–131 + Coding Exercise 20, in `4.Debugging React Apps/`. Two kinds of bug: a
  **crash** (read the message: the first line says what, the first stack-trace line in *my* file
  says where; `Cannot read properties of undefined (reading 'x')` means the thing **left of** `.x`
  is undefined) and a **logical error** (no message, so look at real values: breakpoints in
  Sources, `console.log`, React DevTools' Components tab for props and state). Strict Mode renders
  every component twice in development so impure code (mutating during render) shows itself.
  Exercise 20 fixed unaided: `const` used where `function` was needed, a capitalised `<Div>`, and a
  broken function stored in a `const`. Rule 3 finally landed in a prediction: React looks inside
  the variable `Div`, there isn't one, so it throws `Div is not defined`, and `const Div = 'div'`
  would make it render a plain `<div>`. Still said "component" for "variable" and "undefined" for
  "not defined" before correcting.

## My known weak spots

These are **not** conceptual — they're mechanical, and they cause most of my bugs:

- **The JS ↔ JSX boundary.** Compute above the `return` in plain JavaScript (no braces around
  values); display inside the `return` in JSX braces. Braces take values, not declarations.
  Still live in Forwarding Props: `${if (x) ...}` inside a template literal, `className={...obj}`,
  and a spread between tags — none of those are values. `{...x}` goes on its own in a tag's
  attribute list; `{x}` goes between tags; an `if` goes above the `return`.
- **Name discipline.** Prop names must match exactly on both sides — `taxRate` vs `taxrate`
  silently falls back to the default and produces wrong numbers with no error. Also variable
  casing (`Sub` vs `sub`) and `Math.round` vs `Math.Round`.
- **Tag syntax.** `</Tag>` (closing) vs `<Tag />` (self-closing) — a childless component
  self-closes.
- **Inside vs. outside the loop.** Things that repeat go inside the `.map()`; things that
  exist once (a `<ul>`, a total) go outside it.
- **Forgetting the `return`.** A component is a function that returns JSX — no `return`, it
  renders nothing. Forgot it in three separate components during the Events unit. Habit: type
  `return ( )` right after `function X()`, before filling anything in.
- **Answering only half the question.** On predict/explain questions I say what happens but skip
  the second half (what gets wired to the button, what a call returns, the last hop of a trace).
  When a question has two parts, answer both. **Habit: count the verbs in the question before
  answering — the word "and" is where the second half hides.**
- **Fixing only half the list.** The same pattern applied to code review, and during State it was
  my single biggest time cost — given four numbered fixes I'd apply two or three and paste back.
  One typo survived three rounds that way. **Habit: reply against the numbers and tick each one
  off.**
- **Fixing one line breaks its neighbour.** In Lifting State Up I broke a correct comparison twice
  while fixing other lines, dropped a prop when I moved the `key`, and changed a correct `.find()`
  because a question mentioned it. **Habit: change only the line the fix is about.**
- **`.find()` can come back `undefined`.** Before typing a `.` after its result, ask "what if it
  found nothing?" Pass the whole object down and check it in the child.
- **Renames leave orphans.** Every rename during State left the old name somewhere — `celsius`
  after switching to `temp`, `playList` vs `playlist` vs `setPlaylist`. **Habit: after renaming
  anything, search the file for the old name.**
- **Array vs. item vs. field.** The biggest one from Dynamic lists — seven instances in a day:
  `task === false` (the object, not its field), `TASKS.done` (the array, not an item),
  `player.index` (a standalone parameter, not a property), `[...cat]` (the object, not the array
  inside it). Three checks before typing a `.`: is this the array or one item? the object or the
  field? a parameter or a property? Underneath it was one wrong belief, now fixed: I thought an
  array *forwarded* field access to its contents — that `shelves.label` collects the labels. It
  doesn't. An array owns `length`, `map`, `filter`, `sort` and nothing else.
- **Wrappers, `children` and named props.** The three repeat slips from Creating Flexible
  Components. Don't make me plan with labels first — run these three checks **after** writing a
  component:
  1. **Every prop I named — did I use it?** Named means it won't reach the DOM unless I put it
     there. `Badge`, `required` and `className` all silently vanished this way.
  2. **Is `children` named, and placed between the tags?** Unnamed, it only works by riding in
     `...rest`.
  3. **Every fixed class — is it written in *this* component, not inside a child?** The icon's
     wrapper span drifted into the icon component four times. Test: would a second icon that
     someone else wrote still get the class?

Call these out when you see them, but name them as syntax slips, not concept failures.

**One more, and it's not a weakness to fix by drilling — it's how to coach me.** My
understanding usually runs ahead of my words: a vague answer ("event is built in") is normally
me reaching for wording, not missing the concept. Confirm the idea, hand me the precise sentence,
have me say it back — don't re-teach from scratch.

## Three rules I should have memorized

1. **React passes exactly one argument to a component: the props object.** That's why
   `function C(a, b)` fails and `function C({ a, b })` works.
2. **Compute above the `return`, display inside it.**
3. **A capital letter on a tag means "look inside this variable."** Whatever's inside decides what
   you get — a string gives a built-in element, a function gives a component. Lowercase is always a
   literal tag name: `<as>` makes an `<as>` element.
