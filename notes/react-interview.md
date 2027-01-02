# React Interview Notes

Core React concepts for placement interviews — components, props vs state, hooks, the virtual DOM and common questions with short answers.

## What React is
- A JavaScript **library** (not a full framework) for building user interfaces from small, reusable **components**.
- UI is **declarative**: you describe what the screen should look like for a given state, and React updates the DOM when state changes.
- Data flows **one way**: parent → child through props. This makes debugging predictable.

## Components and JSX
- A component is a function that returns JSX. Component names start with a capital letter.
- JSX looks like HTML but is JavaScript: use `className` instead of `class`, close every tag, and put expressions inside `{ }`.
- A component must return a single root element (or a fragment `<>...</>`).

## Props vs state
| Props | State |
| --- | --- |
| Passed from parent | Owned by the component |
| Read-only | Updated with the setter from `useState` |
| Like function arguments | Like local memory of the component |

- Never mutate state directly (`count++`); always call the setter (`setCount(count + 1)`) so React re-renders.
- **Lifting state up**: when two components need the same data, move the state to their nearest common parent and pass it down as props.

## Virtual DOM and keys
- React keeps a lightweight copy of the UI (virtual DOM), compares it with the previous copy (**diffing/reconciliation**), and updates only the changed parts of the real DOM.
- Lists need a stable, unique **`key`** per item so React can track which item changed, moved or was removed. Avoid using the array index as key when items can be reordered or deleted.

## Hooks (most asked)
- `useState` — local state: `const [count, setCount] = useState(0)`.
- `useEffect` — side effects (fetching data, subscriptions, timers). The dependency array controls when it runs: `[]` once on mount, `[x]` when `x` changes, no array on every render. Return a cleanup function for subscriptions/timers.
- `useRef` — a mutable value that does not trigger re-render; also used to access DOM elements.
- `useMemo` / `useCallback` — cache an expensive computed value / a function identity between renders. Use only when there is a real performance need.
- `useContext` — read shared data (theme, logged-in user) without passing props through every level (**prop drilling**).
- Rules of hooks: call hooks only at the top level of a component, never inside loops, conditions or nested functions.

## Controlled vs uncontrolled components
- **Controlled**: form value lives in React state (`value` + `onChange`) — React is the single source of truth.
- **Uncontrolled**: the DOM holds the value; read it with a ref when needed.

## Interview questions
1. Why use React over plain JavaScript? — Reusable components, declarative UI, efficient updates through the virtual DOM, huge ecosystem.
2. What is the difference between state and props? — Props are read-only data from the parent; state is internal data the component can update.
3. What does `useEffect` with an empty dependency array do? — Runs once after the first render (mount), like fetching initial data.
4. Why are keys important in lists? — They help React identify items during reconciliation, avoiding wrong re-renders and state mix-ups.
5. What is prop drilling and how do you avoid it? — Passing props through many layers; use Context, component composition, or a state library.
6. How do you fetch data in React? — `useEffect` + `fetch`/axios, store result in state, handle loading and error states.
7. What causes a component to re-render? — Its state changes, its parent re-renders, or a context it consumes changes.

## Practice tasks
- Build a counter with increment, decrement and reset using `useState`.
- Fetch a list of users from a public API and render it with proper keys, loading and error states.
- Make a controlled form (name, email) with simple validation messages.
- Split a small page into Header, Card and Footer components and pass data through props.

## Author

**Rishab Kumar (ezrishab)** — final-year BCA student at CIMAGE Professional College, Patna, Bihar (2024–2027), building with Flutter, Java, React and Python. Open to internships and entry-level IT roles.

- GitHub: https://github.com/ezrishab
- LinkedIn: https://www.linkedin.com/in/ezrishab/
- Instagram: https://www.instagram.com/ezrishab/
- Portfolio: https://ezrishab.github.io/
- Google Developer: https://g.dev/ezrishab
