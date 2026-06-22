# Complete React JS Course: Written Guide

This guide is designed for learners who prefer reading over watching videos. It covers all the essential topics found in a complete React JS course, including fundamentals, advanced hooks, routing, and Redux Toolkit, complete with practical code implementations and conceptual explanations.

---

## Table of Contents
1. [Introduction & Setup](#1-introduction--setup)
2. [JSX (JavaScript XML)](#2-jsx-javascript-xml)
3. [Components](#3-components)
4. [Props (Properties)](#4-props-properties)
5. [State & `useState` Hook](#5-state--usestate-hook)
6. [Handling Events](#6-handling-events)
7. [Conditional Rendering](#7-conditional-rendering)
8. [Lists and Keys](#8-lists-and-keys)
9. [Forms in React](#9-forms-in-react)
10. [`useEffect` Hook](#10-useeffect-hook)
11. [React Router DOM](#11-react-router-dom)
12. [Context API & `useContext`](#12-context-api--usecontext)
13. [Advanced Hooks (`useRef`, `useMemo`, `useCallback`)](#13-advanced-hooks)
14. [Redux Toolkit (RTK)](#14-redux-toolkit-rtk)
15. [Practical Project Implementation](#15-practical-project-implementation)

---

## 1. Introduction & Setup

### Concept
React is a JavaScript library for building user interfaces, primarily for single-page applications. It allows developers to create reusable UI components. React uses a Virtual DOM (a lightweight copy of the actual DOM) to improve performance by updating only the parts of the UI that have changed.

### Practical Implementation
To start a React project, the modern and fastest approach is using **Vite**.

**Command to set up a new project:**
```bash
npm create vite@latest my-react-app -- --template react
cd my-react-app
npm install
npm run dev
```
This creates a boilerplate React application and starts a local development server.

---

## 2. JSX (JavaScript XML)

### Concept
JSX is a syntax extension for JavaScript that looks similar to HTML. It allows you to write HTML elements in JavaScript and place them in the DOM. Under the hood, Babel compiles JSX into `React.createElement()` calls.

**Rules of JSX:**
1. Return a single root element (wrap multiple elements in a `<div>` or a Fragment `<> </>`).
2. Close all tags (e.g., `<img />`, `<br />`).
3. Use camelCase for HTML attributes (e.g., `className` instead of `class`, `htmlFor` instead of `for`).

### Practical Implementation
```jsx
function App() {
  const name = "React Developer";
  
  return (
    // Fragment used to wrap multiple elements
    <>
      <h1 className="heading">Hello, {name}!</h1>
      <p>Welcome to the React Course.</p>
      <img src="/logo.png" alt="Logo" />
    </>
  );
}
```

---

## 3. Components

### Concept
Components are the building blocks of any React application. A component is a JavaScript function or class that optionally accepts inputs (props) and returns a React element that describes how a section of the UI should appear.

Currently, **Functional Components** are the standard way to write React components.

### Practical Implementation
```jsx
// Header Component
function Header() {
  return <header><h1>My Website</h1></header>;
}

// Main App Component
function App() {
  return (
    <div>
      <Header />
      <main>
        <p>This is the main content area.</p>
      </main>
    </div>
  );
}
```

---

## 4. Props (Properties)

### Concept
Props are arguments passed into React components. They are how components talk to each other. Data flows **downwards** from a parent component to a child component. Props are **read-only** (immutable); a child component cannot modify the props it receives.

### Practical Implementation
```jsx
// Child Component accepting props
function UserCard(props) {
  return (
    <div className="card">
      <h2>{props.name}</h2>
      <p>Age: {props.age}</p>
    </div>
  );
}

// Parent Component passing props
function App() {
  return (
    <div>
      <UserCard name="Alice" age={25} />
      <UserCard name="Bob" age={30} />
    </div>
  );
}
```
*Note: You can also destructure props: `function UserCard({ name, age }) { ... }`*

---

## 5. State & `useState` Hook

### Concept
State represents data that changes over time and affects what is rendered on the screen. Unlike props, state is managed **inside** the component. 
To add state to a functional component, we use the `useState` hook. It returns an array with two elements: the current state value, and a function to update it.

### Practical Implementation
```jsx
import { useState } from 'react';

function Counter() {
  // Declare a state variable named "count", initialized to 0
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>You clicked {count} times</p>
      {/* Updating state using the setter function */}
      <button onClick={() => setCount(count + 1)}>
        Click me
      </button>
    </div>
  );
}
```

---

## 6. Handling Events

### Concept
Handling events with React elements is very similar to handling events on DOM elements, but with syntactic differences:
- React events are named using camelCase, rather than lowercase (e.g., `onClick` instead of `onclick`).
- You pass a function as the event handler, rather than a string.

### Practical Implementation
```jsx
function ButtonClicker() {
  const handleClick = (message) => {
    alert("Button clicked! Message: " + message);
  };

  return (
    <button onClick={() => handleClick("Hello World")}>
      Show Alert
    </button>
  );
}
```

---

## 7. Conditional Rendering

### Concept
In React, you can create distinct components that encapsulate behavior you need. Then, you can render only some of them, depending on the state of your application. You can use JavaScript operators like `if`, the ternary operator (`condition ? true : false`), or logical AND (`&&`).

### Practical Implementation
```jsx
function Greeting({ isLoggedIn }) {
  // Using Ternary Operator
  return (
    <div>
      {isLoggedIn ? <h1>Welcome back!</h1> : <h1>Please sign in.</h1>}
      
      {/* Using Logical AND for conditional rendering without an 'else' */}
      {isLoggedIn && <button>Logout</button>}
    </div>
  );
}
```

---

## 8. Lists and Keys

### Concept
To render multiple components from an array of data, use the JavaScript `map()` function. 
When rendering lists, each item needs a special string attribute called a `key`. Keys help React identify which items have changed, are added, or are removed. Keys should be unique among siblings (usually IDs from your data).

### Practical Implementation
```jsx
function TodoList() {
  const todos = [
    { id: 1, text: "Learn React" },
    { id: 2, text: "Build a Project" },
    { id: 3, text: "Get a Job" }
  ];

  return (
    <ul>
      {todos.map((todo) => (
        <li key={todo.id}>{todo.text}</li>
      ))}
    </ul>
  );
}
```

---

## 9. Forms in React

### Concept
Forms in React are typically implemented as **Controlled Components**. This means form data is handled by the React component's state rather than the DOM. The input value is bound to the state, and every change to the input updates the state.

### Practical Implementation
```jsx
import { useState } from 'react';

function SimpleForm() {
  const [inputValue, setInputValue] = useState('');

  const handleSubmit = (e) => {
    e.preventDefault(); // Prevent page reload
    alert(`Submitted name: ${inputValue}`);
  };

  return (
    <form onSubmit={handleSubmit}>
      <label>
        Name:
        <input 
          type="text" 
          value={inputValue} 
          onChange={(e) => setInputValue(e.target.value)} 
        />
      </label>
      <button type="submit">Submit</button>
    </form>
  );
}
```

---

## 10. `useEffect` Hook

### Concept
The `useEffect` hook allows you to perform side effects in functional components. Side effects include data fetching, manual DOM manipulations, or setting up subscriptions/timers.
It runs after the component renders. 
- **No dependency array**: Runs after every render.
- **Empty dependency array `[]`**: Runs only once after the initial render (on mount).
- **With dependencies `[dep1, dep2]`**: Runs when the component mounts, and whenever `dep1` or `dep2` changes.

### Practical Implementation
```jsx
import { useState, useEffect } from 'react';

function DataFetcher() {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    // Fetch data when component mounts
    fetch('https://jsonplaceholder.typicode.com/posts/1')
      .then(response => response.json())
      .then(json => {
        setData(json);
        setLoading(false);
      });
      
    // Optional Cleanup function (runs on unmount)
    return () => {
       console.log("Component unmounted");
    };
  }, []); // Empty array ensures this runs only once

  if (loading) return <p>Loading...</p>;

  return (
    <div>
      <h2>{data.title}</h2>
      <p>{data.body}</p>
    </div>
  );
}
```

---

## 11. React Router DOM

### Concept
React Router DOM is the standard routing library for React. It allows you to navigate between different components without reloading the browser, creating a Single Page Application (SPA) experience.

### Practical Implementation
*First, install it: `npm install react-router-dom`*

```jsx
import { BrowserRouter, Routes, Route, Link } from 'react-router-dom';

function Home() { return <h2>Home Page</h2>; }
function About() { return <h2>About Page</h2>; }

function App() {
  return (
    <BrowserRouter>
      <nav>
        <Link to="/">Home</Link> | <Link to="/about">About</Link>
      </nav>
      
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="*" element={<h2>404 - Not Found</h2>} />
      </Routes>
    </BrowserRouter>
  );
}
```

---

## 12. Context API & `useContext`

### Concept
Context provides a way to pass data through the component tree without having to pass props down manually at every level (avoiding "Prop Drilling"). It is useful for global data like themes, authentication status, or user language.

### Practical Implementation
```jsx
import { createContext, useContext, useState } from 'react';

// 1. Create Context
const ThemeContext = createContext();

function App() {
  const [theme, setTheme] = useState('light');

  return (
    // 2. Provide Context Value
    <ThemeContext.Provider value={{ theme, setTheme }}>
      <Toolbar />
    </ThemeContext.Provider>
  );
}

function Toolbar() {
  return <div><ThemedButton /></div>;
}

function ThemedButton() {
  // 3. Consume Context Value
  const { theme, setTheme } = useContext(ThemeContext);

  return (
    <button 
      onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}
      style={{ background: theme === 'light' ? '#fff' : '#333', color: theme === 'light' ? '#000' : '#fff' }}
    >
      Toggle Theme (Current: {theme})
    </button>
  );
}
```

---

## 13. Advanced Hooks

### `useRef`
**Concept**: Returns a mutable object that persists for the full lifetime of the component. Changing the `.current` property does NOT trigger a re-render. Useful for accessing DOM elements directly or storing previous state values.

```jsx
import { useRef } from 'react';

function FocusInput() {
  const inputEl = useRef(null);
  const onButtonClick = () => {
    inputEl.current.focus(); // Directly access the DOM node
  };
  return (
    <>
      <input ref={inputEl} type="text" />
      <button onClick={onButtonClick}>Focus the input</button>
    </>
  );
}
```

### `useMemo` & `useCallback`
**Concept**: Both are used for performance optimization. 
- `useMemo` caches the result of an expensive calculation.
- `useCallback` caches a function definition so it isn't recreated on every render (useful when passing functions to optimized child components).

```jsx
import { useMemo, useCallback, useState } from 'react';

function Optimizer({ a, b }) {
  const [count, setCount] = useState(0);

  // Re-calculates ONLY when 'a' or 'b' changes
  const expensiveResult = useMemo(() => {
    let sum = 0;
    for(let i=0; i<1000000; i++) sum += a + b;
    return sum;
  }, [a, b]);

  // Function reference remains same unless 'a' changes
  const handleClick = useCallback(() => {
    console.log("A is:", a);
  }, [a]);

  return <div>{expensiveResult}</div>;
}
```

---

## 14. Redux Toolkit (RTK)

### Concept
Redux Toolkit is the official, recommended way to write Redux logic. It simplifies store setup, reduces boilerplate, and provides utilities like `createSlice` which automatically generates action creators and reducers. Redux is used for global state management in large applications.

### Practical Implementation
*First, install: `npm install @reduxjs/toolkit react-redux`*

**1. Create a Slice (`counterSlice.js`)**
```javascript
import { createSlice } from '@reduxjs/toolkit';

const counterSlice = createSlice({
  name: 'counter',
  initialState: { value: 0 },
  reducers: {
    increment: state => {
      state.value += 1; // RTK uses Immer under the hood, allowing "mutation"
    },
    decrement: state => {
      state.value -= 1;
    },
    incrementByAmount: (state, action) => {
      state.value += action.payload;
    }
  }
});

export const { increment, decrement, incrementByAmount } = counterSlice.actions;
export default counterSlice.reducer;
```

**2. Configure the Store (`store.js`)**
```javascript
import { configureStore } from '@reduxjs/toolkit';
import counterReducer from './counterSlice';

export const store = configureStore({
  reducer: {
    counter: counterReducer,
  },
});
```

**3. Provide the Store to React (`main.jsx`)**
```jsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import { Provider } from 'react-redux';
import { store } from './store';
import App from './App';

ReactDOM.createRoot(document.getElementById('root')).render(
  <Provider store={store}>
    <App />
  </Provider>
);
```

**4. Use Redux State and Actions in Components (`App.jsx`)**
```jsx
import { useSelector, useDispatch } from 'react-redux';
import { increment, decrement, incrementByAmount } from './counterSlice';

function App() {
  const count = useSelector((state) => state.counter.value);
  const dispatch = useDispatch();

  return (
    <div>
      <h2>Count: {count}</h2>
      <button onClick={() => dispatch(increment())}>Increment</button>
      <button onClick={() => dispatch(decrement())}>Decrement</button>
      <button onClick={() => dispatch(incrementByAmount(5))}>Add 5</button>
    </div>
  );
}
```

---

## 15. Practical Project Implementation

To tie it all together, here is how you structure a standard React project:

1. **`src/components/`**: Place all reusable UI pieces here (e.g., `Header.jsx`, `Button.jsx`, `Card.jsx`).
2. **`src/pages/`**: Components that represent entire routes (e.g., `Home.jsx`, `About.jsx`, `Cart.jsx`).
3. **`src/features/` or `src/store/`**: Place your Redux slices and store configuration here.
4. **`src/hooks/`**: Custom hooks (e.g., `useFetch.js`).
5. **`src/assets/`**: Images, global CSS files, etc.

By mastering the topics above (Components, Props, State, Hooks, Routing, and Redux Toolkit), you have learned the core curriculum of any Complete React JS Course and are well-equipped to build robust modern web applications.
