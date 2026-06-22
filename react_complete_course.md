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


---

## Practical Projects & Exercises

The following section contains all the practical exercises and projects built during the course. The source code is organized by project, focusing on the core `src` files.

### Basic Exercises

#### `src/App.jsx`
```jsx
import Meal from "./Food_Recipe/Meal";
import { BrowserRouter as Router, Routes, Route } from "react-router-dom";
import Home from "./pages/Home";
import About from "./pages/About";
import Team from "./pages/Team";
import Contact from "./pages/Contact";
import Product from "./pages/Product";
import Course_Detail from "./pages/Course_Detail";
import { Navbar } from "./components/Navbar";
import Dashboard from "./pages/Dashboard";
import Profile from "./pages/Profile";
import IndianGov from "./Home/IndianGov";

const App = () => {
  const money = 10000;
  const addharcard = 100;
  return (
    <>
      <Router>
        <Navbar />
        <Routes>
          <Route path="/" element={<IndianGov money={money} addharcard={addharcard} />} />
          <Route path="/about" element={<About />} />
          <Route path="/team" element={<Team />} />
          <Route path="/contact" element={<Contact />} />
          <Route path="/meal" element={<Meal />} />
          <Route path="/courses" element={<Product />} />
          <Route path="/courses/:id" element={<Course_Detail />} />
          <Route path="/dashboard" element={<Dashboard />} />
          <Route path="/profile" element={<Profile />} />
        </Routes>
      </Router>
    </>
  );
};

export default App;
```

#### `src/components/Counter.jsx`
```jsx
import React, { useState } from "react";

const Counter = () => {
 
  const [counter,setCounter] = useState(0)

  
const [product, setProduct] = useState('iphone')

const [arr, setArr] = useState([10,20,30])

const [obj, setObj] = useState({
    name:'suman',
    salary:150000,
    age:23
})

  const increaseBy1 = () => {
    // counter++;
    setCounter(counter+10)
    console.log("counter = ", counter);
  };

  const decreaseBy1 = () => {
    // counter--;
    setCounter(counter-1)
    console.log("counter = ", counter);
  };

  return (
    <div>
        <h1>{obj.name}</h1>
        <h2>{obj.salary}</h2>
      <h1>{counter}</h1>
      <button onClick={increaseBy1}>Increase</button>
      <button onClick={decreaseBy1}>Decrease</button>
    </div>
  );
};

export default Counter;
```

#### `src/components/Events.jsx`
```jsx
import React from "react";

const Events = () => {
  const handleClick = () => {
    alert("you click the button");
  };

  const addition = (a) =>{
    alert(a+10)
  }
  return (
    <div>
      <h1>We are learning Events</h1>
      <button onClick={handleClick}>Click this button</button>
      <button onClick={()=>addition(100)}>Button 2</button>
    </div>
  );
};

export default Events;
```

#### `src/components/Fetch_Data_API.jsx`
```jsx
import React, { useEffect, useState } from "react";

const Fetch_Data_API = () => {
  const [apiData, setApiData] = useState([]);

  useEffect(() => {
    const fetchDataFromAPI = async () => {
      const api = await fetch("https://jsonplaceholder.typicode.com/todos");
      const data = await api.json();
      setApiData(data);
      console.log("my data = ", data);
    };

    fetchDataFromAPI();
  }, []);

  return (
    <div>
      {apiData.map((data) => (
        <div
          key={data.id}
          style={{
            backgroundColor: "rgb(9, 5, 63)",
            margin: "10px",
            border: "2px solid yellow",
            borderRadius: "10px",
            textAlign: "center",
          }}
        >
          <h3>{data.title}</h3>
        </div>
      ))}
    </div>
  );
};

export default Fetch_Data_API;
```

#### `src/components/FilterProduct.jsx`
```jsx
import React from "react";

const FilterProduct = () => {
  const products = [
    { id: 1, title: "iphone - 16", category: "mobiles", price: 90000 },
    { id: 2, title: "Hp probook", category: "laptops", price: 190000 },
    { id: 3, title: "Mi tab", category: "tablets", price: 20000 },
    { id: 4, title: "Sony Camera", category: "camera", price: 290000 },
    { id: 5, title: "Galaxy S24 ultra", category: "mobiles", price: 290000 },
  ];
  const filteredData = products.filter((data) => data.category == "laptops");
  console.log(filteredData);
  return (
    <div>
     {filteredData.map((data)=><div key={data.id}>
        <h1>{data.title}</h1>
        <p>{data.price}</p>
     </div>)}
    </div>
  );
};

export default FilterProduct;
```

#### `src/components/Form.jsx`
```jsx
import React, { useState } from "react";

const Form = () => {
  const [name, setName] = useState("");
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");

  const handleSubmit = (e) => {
    e.preventDefault();
    alert(
      "your form has been submitted " + name + " " + email + " " + password
    );

    setName('');
    setEmail('');
    setPassword('')
  };

  return (
    <div>
      <form onSubmit={handleSubmit}>
        <div>
          Name :-{" "}
          <input
            value={name}
            onChange={(e) => setName(e.target.value)}
            type="text"
          />
          <h4>{name}</h4>
        </div>
        <div>
          Email :-{" "}
          <input
            value={email}
            onChange={(e) => setEmail(e.target.value)}
            type="email"
          />
          <h4>{email}</h4>
        </div>
        <div>
          Password :-{" "}
          <input
            value={password}
            onChange={(e) => setPassword(e.target.value)}
            type="password"
          />
          <h4>{password}</h4>
        </div>
        <div>
          <button>Submit</button>
        </div>
      </form>
    </div>
  );
};

export default Form;
```

#### `src/components/Home.jsx`
```jsx
import React from "react";
import Person from "./Person";
import Suman from "./components/Test";
import Product from "./components/Product";
import Person2 from "./components/Person2";
import Person3 from "./components/Person3";
import Laptop from "./components/Laptop";
import Events from "./components/Events";
import Counter from "./components/Counter";
import ShowProduct from "./components/ShowProduct";
import FilterProduct from "./components/FilterProduct";
const Home = () => {
  return (
    <div>
      <div>
        {/* <Person /> */}
        {/* <h1>App is entry point</h1> */}
        {/* <Suman /> */}

        {/* <Product
        title="Galaxy S24 Ultra"
        brand="Samsung"
        price={150000}
        ram="8 GB"
        rom="128 GB"
        camera="200 Mp"
      />

      <Product
        title="I phone - 16"
        brand="Apple"
        price={750000}
        fingerPrint="yes"
      />

      <Product title="OnePlus 13" brand="OnePlus" price={350000} /> */}
      </div>
      <div>
        {/* <Person2 name="suman" age="18" salary={500000} />
        <Person2 name="superman" age="118" salary={5000} />
        <Person2 name="spiderman" age="318" salary={100} ram="ram" /> */}
      </div>
      <div>
        {/* <Person3 name="suman" age={28} panCard={true} price = {100} /> */}
      </div>
      <div>
        {/* <Laptop brandName="hp" model="probook" price={150000} />
        <Laptop brandName="lenovo" model="yoga" price={250000} />
        <Laptop brandName="dell" model="inspiron" price={50000} /> */}
      </div>
      <div>{/* <Events /> */}</div>
      <div>{/* <Counter /> */}</div>
      <div>{/* <ShowProduct /> */}</div>
      <div>
        <FilterProduct />
      </div>
    </div>
  );
};

export default Home;
```

#### `src/components/laptop.css`
```css
.div {
    background-color: rgb(222, 221, 232);
    margin: 20px;
    padding: 10px;
    border-radius: 10px;
    color: black;
    
}
```

#### `src/components/Laptop.jsx`
```jsx
import React from "react";
import './laptop.css'

const Laptop = ({ brandName, model, price }) => {
  const munnaBhaiya = {
    backgroundColor: "blue",
    padding: "15px",
    margin: "15px",
    borderRadius: "10px",
    border: "2px solid gray",
  };

  return (
    <div
      // Inline styling
      //   style={{
      //     backgroundColor: "gray",
      //     padding: "10px",
      //     margin: "20px",
      //     borderRadius: "10px",
      //     border: "2px solid yellow",
      //   }}
      //   style={munnaBhaiya}

      className="div"
    >
      <h3>BrandName = {brandName}</h3>
      <h3>Model = {model}</h3>
      <h3>Price = {price}</h3>
    </div>
  );
};

export default Laptop;
```

#### `src/components/Multiple_Input_Handling.jsx`
```jsx
import React from "react";
import { useState } from "react";

const Multiple_Input_Handling = () => {
  const [formData, setFormData] = useState({
    name: "",
    email: "",
    password: "",
    age: "",
    phone: "",
  });

  const onChangeHandler = (e) => {
    const { name, value } = e.target;

    setFormData({ ...formData, [name]: value });
  };

  const submitHandler = (e) => {
    e.preventDefault();
    alert("your form has been submitted");

    console.log(formData);

    setFormData({
      name: "",
      email: "",
      password: "",
      age: "",
      phone: "",
    });
  };

  return (
    <>
      <form onSubmit={submitHandler}>
        <div>
          Name:-{" "}
          <input
            value={formData.name}
            name="name"
            onChange={onChangeHandler}
            type="text"
          />
        </div>
        <div>
          Email:-{" "}
          <input
            value={formData.email}
            name="email"
            onChange={onChangeHandler}
            type="email"
          />
        </div>
        <div>
          Pass:-{" "}
          <input
            value={formData.password}
            name="password"
            onChange={onChangeHandler}
            type="password"
          />
        </div>
        <div>
          Age:-{" "}
          <input
            value={formData.age}
            name="age"
            onChange={onChangeHandler}
            type="number"
          />
        </div>
        <div>
          phone:-{" "}
          <input
            value={formData.phone}
            name="phone"
            onChange={onChangeHandler}
            type="number"
          />
        </div>
        <div>
          <button>Submit</button>
        </div>
      </form>
    </>
  );
};

export default Multiple_Input_Handling;
```

#### `src/components/Navbar.css`
```css
.nav_bar{
    display: flex;
    justify-content: space-between;
    align-items: center;
    background-color: rgb(69, 60, 78);
}
.nav_bar .items{
    text-decoration: none;
    color: white;
    padding: 10px;
}

.nav_bar .items:hover{
    background-color: yellow;
    color: black;
}
```

#### `src/components/Navbar.jsx`
```jsx
import React, { useState } from 'react'
import { Link,useNavigate } from 'react-router-dom'
import './Navbar.css'



export const Navbar = () => {
    const [isLoggedIn, setIsLoggedIn] = useState(false)
    const navigate = useNavigate()

    const login = () =>{
        navigate("/dashboard");
        // console.log("working")
        setIsLoggedIn(true)
    }

    const logout = () =>{
        setIsLoggedIn(false);
    }


  return (
    <div className="nav_bar">
      <Link to={"/"} className="left items">
        WDM
      </Link>
      <div className="right">
        {isLoggedIn && (
          <>
            <Link className="items" to={"/meal"}>
              Meal
            </Link>
            <Link className="items" to={"/courses"}>
              Courses
            </Link>
            <Link className="items" to={"/dashboard"}>
              Dashboard
            </Link>
            <Link className="items" to={"/profile"}>
              Profile
            </Link>
            <Link
              className="items"
              style={{ fontWeight: "bold", backgroundColor: "gray" }}
              onClick={logout}
            >
              LogOut
            </Link>
          </>
        )}

        {!isLoggedIn && (
          <>
            <Link className="items" to={"/about"}>
              About
            </Link>
            <Link className="items" to={"/team"}>
              Team
            </Link>
            <button
              className="items"
              style={{ fontWeight: "bold", backgroundColor: "gray" }}
              onClick={login}
            >
              Login
            </button>
            <Link className="items" to={"/contact"}>
              Contact
            </Link>
          </>
        )}
      </div>
    </div>
  );
}
```

#### `src/components/Person2.jsx`
```jsx
import React from 'react'

const Person2 = ({name,age,salary,ram}) => {
  return (
    <div>
        <h2>Name = {name}</h2>
        <h3>Age = {age}</h3>
        <h4>Salary = {salary}</h4>
        <h5>Ram = {ram}</h5>
    </div>
  )
}

export default Person2
```

#### `src/components/Person3.jsx`
```jsx
import React from "react";

const Person3 = ({ name, age, panCard, price }) => {
  return (
    <div>
      <h1>Name = {name}</h1>
      <h3>{age > 18 ? <h1>you can drive</h1> : <h1>you can not drive</h1>}</h3>
      <h1>{panCard ? <h1>You can open account in our bank</h1> : " "}</h1>
      <h2>{panCard && <p>you can open account</p>}</h2>
      <div>{(price == 100) && <h1>You can purchase iphone</h1>}</div>
    </div>
  );
};

export default Person3;
```

#### `src/components/Product.jsx`
```jsx
import React from "react";

const Product = ({ title, brand, price, rom, ram, camera, fingerPrint }) => {
  return (
    <div>
      <h2>Mobile Name = {title}</h2>
      <h3>Mobile Brand = {brand}</h3>
      <h4>Mobile Price = {price}</h4>
      <h3>ROM = {rom}</h3>
      <h3>RAM = {ram}</h3>
      <h3>Camera = {camera}</h3>
      <h1>Finger Print = {fingerPrint}</h1>
    </div>
  );
};

export default Product;
```

#### `src/components/ShowProduct.jsx`
```jsx
import React from "react";

const ShowProduct = () => {
  let products = [
    { id: 1, title: "iphone - 15", price: 150000 },
    { id: 2, title: "iphone - 16", price: 120000 },
    { id: 3, title: "iphone - 17", price: 100000 },
    { id: 4, title: "iphone - 18", price: 900000 },
  ];
  return (
    <div>
      {products.map((data) => (
        <div key={data.id}>
          <h1>Title = {data.title}</h1>
          <h2>Price = {data.price}</h2>
        </div>
      ))}
    </div>
  );
};

export default ShowProduct;
```

#### `src/components/Test.jsx`
```jsx
import React from 'react'

const Test = () => {
  return (
    <div>Test</div>
  )
}

export default Test
```

#### `src/components/UseEEfect.jsx`
```jsx
import React from "react";
import { useEffect, useState } from "react";

const UseEEfect = () => {

  const [counter, setCounter] = useState(10);
  useEffect(() => {
    document.title = counter;

    console.log("UseEffect is running...!");
  }, [counter]);

  return (
    <div>
      <h1>{counter}</h1>
      <button onClick={() => setCounter(counter + 1)}>Increase</button>
      <button onClick={() => setCounter(counter - 1)}>Decrease</button>
    </div>
  );
};

export default UseEEfect;
```

#### `src/context/MoneyContext.jsx`
```jsx
import { createContext } from "react";

const MoneyContext = createContext();

export default MoneyContext;
```

#### `src/context/MoneyState.jsx`
```jsx
import React, { useState } from "react";
import MoneyContext from "./MoneyContext";

const MoneyState = (props) => {
  const money = 20;
  const dollar = 10;
  const [counter, setCounter] = useState(0)
  const name = 'suman'
  return (
    <MoneyContext.Provider
      value={{
        dollar,
        money,
        counter,
        setCounter,
        name,
      }}
    >
      {props.children}
    </MoneyContext.Provider>
  );
};

export default MoneyState;
```

#### `src/Food_Recipe/meal.css`
```css
input{
    width: 20rem;
    background-color: rgb(70, 44, 44);
    border: none;
    color: white;
}

input:focus{
    outline: none;
}
```

#### `src/Food_Recipe/Meal.jsx`
```jsx
import React, { useEffect, useState } from "react";
import "./meal.css";

const Meal = () => {
  const [mealData, setMealData] = useState([]);
  const [area, setArea] = useState("indian");
  const [inputData, setInputData] = useState("");

  useEffect(() => {
    const fetchDataFromAPI = async () => {
      const api = await fetch(
        `https://www.themealdb.com/api/json/v1/1/filter.php?a=${area}`
      );
      const data = await api.json();

      console.log(data.meals);

      setMealData(data.meals);
    };
    fetchDataFromAPI();
  }, [area]);

  const submitHandler = async (e) => {
    e.preventDefault();
    const api = await fetch(
      `https://www.themealdb.com/api/json/v1/1/search.php?s=${inputData}`
    );
    const data = await api.json();
    console.log("search data = ", data.meals);
    setMealData(data.meals);
    setInputData(" ");
  };
  return (
    <>
      <div className="mx-auto text-center">
        <button
          onClick={() => setArea("Indian")}
          type="button"
          className="btn btn-outline-primary mx-3"
        >
          Indian
        </button>
        <button
          onClick={() => setArea("Canadian")}
          type="button"
          className="btn btn-outline-warning mx-3"
        >
          Canadian
        </button>
        <button
          onClick={() => setArea("american")}
          type="button"
          className="btn btn-outline-light mx-3"
        >
          American
        </button>
        <button
          onClick={() => setArea("thai")}
          type="button"
          className="btn btn-outline-info mx-3"
        >
          Thai
        </button>
        <button
          onClick={() => setArea("british")}
          type="button"
          className="btn btn-outline-warning mx-3"
        >
          British
        </button>
        <button
          onClick={() => setArea("russian")}
          type="button"
          className="btn btn-outline-info mx-3"
        >
          Russian
        </button>
      </div>

      <form onSubmit={submitHandler} className="mx-auto text-center my-3">
        <input onChange={(e) => setInputData(e.target.value)} type="text" />
      </form>
      <div
        style={{
          display: "flex",
          justifyContent: "center",
          alignItems: "center",
          flexWrap: "wrap",
        }}
      >
        {mealData.map((data) => (
          <div key={data.idMeal} style={{ textAlign: "center" }}>
            <div>
              <img
                src={data.strMealThumb}
                alt=""
                style={{
                  width: "220px",
                  borderRadius: "10px",
                  border: "2px solid blue",
                }}
              />
            </div>
            <h5>{data.strMeal}</h5>
          </div>
        ))}
      </div>
    </>
  );
};

export default Meal;
```

#### `src/Home/Block.jsx`
```jsx
import React from 'react'
import Panchayat from './Panchayat'

const Block = ({money}) => {
  return (
    <div>
      <h1>This is Block Component</h1>
      <Panchayat money={money} />
    </div>
  );
}

export default Block
```

#### `src/Home/District.jsx`
```jsx
import React from 'react'
import Block from './Block'

const District = ({money}) => {
  return (
    <div>
      <h1>This is District Component</h1>
      <Block money={money} />
    </div>
  );
}

export default District
```

#### `src/Home/IndianGov.jsx`
```jsx
import React from 'react'
import StateGov from './StateGov'

const IndianGov = ({money}) => {
  return (
    <div>
      <h1>This us Indian Gov Component</h1>
      <StateGov money={money} />
    </div>
  );
}

export default IndianGov
```

#### `src/Home/Panchayat.jsx`
```jsx
import React from 'react'
import People from './People'

const Panchayat = ({money}) => {
  return (
    <div>
      <h1>This is Panchayat Component</h1>
      <People money={money} />
    </div>
  );
}

export default Panchayat
```

#### `src/Home/People.jsx`
```jsx
import React, { useContext } from "react";
import MoneyContext from "../context/MoneyContext";

const People = () => {
  // console.log(useContext(MoneyContext))
  const data = useContext(MoneyContext);
  return (
    <div>
      <h1>This is people component </h1>
      <h3>Money = {data.money}</h3>
      <h3>Dollar = {data.dollar}</h3>
      <h1>Counter = {data.counter}</h1>
      <button onClick={() => data.setCounter(data.counter + 1)}>
        Increase
      </button>
    </div>
  );
};

export default People;
```

#### `src/Home/StateGov.jsx`
```jsx
import React from 'react'
import District from './District'

const StateGov = ({money}) => {
  return (
    <div>
      <h1>This is State Gov Component</h1>
      <District money={money} />
    </div>
  );
}

export default StateGov
```

#### `src/index.css`
```css
*{
  padding: 0;
  margin: 0;
}
body{
  background-color: black;
  color: white;
}

body::-webkit-scrollbar{
  display: none;
}

.hover_effect{
  display: flex;
  justify-content: center;
  align-items: center;
  position: relative;
  width: 300px;
  height: 310px;
  overflow: hidden;
  transition: 0.7s ease;
  /* background-color: gray; */
  /* margin: 10px; */
}

.hover_effect img{
  width: 100%;
  
  transition: transform 0.7s ease;
  transform: translateZ(0)
}

.hover_effect:hover img{
  transform: scale(1.1) translateZ(50px);
}

button {
  font-weight: bolder !important;
}

div{
  margin: 10px;
}
```

#### `src/main.jsx`
```jsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import App from './App.jsx'
import './index.css'
import MoneyState from './context/MoneyState.jsx'

createRoot(document.getElementById('root')).render(
  <MoneyState>
    <App />
  </MoneyState>,
)
```

#### `src/pages/About.jsx`
```jsx
import React from 'react'
import { useNavigate } from 'react-router-dom'

const About = () => {
  const navigate = useNavigate()

  const goToHome = ()=>{
    navigate('/');
  }
  const goBack = () =>{
    navigate(-1)
  }
  return (
    <div>
      <button onClick={goToHome}>Go To Home</button>
      <button onClick={goBack}>Go To Back</button>
    </div>
  )
}

export default About
```

#### `src/pages/Contact.jsx`
```jsx
import React from 'react'

const Contact = () => {
  return (
    <div>Contact</div>
  )
}

export default Contact
```

#### `src/pages/Course_Detail.jsx`
```jsx
import React from "react";
import { useParams, Link,useLocation } from "react-router-dom";

const Course_Detail = () => {
  // console.log(useParams())
  // console.log(useLocation())
  const arr = [
    {
      id: "MERN001",
      course_name: "MERN_Stack",
      price: 10000,
      duration: "5 months",
    },
    {
      id: "JAVA002",
      course_name: "Java_Full_stack",
      price: 15000,
      duration: "5 months",
    },
    {
      id: "PY0102",
      course_name: "Python_Full_Stack",
      price: 5000,
      duration: "5 months",
    },
    {
      id: "REACT99",
      course_name: "React.JS",
      price: 25000,
      duration: "5 months",
    },
  ];
  const { id } = useParams();
  const location = useLocation();

  const course_deatil = arr.filter((data) => data.id == id);
  // console.log(course_deatil);
  return (
    <>
      <div>
        <h1>Course Id = {id}</h1>
        <h2>Course Name = {course_deatil[0].course_name}</h2>

        {location.pathname != "/courses/PY0102" && (
          <>
            <h2>Course Dur. = {course_deatil[0].duration}</h2>
            <h2>Course Price = {course_deatil[0].price}</h2>
          </>
        )}
      </div>
      <button>
        <Link
          to={"/courses"}
          style={{ textDecoration: "none", color: "black" }}
        >
          All Course
        </Link>
      </button>
    </>
  );
};

export default Course_Detail;
```

#### `src/pages/Dashboard.jsx`
```jsx
import React from 'react'

const Dashboard = () => {
  return (
    <div>
        <h1>Welcome To dashboard</h1>
    </div>
  )
}

export default Dashboard
```

#### `src/pages/Home.jsx`
```jsx
import React from 'react'

const Home = () => {
  return (
    <div>Home wala page</div>
  )
}

export default Home
```

#### `src/pages/Product.jsx`
```jsx
import React from "react";
import { Link } from "react-router-dom";

const Product = () => {
  const arr = [
    {
      id: "MERN001",
      course_name: "MERN_Stack",
      price: 10000,
      duration: "5 months",
    },
    {
      id: "JAVA002",
      course_name: "Java_Full_stack",
      price: 15000,
      duration: "5 months",
    },
    {
      id: "PY0102",
      course_name: "Python_Full_Stack",
      price: 5000,
      duration: "5 months",
    },
    {
      id: "REACT99",
      course_name: "React.JS",
      price: 25000,
      duration: "5 months",
    },
  ];
  return (
    <div>
      <ul>
        {arr.map((data) => (
          <div key={data.id}>
            <li>
              <Link to={`/courses/${data.id}`} >{data.course_name}</Link>{" "}
            </li>
          </div>
        ))}
      </ul>
    </div>
  );
};

export default Product;
```

#### `src/pages/Profile.jsx`
```jsx
import React from 'react'

const Profile = () => {
  return (
    <div>
        <h1>Welcome To Profile Page</h1>
    </div>
  )
}

export default Profile
```

#### `src/pages/Team.jsx`
```jsx
import React from 'react'

const Team = () => {
  return (
    <div>Team</div>
  )
}

export default Team
```

#### `src/Person.jsx`
```jsx
import React from 'react'
import Superman from './Superman';

const Person = () => {
    const name = "spiderman";
    const age = 30;

    const person = {
      name: "suman",
      age: 18,
      gmail: "suman@gmail.com",
      pincode: 496440,
    };

    const product = {
      title: "iphone",
      model: "iphone - 15",
      price: 65000,
    };
  return (
    <>
      <div>
        <h1>Name = {person.name}</h1>
        <h1>Age = {person.age}</h1>
        <h1>Gmail = {person.gmail}</h1>
        <h1>Pincode = {person.pincode}</h1>
      </div>
      <Superman />
      <div>
        <h3>title = {product.title}</h3>
        <h3>model = {product.model}</h3>
        <h4>price = {product.price}</h4>
      </div>
    </>
  );
}

export default Person
```

#### `src/Superman.jsx`
```jsx
import React from 'react'

const Superman = () => {
  return (
    <h1>Superman</h1>
  )
}

export default Superman
```


### Project 1: MovieZone

#### `src/App.jsx`
```jsx
import React from 'react'
import Movies from './Movies'

const App = () => {
  return (
    <div>
      <Movies />
    </div>
  )
}

export default App
```

#### `src/data.js`
```jsx
export const movies = [
  {
    id: 533535,
    title: "Deadpool & Wolverine",
    release_date: "2024-07-24",
    backdrop_path:
      "https://image.tmdb.org/t/p/original/yDHYTfA3R0jFYba16jBB1ef8oIt.jpg",
    poster_path:
      "https://image.tmdb.org/t/p/original/8cdWjvZQUExUUTzyp4t6EDMubfO.jpg",
    category: "Action",
  },
  {
    id: 718821,
    title: "Twisters",
    release_date: "2024-07-10",
    backdrop_path:
      "https://image.tmdb.org/t/p/original/58D6ZAvOKxlHjyX9S8qNKSBE9Y.jpg",
    poster_path:
      "https://image.tmdb.org/t/p/original/pjnD08FlMAIXsfOLKQbvmO0f0MD.jpg",
    category: "Thriller",
  },
  {
    id: 1022789,
    title: "Inside Out 2",
    release_date: "2024-06-11",
    backdrop_path:
      "https://image.tmdb.org/t/p/original/stKGOm8UyhuLPR9sZLjs5AkmncA.jpg",
    poster_path:
      "https://image.tmdb.org/t/p/original/vpnVM9B6NMmQpWeZvzLvDESb2QY.jpg",
    category: "Animation",
  },
  {
    id: 519182,
    title: "Despicable Me 4",
    release_date: "2024-06-20",
    backdrop_path:
      "https://image.tmdb.org/t/p/original/lgkPzcOSnTvjeMnuFzozRO5HHw1.jpg",
    poster_path:
      "https://image.tmdb.org/t/p/original/wWba3TaojhK7NdycRhoQpsG0FaH.jpg",
    category: "Animation",
  },
  {
    id: 573435,
    title: "Bad Boys: Ride or Die",
    release_date: "2024-06-05",
    backdrop_path:
      "https://image.tmdb.org/t/p/original/3q01ACG0MWm0DekhvkPFCXyPZSu.jpg",
    poster_path:
      "https://image.tmdb.org/t/p/original/oGythE98MYleE6mZlGs5oBGkux1.jpg",
    category: "Action",
  },
  {
    id: 1160018,
    title: "Kill",
    release_date: "2024-07-03",
    backdrop_path:
      "https://image.tmdb.org/t/p/original/okVLmXL5y18dfN2R4ufMZEGaeCd.jpg",
    poster_path:
      "https://image.tmdb.org/t/p/original/m2zXTuNPkywdYLyWlVyJZW2QOJH.jpg",
    category: "Thriller",
  },
  {
    id: 762441,
    title: "A Quiet Place: Day One",
    release_date: "2024-06-26",
    backdrop_path:
      "https://image.tmdb.org/t/p/original/2RVcJbWFmICRDsVxRI8F5xRmRsK.jpg",
    poster_path:
      "https://image.tmdb.org/t/p/original/hU42CRk14JuPEdqZG3AWmagiPAP.jpg",
    category: "Horror",
  },
  {
    id: 831815,
    title: "Saving Bikini Bottom: The Sandy Cheeks Movie",
    release_date: "2024-08-01",
    backdrop_path:
      "https://image.tmdb.org/t/p/original/hdFIdXwS8FSN2wIsuotjW1mshI0.jpg",
    poster_path:
      "https://image.tmdb.org/t/p/original/30YnfZdMNIV7noWLdvmcJS0cbnQ.jpg",
    category: "Animation",
  },
  {
    id: 1079091,
    title: "It Ends with Us",
    release_date: "2024-08-07",
    backdrop_path:
      "https://image.tmdb.org/t/p/original/8yPSYhooj8nyBbmV3GVdLDwuE7e.jpg",
    poster_path:
      "https://image.tmdb.org/t/p/original/AjV6jFJ2YFIluYo4GQf13AA1tqu.jpg",
    category: "Drama",
  },
  {
    id: 945961,
    title: "Alien: Romulus",
    release_date: "2024-08-13",
    backdrop_path:
      "https://image.tmdb.org/t/p/original/9SSEUrSqhljBMzRe4aBTh17rUaC.jpg",
    poster_path:
      "https://image.tmdb.org/t/p/original/b33nnKl1GSFbao4l3fZDDqsMx0F.jpg",
    category: "Sci-Fi",
  },
];
```

#### `src/index.css`
```css
* {
  padding: 0;
  margin: 0;
}

body {
  background-color: black;
  color: white;
}

body::-webkit-scrollbar {
  display: none;
}

.hover_effect {
  display: flex;
  justify-content: center;
  align-items: center;
  position: relative;
  width: 300px;
  height: 310px;
  overflow: hidden;
  transition: 0.7s ease;
  /* background-color: gray; */
  /* margin: 10px; */
}

.hover_effect img {
  width: 100%;

  transition: transform 0.7s ease;
  transform: translateZ(0)
}

.hover_effect:hover img {
  transform: scale(1.1) translateZ(50px);
}

button {
  font-weight: bolder !important;
}

div {
  margin: 10px;
}
```

#### `src/main.jsx`
```jsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import App from './App.jsx'
import './index.css'

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <App />
  </StrictMode>,
)
```

#### `src/Movies.jsx`
```jsx
import React, { useState } from "react";
import { movies } from "./data.js";

const Movies = () => {
  const [movieList, setMovieList] = useState(movies);


  const filterByCategory = (cat) =>{
    setMovieList(movies.filter((data)=>data.category == cat))
  }

  return (
    <>
      <div className="my-3" style={{ width: "1000px", margin: "auto" }}>
        <div className="mx-auto text-center">
          <button
            onClick={() =>setMovieList(movies)}
            type="button"
            className="btn btn-outline-primary mx-3"
          >
            All
          </button>
          <button
            onClick={() => filterByCategory("Action")}
            type="button"
            className="btn btn-outline-primary mx-3"
          >
            Action
          </button>
          <button
            onClick={() => filterByCategory("Thriller")}
            type="button"
            className="btn btn-outline-light mx-3"
          >
            Thriller
          </button>
          <button
            onClick={() => filterByCategory("Animation")}
            type="button"
            className="btn btn-outline-info mx-3"
          >
            Animation
          </button>
          <button
            onClick={() => filterByCategory("Horror")}
            type="button"
            className="btn btn-outline-warning mx-3"
          >
            Horror
          </button>
          <button
            onClick={() => filterByCategory("Drama")}
            type="button"
            className="btn btn-outline-info mx-3"
          >
            Drama
          </button>
          <button
            onClick={() => filterByCategory("Sci-Fi")}
            type="button"
            className="btn btn-outline-light mx-3"
          >
            Sci - Fi
          </button>
        </div>
      </div>

      <div
        style={{
          display: "flex",
          justifyContent: "center",
          alignItems: "center",
          flexWrap: "wrap",
          // gap: "2rem",
          textAlign: "center",
          width: "1300px",
          // backgroundColor:'yellow',
          margin: "auto",
          marginTop: "1.5rem",
        }}
      >
        {movieList.map((data) => (
          <div key={data.id} style={{ maxWidth: "280px", textAlign: "center" }}>
            <div style={{ padding: "10px" }} className="hover_effect">
              <img
                src={data.poster_path}
                alt=""
                style={{
                  width: "200px",
                  height: "280px",
                  borderRadius: "10px",
                  border: "1px solid yellow",
                }}
              />
            </div>
            <h5>{data.title}</h5>
            <p>{data.release_date}</p>
          </div>
        ))}
      </div>
    </>
  );
};
export  default Movies
```


### Project 2: Food Recipe

#### `src/App.jsx`
```jsx
import React from 'react'
import Meal from './Meal'

const App = () => {
  return (
    <div>
      <Meal />
    </div>
  )
}

export default App
```

#### `src/index.css`
```css
* {
  padding: 0;
  margin: 0;
}

body {
  background-color: black;
  color: white;
}

body::-webkit-scrollbar {
  display: none;
}

.hover_effect {
  display: flex;
  justify-content: center;
  align-items: center;
  position: relative;
  width: 300px;
  height: 310px;
  overflow: hidden;
  transition: 0.7s ease;
  /* background-color: gray; */
  /* margin: 10px; */
}

.hover_effect img {
  width: 100%;

  transition: transform 0.7s ease;
  transform: translateZ(0)
}

.hover_effect:hover img {
  transform: scale(1.1) translateZ(50px);
}

button {
  font-weight: bolder !important;
}

div {
  margin: 10px;
}
```

#### `src/main.jsx`
```jsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import App from './App.jsx'
import './index.css'

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <App />
  </StrictMode>,
)
```

#### `src/meal.css`
```css
input{
    width: 20rem;
    background-color: rgb(70, 44, 44);
    border: none;
    color: white;
}

input:focus{
    outline: none;
}
```

#### `src/Meal.jsx`
```jsx
import React, { useEffect, useState } from "react";
import "./meal.css";

const Meal = () => {
  const [mealData, setMealData] = useState([]);
  const [area, setArea] = useState("indian");
  const [inputData, setInputData] = useState("");

  useEffect(() => {
    const fetchDataFromAPI = async () => {
      const api = await fetch(
        `https://www.themealdb.com/api/json/v1/1/filter.php?a=${area}`
      );
      const data = await api.json();

      console.log(data.meals);

      setMealData(data.meals);
    };
    fetchDataFromAPI();
  }, [area]);

  const submitHandler = async (e) => {
    e.preventDefault();
    const api = await fetch(
      `https://www.themealdb.com/api/json/v1/1/search.php?s=${inputData}`
    );
    const data = await api.json();
    console.log("search data = ", data.meals);
    setMealData(data.meals);
    setInputData(" ");
  };
  return (
    <>
      <div className="mx-auto text-center">
        <button
          onClick={() => setArea("Indian")}
          type="button"
          className="btn btn-outline-primary mx-3"
        >
          Indian
        </button>
        <button
          onClick={() => setArea("Canadian")}
          type="button"
          className="btn btn-outline-warning mx-3"
        >
          Canadian
        </button>
        <button
          onClick={() => setArea("american")}
          type="button"
          className="btn btn-outline-light mx-3"
        >
          American
        </button>
        <button
          onClick={() => setArea("thai")}
          type="button"
          className="btn btn-outline-info mx-3"
        >
          Thai
        </button>
        <button
          onClick={() => setArea("british")}
          type="button"
          className="btn btn-outline-warning mx-3"
        >
          British
        </button>
        <button
          onClick={() => setArea("russian")}
          type="button"
          className="btn btn-outline-info mx-3"
        >
          Russian
        </button>
      </div>

      <form onSubmit={submitHandler} className="mx-auto text-center my-3">
        <input onChange={(e) => setInputData(e.target.value)} type="text" />
      </form>
      <div
        style={{
          display: "flex",
          justifyContent: "center",
          alignItems: "center",
          flexWrap: "wrap",
        }}
      >
        {mealData.map((data) => (
          <div key={data.idMeal} style={{ textAlign: "center" }}>
            <div>
              <img
                src={data.strMealThumb}
                alt=""
                style={{
                  width: "220px",
                  borderRadius: "10px",
                  border: "2px solid blue",
                }}
              />
            </div>
            <h5>{data.strMeal}</h5>
          </div>
        ))}
      </div>
    </>
  );
};

export default Meal;
```


### Project 3: Pixabay Clone

#### `src/App.jsx`
```jsx
import React from 'react'
import Images from './components/Images'
import Navbar from './components/Navbar'

const App = () => {
  return (
    <div>
      <Navbar />
      <Images />
    </div>
  )
}

export default App
```

#### `src/components/Images.jsx`
```jsx
import React, { useContext } from "react";
import PixabayContext from "../context/PixabayContext";

const Images = () => {
  const { imageData } = useContext(PixabayContext);

  return (
    <div className="container my-5">
      <div className="flex">
        {imageData.map((image) => (
          <div key={image.id}>
            <div className="item">
              <img src={image.largeImageURL} alt="altbalaji" />
            </div>
          </div>
        ))}
      </div>
    </div>
  );
};

export default Images;
```

#### `src/components/Navbar.jsx`
```jsx
import React, { useContext } from "react";
import PixabayContext from "../context/PixabayContext";

const Navbar = () => {
  const { fetchImageByCategory, setQuery } = useContext(PixabayContext);
  return (
    <>
      <div className="container text-center my-3">
        <button
          onClick={() => fetchImageByCategory("nature")}
          type="button"
          className="btn btn-outline-primary mx-3"
        >
          Nature
        </button>
        <button
          onClick={() => fetchImageByCategory("science")}
          type="button"
          className="btn btn-outline-warning mx-3"
        >
          Science
        </button>
        <button
          onClick={() => fetchImageByCategory("computer")}
          type="button"
          className="btn btn-outline-light mx-3"
        >
          Computer
        </button>
        <button
          onClick={() => fetchImageByCategory("buildings")}
          type="button"
          className="btn btn-outline-info mx-3"
        >
          Buildings
        </button>
        <button
          onClick={() => fetchImageByCategory("sports")}
          type="button"
          className="btn btn-outline-warning mx-3"
        >
          Sports
        </button>
        <button
          onClick={() => fetchImageByCategory("transportation")}
          type="button"
          className="btn btn-outline-info mx-3"
        >
          Transportation
        </button>
        <button
          onClick={() => fetchImageByCategory("travel")}
          type="button"
          className="btn btn-outline-light mx-3"
        >
          Travel
        </button>
        <button
          onClick={() => fetchImageByCategory("food")}
          type="button"
          className="btn btn-outline-primary"
        >
          Food
        </button>
      </div>
      <div className="container" style={{ width: "800px" }}>
        <input type="text" onChange={(e)=>setQuery(e.target.value)} className="form-control bg-dark text-light"></input>
      </div>
    </>
  );
};

export default Navbar;
```

#### `src/context/PixabayContext.jsx`
```jsx
import { createContext } from "react";

const PixabayContext = createContext();

export default PixabayContext;
```

#### `src/context/PixabayState.jsx`
```jsx
import React, { useEffect, useState } from "react";
import PixabayContext from "./PixabayContext";

const PixabayState = (props) => {
  const [imageData, setImageData] = useState([]);
  const [query, setQuery] = useState('london');


  const api_key = "33812074-64d516ea77c0f9b2d5a03f5d6";

  useEffect(() => {
    const fetchData = async () => {
      const api = await fetch(
        `https://pixabay.com/api/?key=${api_key}&q=${query}&image_type=photo&pretty=true&per_page=100`
      );
      const data = await api.json();
      setImageData(data.hits);
      console.log(data.hits);
    };
    fetchData();
  }, [query]);

  const fetchImageByCategory = async (cat) => {
    const api = await fetch(
      `https://pixabay.com/api/?key=${api_key}&category=${cat}&image_type=photo&pretty=true&per_page=100`
    );
    const data = await api.json();
    setImageData(data.hits);
    console.log(data.hits);
  };

  return (
    <PixabayContext.Provider
      value={{ imageData, fetchImageByCategory, setQuery }}
    >
      {props.children}
    </PixabayContext.Provider>
  );
};

export default PixabayState;
```

#### `src/index.css`
```css
* {
  padding: 0;
  margin: 0;
}

body {
  background-color: black;
  color: white;
  padding: 0;
  margin: 0;
}

body::-webkit-scrollbar {
  display: none;
}

.flex {
  display: grid;
  justify-content: center;
  align-items: center;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 50px;
}

.item {
  width: 100%;
  height: auto;
  object-fit: cover;
  display: flex;
  justify-content: center;
  align-items: center;
}

.item img {
  max-width: 100%;
  height: auto;
  object-fit: cover;
  border-radius: 10px;
  border: 2px solid yellow;
  transition: transform 0.5s ease;
}

.item img:hover {
  transform: scale(1.1);
}
```

#### `src/main.jsx`
```jsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import App from "./App.jsx";
import "./index.css";
import PixabayState from "./context/PixabayState.jsx";
createRoot(document.getElementById("root")).render(
  <PixabayState>
    <App />
  </PixabayState>
);
```


### Redux Exercises

#### `src/App.jsx`
```jsx
import React from "react";
import { useSelector, useDispatch } from "react-redux";
import { decrement, increment, incrementBy20 } from "./redux/counterSlice";

const App = () => {
  const counter = useSelector((state) => state.counter.value);
  const dispatch = useDispatch();
  return (
    <div>
      <h1>{counter}</h1>
      <button onClick={()=>dispatch(increment())}>Increase</button>
      <button onClick={()=>dispatch(decrement())}>Decrease</button>
      <button onClick={()=>dispatch(incrementBy20())}>IncreaseBy20</button>
    </div>
  );
};

export default App;
```

#### `src/index.css`
```css
* {
  padding: 0;
  margin: 0;
}

body {
  background-color: black;
  color: white;
}
```

#### `src/main.jsx`
```jsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import App from './App.jsx'
import './index.css'

import { store } from './redux/store.js';
import { Provider } from "react-redux";

createRoot(document.getElementById("root")).render(
  <Provider store={store}>
    <App />
  </Provider>
);
```

#### `src/redux/counterSlice/index.js`
```jsx
import { createSlice } from "@reduxjs/toolkit";

const initialState = {
  value: 0,
  counter: 10,
  name: "suman",
  product: [
    { id: 1, title: "iphone" },
    { id: 2, title: "onePlus" },
  ],
};

export const counterSlice = createSlice({
  name: "counter",
  initialState,
  reducers: {
    increment: (state) => {
      state.value += 1;
      state.counter += 1;
    },
    decrement: (state) => {
      state.value -= 1;
      state.counter -= 1;
    },

    incrementBy20: (state) => {
      state.value += 20;
      state.counter += 20;
    },
  },
});

// Action creators are generated for each case reducer function
export const { increment, decrement, incrementBy20 } = counterSlice.actions;

export default counterSlice.reducer;
```

#### `src/redux/store.js`
```jsx
import { configureStore } from "@reduxjs/toolkit";
import counterSlice from "./counterSlice";

export const store = configureStore({
  reducer: {
   counter :counterSlice
  },
});
```

