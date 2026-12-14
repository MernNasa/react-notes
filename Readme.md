# What is React JS?
React is a JavaScript library used to build Single Page Applications (SPA) by following a component-based architecture.
It was created by Facebook (Meta), released in 2013, and is open source.

# What are the features of react js?

1. Component-Based Architecture: The UI is divided into small, independent, reusable pieces called components.

2. Virtual DOM: A lightweight copy of the real DOM. React compares changes and updates only the changed part, which makes it fast.

3. JSX (JavaScript XML): Lets us write HTML-like code inside JavaScript.

4. One-Way Data Binding: Data flows in one direction, from parent to child, which makes the app predictable and easy to debug.

5. Reusable Components: Write a component once and use it in many places with different data.

6. Declarative UI: We describe what the UI should look like, and React handles how to update it.

7. Hooks: Special functions (useState, useEffect, etc.) that let functional components use state and other React features.

# What is Reconciliation Process in React js ?

Whenever state or props change, React creates a new Virtual DOM tree and compares it with the previous one using the diffing algorithm. It identifies the differences and updates only those parts in the real DOM. After the update, the new Virtual DOM is stored as the reference for the next comparison, and the old one is discarded.

# What is the diffing algorithm?
The algorithm React uses to compare two Virtual DOM trees and find the differences between them.

# What is React Fiber?
Fiber is React's reconciliation engine (introduced in React 16). It allows React to split rendering work into small chunks, pause and resume it, and prioritize important updates.

# What is the difference between Virtual DOM and reconciliation?
Virtual DOM is the lightweight copy of the real DOM. Reconciliation is the process of comparing Virtual DOM versions and updating the real DOM.

# What is a Component?
A component is a reusable building block of a React application that returns JSX.

# Component rules :
1. Component names must start with a capital letter (Welcome, not welcome)
2. A component must return JSX (or null)
3. Components are reusable and independent
4. Components can contain other components (nesting)
5. Components can receive data using props

# Types of Components
There are two main types of components in React:
1. Function Based Components
2. Class Based Components

# 1. Functional Components
A function based component is a plain JavaScript function that returns JSX. Since React 16.8, functional components can use state and lifecycle features through Hooks, so they are the recommended way to write components today.

# Key Points
1. Simple and short syntax
2. No this keyword
3. Uses Hooks for state and lifecycle
4. Easier to read, test, and reuse
5. Recommended by React today

# 2. Class Based Components
A class component is an ES6 class that extends React.Component and must have a render method that returns JSX. It manages state using this.state and uses lifecycle methods like componentDidMount.

# Key Points
1. Uses the class keyword and extends React.Component
2. Must have a render() method
3. Uses this.state and this.setState()
4. Uses lifecycle methods (componentDidMount, componentDidUpdate, componentWillUnmount)
5. Needs the this keyword (can be confusing for beginners)
6. Older approach, still supported but not recommended for new code


# Why must component names start with a capital letter?
React treats lowercase names as HTML tags (like div) and capitalized names as custom components.

# Which component type is recommended today?
Functional components with Hooks.

# What is a stateless component?
A component that has no state and only displays data received through props.

# What is the render() method in class components?
A required method that returns the JSX to be displayed on the screen.

# What is a pure component?
A component that re-renders only when its props or state actually change.

# Can a component return multiple elements?
Yes, but they must be wrapped in a single parent element or a Fragment (<>...</>).


## Simple Definition
- **FBC**: A component written using a **JavaScript function** that returns JSX.
- **CBC**: A component written using an **ES6 class** that extends `React.Component` and has a `render()` method.

## Comparison Table

| FBC (Function-Based) | CBC (Class-Based) |
|---|---|
| Written using a **function** | Written using a **class** |
| Called **stateless** (earlier) | Called **stateful** |
| **Hooks are supported** | **Hooks are not supported** |
| Lifecycle methods are **not available** (uses `useEffect` instead) | Lifecycle methods are **supported** |
| No `this` keyword | Uses `this` keyword |
| No `render()` method | `render()` method is required |
| Short and easy code | Longer code |
| Recommended today | Old approach |

## Note
Earlier, FBC was called stateless because it could not hold state. After **Hooks (React 16.8)**, FBC can also have state using `useState`.

## Interview Questions

### Q1. What is the difference between FBC and CBC?
FBC uses a function and Hooks. CBC uses a class and lifecycle methods.

### Q2. Which one is stateless and which one is stateful?
Traditionally, FBC is stateless and CBC is stateful. But with Hooks, FBC can also have state.

### Q3. Do FBCs support lifecycle methods?
Not directly. They use the `useEffect` Hook for the same purpose.

### Q4. Do CBCs support Hooks?
No, Hooks work only in functional components.

### Q5. Which one is recommended today?
FBC with Hooks.


## What is JSX?
JSX stands for **JavaScript XML** . It is a syntax extension of JavaScript that allows us to write HTML-like code inside JavaScript. Browsers cannot understand JSX directly, so Babel converts it into regular JavaScript before it runs.

## Why Do We Use JSX?
- Easy to read and write
- UI and logic stay in the same place
- Looks like HTML, so it is easy to learn
- Errors are caught early while compiling


## JSX Rules

### 1. Return only one parent element
```jsx
// Wrong
return (
  <h1>Hello</h1>
  <p>Welcome</p>
);

// Correct (wrap in a div or Fragment)
return (
  <div>
    <h1>Hello</h1>
    <p>Welcome</p>
  </div>
);
```
### 2. Use `className` instead of `class`
```jsx
<div className="box">Hello</div>
```
`class` is a reserved word in JavaScript.

### 3. Close every self closing tag
```jsx
<img src="logo.png" />
<input type="text" />
<br />
```

### 4. Use camelCase for attributes
```jsx
<button onClick={handleClick}>Click</button>
<label htmlFor="name">Name</label>

```

### 5. Use `{ }` (JSX Expression) to write JavaScript expressions
```jsx
const name = "Ravi";
<h1>Hello, {name}</h1>
<p>{2 + 3}</p>
```
### 6. Inline styles use an object
```jsx
<h1 style={{ color: "red", fontSize: "20px" }}>Hello</h1>
```
### 7. Component names start with a capital letter
```jsx
<Header />   // component
<div />      // HTML tag
```

## What Can Go Inside `{ }`(JSX Expression)?

| Allowed | Not Allowed |
|---|---|
| Variables | `if` / `else` statements |
| Function calls | `for` loops |
| Ternary operator | `switch` statements |
| Math operations | Declaring variables |
| `map()` | |


## JSX vs HTML

| JSX | HTML |
|---|---|
| `className` | `class` |
| `htmlFor` | `for` |
| `onClick` (camelCase) | `onclick` (lowercase) |
| All tags must be closed | Some tags can stay open |
| Must have one parent element | No such rule |
| Can use `{ }` for JavaScript | Cannot |


## Interview Questions

### Q1. What is JSX?
JSX is a syntax extension of JavaScript that lets us write HTML-like code inside JavaScript.

### Q2. Is JSX mandatory in React?
No. We can use `React.createElement()` directly, but JSX is easier and widely used.

### Q3. Can browsers understand JSX?
No. Babel converts JSX into regular JavaScript.

### Q4. Why do we use `className` instead of `class`?
Because `class` is a reserved keyword in JavaScript.

### Q5. Why should JSX have only one parent element?
Because a component can return only one element. We can wrap multiple elements in a `div` or a Fragment (`<>...</>`).

### Q6. What is a Fragment?
A Fragment (`<>...</>`) groups multiple elements without adding an extra node to the DOM.

### Q7. How do we write JavaScript inside JSX?
Using curly braces `{ }`.

### Q8. Can we use `if` / `else` inside JSX?
No. We use the ternary operator (`condition ? a : b`) or `&&` instead.

### Q9. What does Babel do?
Babel is a compiler that converts JSX and modern JavaScript into code browsers can understand.

### Q10. Is JSX HTML?
No. It looks like HTML, but it is JavaScript syntax with some differences.

## What is Conditional Rendering?
Conditional rendering in React is the process of displaying different UI elements or components based on a condition, such as state, props, or a variable. We use JavaScript operators like if/else, ternary operator, and logical AND (&&) to achieve it.

## Ways to Do Conditional Rendering

1. `if / else` statement
2. Ternary operator (`? :`)
3. Logical AND operator (`&&`)


## 1. if / else Statement
Used **outside the JSX** (before the `return`).

```jsx
function App() {
   const isLoggedIn=true; 
  if (isLoggedIn) {
    return <h1>Welcome back!</h1>;
  } else {
    return <h1>Please login</h1>;
  }
}
```

## 2. Ternary Operator (`condition ? true : false`)

Used **inside JSX**. Best for two options.

```jsx
function App() {
 const isLoggedIn=true;
   return (
    <div>
      {isLoggedIn ? <h1>Welcome back!</h1> : <h1>Please login</h1>}
    </div>
  );
}
```


## 3. Logical AND (`&&`)

Shows something **only if the condition is true**. If false, shows nothing.

```jsx
function App() {
const count =100
  return (
    <div>
      {count > 0 && <p>You have {count} new messages</p>}
    </div>
  );
}
```

## Comparison Table

| Method | When to Use | Where to Use |
|---|---|---|
| `if / else` | Simple conditions, early return | Outside JSX |
| Ternary `? :` | Two options (this or that) | Inside JSX |
| `&&` | Show something or nothing | Inside JSX |

## Key Points
- Conditional rendering = **show or hide UI based on a condition**
- We **cannot use `if / else` directly inside JSX**, so we use the ternary operator or `&&`
- Ternary is best for **two options**
- `&&` is best for **show or nothing**

### Interview Questions

### Q1.What is the difference between ternary and `&&`?**
Ternary handles two outcomes (true and false). `&&` handles only the true case and shows nothing when false.

### Q2. Can we use `if / else` inside JSX?**
No. Inside JSX we use the ternary operator or `&&`. We can use `if / else` outside JSX, before the `return`.


##  Which Data Types Can Be Rendered Inside JSX `{ }`?
## Simple Definition
Inside JSX curly braces `{ }`, React can **print strings, numbers, and arrays** directly. **Booleans, `null`, and `undefined` render nothing** (no error). **Objects cannot be rendered** and cause an error.

## Quick Table

| Data Type | Example | What Happens |
|---|---|---|
| **String** | `{"Hello"}` | Prints `Hello` |
| **Number** | `{25}` | Prints `25` |
| **Number 0** | `{0}` | Prints `0` |
| **Boolean** | `{true}` / `{false}` | Prints **nothing** |
| **null** | `{null}` | Prints **nothing** |
| **undefined** | `{undefined}` | Prints **nothing** |
| **Array** (of strings / numbers) | `{["A", "B", "C"]}` | Prints `ABC` (joined, no spaces) |
| **Array** (of JSX elements) | `{[<li>A</li>, <li>B</li>]}` | Renders each element |
| **Object** | `{{ name: "Ravi" }}` | **Error**: Objects are not valid as a React child |
| **Function** | `{() => {}}` | Prints nothing (warning in console) |

## 1. String (Prints)
```jsx
const name = "Ravi";
<h1>{name}</h1>
// Output: Ravi
```

## 2. Number (Prints)
```jsx
const age = 25;
<p>{age}</p>
// Output: 25

<p>{0}</p>
// Output: 0 (zero IS printed)
```

## 3. Boolean (Does NOT Print)
```jsx
<p>{true}</p>
<p>{false}</p>
// Output: (nothing, empty)
```

To display a boolean, convert it to a string:
```jsx
const isLoggedIn = true;

<p>{String(isLoggedIn)}</p>      // Output: true
<p>{isLoggedIn.toString()}</p>   // Output: true
<p>{isLoggedIn ? "Yes" : "No"}</p> // Output: Yes
```

## 4. null and undefined (Do NOT Print)
```jsx
<p>{null}</p>
<p>{undefined}</p>
// Output: (nothing, empty)
```

## 5. Array (Prints Items)

### Array of strings or numbers
```jsx
const fruits = ["Apple", "Mango", "Banana"];
<p>{fruits}</p>
// Output: AppleMangoBanana (no spaces or commas)
```

To show it nicely:
```jsx
<p>{fruits.join(", ")}</p>
// Output: Apple, Mango, Banana
```

### Array of JSX elements (most common, using `map()`)
```jsx
<ul>
  {fruits.map((fruit) => (
    <li key={fruit}>{fruit}</li>
  ))}
</ul>
```

### Array containing booleans or null
```jsx
<p>{[1, true, null, "A"]}</p>
// Output: 1A (true and null are ignored)
```

## 6. Object (Gives ERROR)
```jsx
const user = { name: "Ravi", age: 25 };

<p>{user}</p>
// Error: Objects are not valid as a React child
```

### Correct ways to display an object

**Print individual properties:**
```jsx
<p>{user.name}</p>
<p>{user.age}</p>
```

**Convert to a string with `JSON.stringify()`:**
```jsx
<p>{JSON.stringify(user)}</p>
// Output: {"name":"Ravi","age":25}
```

**Loop over the object:**
```jsx
{Object.entries(user).map(([key, value]) => (
  <p key={key}>{key}: {value}</p>
))}
```

## Interview Questions

### Q1. Which data types can be rendered directly in JSX?
Strings, numbers, and arrays (of strings, numbers, or JSX elements).

### Q2. What happens if we render a boolean in JSX?
Nothing is displayed. `true` and `false` are ignored by React.

### Q3. Why do `null` and `undefined` render nothing?
React treats them as "empty", so it skips them. This is useful for conditional rendering.

### Q4. What happens if we render an object directly in JSX?
React throws an error: "Objects are not valid as a React child".

### Q5. How can we display an object in JSX?
Access its properties (`user.name`), use `JSON.stringify(user)`, or loop through it with `Object.entries()`.

### Q6. How do we display a boolean value on the screen?
Convert it using `String(value)`, `value.toString()`, or a ternary like `value ? "Yes" : "No"`.

### Q7. Does React render `0`?
Yes. `0` is printed on the screen, unlike `false`, `null`, or `undefined`.

### Q8. How does React print an array of strings?
It prints each item one after another with no spaces or commas.

### Q9. Why do we use `map()` inside JSX?
To convert an array of data into an array of JSX elements, so each item can be rendered as UI.


# React Props: Notes

## What are props?

**Props** (short for *properties*) are the inputs you pass into a React component, the same way you pass arguments into a function. They let a parent component send data to a child component.

```jsx
function Greeting(props) {
  return <h1>Hello, {props.name}!</h1>;
}

// Usage
<Greeting name="Asha" />
```

Output: `Hello, Asha!`

### Destructuring (the common style)

```jsx
function Greeting({ name, age }) {
  return <p>{name} is {age} years old.</p>;
}

<Greeting name="Asha" age={25} />
```

## Why do we need props?

| Reason | Explanation |
|---|---|
| **Reusability** | One component can be used many times with different data. |
| **Dynamic content** | UI changes based on the values passed in, with no hard-coding. |
| **Parent → child communication** | Data flows down the component tree. |
| **Separation of concerns** | The component handles layout; the parent supplies the data. |
| **Easier testing and maintenance** | A component's output depends only on its inputs. |

### Example: reusability

```jsx
function Card({ title, description }) {
  return (
    <div className="card">
      <h2>{title}</h2>
      <p>{description}</p>
    </div>
  );
}

<Card title="React" description="A UI library" />
<Card title="Node" description="A JS runtime" />
```

Without props, you would have to write a separate component for every card.

## Key rules

1. **Props are read-only.** A component must never modify its own props (immutability).
2. **Data flows one way**: parent to child (unidirectional data flow).
3. Props can be **any JavaScript value**: strings, numbers, arrays, objects, functions, even other components.
4. Non-string values go inside curly braces: `age={25}`, `isActive={true}`.

## Special prop: `children`

Whatever you put between a component's opening and closing tags is available as `props.children`.

```jsx
function Box({ children }) {
  return <div className="box">{children}</div>;
}

<Box>
  <p>Anything can go here</p>
</Box>
```

## Default props

Default props are fallback values a component uses for a prop when the parent doesn't pass one (or passes undefined). They keep a component from breaking or showing undefined when an optional prop is missing.

```jsx
function Button({ label = "Click me" }) {
  return <button>{label}</button>;
}
```

### Things to remember

1. Defaults apply only when the prop is undefined. Passing null, 0, "", or false does not trigger the default.



## Passing functions as props

Children can notify the parent by calling a function it was given.

```jsx
function Child({ onSave }) {
  return <button onClick={onSave}>Save</button>;
}

function Parent() {
  const handleSave = () => alert("Saved!");
  return <Child onSave={handleSave} />;
}
```

## Props vs State

| | Props | State |
|---|---|---|
| Owned by | Parent component | The component itself |
| Mutable? | No (read-only) | Yes (via `setState` / `useState`) |
| Purpose | Pass data in | Manage data that changes over time |

## Quick summary

- Props = inputs to a component.
- They make components **reusable and dynamic**.
- They are **read-only** and flow **parent → child**.


## What is Hooks in React js
Hooks are special functions in React that let function components use features like state and lifecycle behavior, which previously only class components could use. They were introduced in React 16.8, and their names always start with use.

#### Types of Hooks in React js
1. In-built Hooks
2. custom hooks

### Rules of Hooks

1. Call hooks only at the top level, never inside loops, conditions, or nested functions.
2. Call hooks only from function components or custom hooks, not regular JavaScript functions.

#### 1. In-Built Hooks
Built-in hooks (also called inbuilt or predefined hooks) are the hooks that React itself provides, which you import directly from the react package.
The most commonly used
1. useState
2. useEffect
3. useContext
4. useRef
5. useMemo
6. useCallback
6. useReducer

#### 2. custom hooks
Custom hooks are JavaScript functions that you write yourself to reuse stateful logic across multiple components. Their names must start with use, and they can call built-in hooks

#### Why use custom hooks?

1. Reusability: write the logic once and use it in many components.
2. Cleaner components: move complex logic out of the UI code.
3. Separation of concerns: UI stays in the component, logic stays in the hook.
4. Easier testing and maintenance: logic lives in one place.

#### Rules

1. The name must start with use (for example, useFetch) so React can apply the Rules of Hooks.
2. Follow the Rules of Hooks: call hooks only at the top level of the function.
3. Each component that calls a custom hook gets its own separate state. Hooks share logic, not data.

#### 