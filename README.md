1) What is JSX, and why is it used?

JSX (JavaScript XML) is a syntax extension for JavaScript that lets you write markup that looks like HTML directly inside your JavaScript. React uses JSX because it makes UI code more declarative, readable, and maintainable, keeping structure (markup) and behavior (logic) together in components. Build tools convert JSX into plain JavaScript the browser can run.


2) What is the difference between State and Props?

State: Internal, mutable data owned by a component. It changes over time (e.g., input value, toggles) and triggers re-renders when updated.

Props: External, read-only data passed down from a parent to a child component. They configure a component but can’t be changed by the receiving component.


3) What is the useState hook, and how does it work?

useState lets functional components hold state. You give it an initial value; it returns a pair: the current state and a setter function. Calling the setter schedules a re-render with the new state. State updates are batched and asynchronous, and you can update based on the previous value using a callback form.


4) How can you share state between components in React?

Lift state up to the closest common parent, then pass data and callbacks down via props.

Use Context API for app-wide or deeply nested sharing without prop drilling.

Adopt state management libraries (e.g., Redux, Zustand, Recoil, Jotai) for complex or cross-cutting state.

For sibling communication, both read/write the lifted state via the common parent.


5) How is event handling done in React?

Events are attached with camelCase props (e.g., onClick, onChange) and handled by functions you pass to those props.

React normalizes events for cross-browser consistency.

Handlers typically update state, trigger side effects, or call parent callbacks passed via props.