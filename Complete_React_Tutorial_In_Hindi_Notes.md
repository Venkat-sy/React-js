# Complete React.JS Tutorial In Hindi

## Topics :-
1. Why React.js
2. What is React.js
3. Installation steps
4. JSX -> { variable, object creation & use }
5. What is Component creation & call
6. Reusable Components
7. What is props
8. `&&` operator, Ternary Operator {Conditional Rendering}
9. Ways to Integrate CSS
10. Events in React { onClick, onMouseOver... }
11. Why useState
12. useState Hook
13. Map in React
14. Filter in React
15. Project - 1 [ MovieZone ]
16. useEffect Hook
17. Data Fetching from API [ useEffect - jsonplaceholder ]
18. Form Handling
19. Multiple Input Handling
20. Project - 2 [ Food Recipe ]
21. What is React-Router, Installation & setup
22. Route Creation, Dynamic Route, Links
23. React Router Hooks - [ useParams, useLocation, useNavigate ]
24. Dynamic Navigation bar & conditional Rendering
25. What is Props Drilling [ Why useContext ]
26. useContext Hook
27. Project - 3 [ Pixabay Clone ] - all above topic cover's
28. Deploy React App to vercel
29. React - Redux - [ useSelector, useDispatch ]
30. What Next...?

---

## I. Why React.JS :-
1. **High Demand for jobs** :- Numerous job opportunities for React Developers.
2. **Backed by Facebook** :- Reliable & well-supported.
3. **Component-Based** :- Build reusable parts for easy.
4. **Virtual DOM** :- Fast updates & rendering
5. **JSX** :- HTML-like code in JavaScript.
6. **Clear Syntax** :- Simple & understandable code.
7. **React Native** :- Build mobile apps with React
8. **Server-Side Rendering** :- Improve speed & SEO
9. **Flexible & Scalable** :- Suitable for all project sizes.

---

## II. What is React.JS :-
1. React.js is a popular JavaScript library / Framework used for building user interfaces, especially for single-page applications.
2. It allows developer to create reusable components, manage the state of application efficiently.
3. React has strong ecosystem provides many tools & community support.
4. React is Developed & maintained by Facebook.
5. React also offer mobile app development through React Native.

---

## III. Installation steps :-
1. Install Node.js & npm (Node Package Manager)
2. Create a folder - `My React App`
3. Navigate to folder `{ My-React-App }` & open terminal
4. Run Command :- `"npm create vite@latest"`
5. Type `.` & Enter
6. choose a framework :- `"React"`
7. Select a variant :- `"JavaScript + SWC"`
8. `npm install` or `npm i`
9. `npm run dev`
10. open any browser & run :- `http://localhost:5173`

---

## IV. JSX :-
JSX stands for JavaScript XML { eXtensible Markup Language }. It is a syntax extension for JavaScript that allows you to write HTML-like code directly within JavaScript.

**1. HTML-Like Syntax :-**
```javascript
const element = <h1> Hello, JSX! </h1>;
```

**2. Embedding Expression :-**
It allows embedding JavaScript expressions within curly braces `{}`. This enable dynamic content rendering & logic within JSX.
```javascript
const name = 'Suman';
const element = <h1> Hello, {name} ! </h1>;
```

**3. Babel Compilation :-**
JSX is not directly understood by browser, so it need to be transpiled into regular JavaScript using Babel, which convert JSX into `React.createElement()` calls.

JSX:-
```javascript
const element = <h1> Hello, Suman! </h1>;
```

Transpiled by Babel into:-
JavaScript:-
```javascript
const element = React.createElement('h1', null, 'Hello, Suman!');
```


### React Fragments
When returning multiple elements from a component, you must wrap them in a single parent. Instead of adding an unnecessary `<div>` to the DOM, React provides Fragments.
```jsx
// Instead of this:
return (
  <div>
    <h1>Hello</h1>
    <p>World</p>
  </div>
);

// Do this using Fragments:
return (
  <>
    <h1>Hello</h1>
    <p>World</p>
  </>
); // This is shorthand for <React.Fragment>
```
**Notable Conditions & Best Practices:**
- If you need to pass a `key` prop to a fragment (e.g., inside a `.map()`), you cannot use the `<> </>` shorthand. You must use `<React.Fragment key={id}>`.

---

## V. Component Creation & call :-
### 1. Component :-
In React.js, components are the building blocks that allow you to split the UI into independent & reusable pieces.
**or :-**
A component in React is a JavaScript function or class that optionally accepts props & returns a React element that describes how a section of the UI should appear.

### 2. Types of Components :-
**i. Functional Components :-**
```jsx
import React from 'react';

const Greeting = () => {
    return <h1> Hello, Suman! </h1>;
}

export default Greeting;
```

**ii. Class Components (or older style) :-**
```jsx
import React, { Component } from 'react';

class Greeting extends Component {
    render() {
        return <h1> Hello, Suman! </h1>;
    }
}

export default Greeting;
```

---

## VI. Reusable Components :-
**1. Person.jsx :-**
```jsx
const Person = () => {
    return (
        <>
            <h1> Hello, Suman! </h1>
        </>
    );
}
export default Person;
```

**2. App.jsx :-**
```jsx
import Person from "./Person";

const App = () => {
    return (
        <>
            <Person />
            <Person />
            <Person />
        </>
    );
}

export default App;
```
**outputs:-**
Hello, Suman!
Hello, Suman!
Hello, Suman!

---

## VII. Props :-
Props is a property of component which can be passed from one component to another or other component.
It is way to transfer data from one component to another component.

**Notes:-**
1. We can only pass props from parent component to child component.
2. To receive props (data) from child component to parent, we have to create function in parent & pass as a props in child.

**Parent Component :-**
Parent component is a component where the another component render.

**Child Component :-**
let say we have "Person.jsx" & Person.jsx is render inside "App.jsx" then Person.jsx is known as child component.

**Note:-** With the help of props we can pass :-
- variable -> [ numbers, decimals, strings, characters ]
- objects
- functions
- Arrays, string & Anything
- state

**App.jsx :- (Parent Component)**
```jsx
import React from "react";
import Person from "./Person";

const App = () => {
    return (
        <>
            <Person name="Suman" age={24} salary={100000} />
            <Person name="Superman" age={100} salary={500} />
            <Person name="Spiderman" age={10} salary={1} />
            {/* ↑ ↑ ↑ These are the props property */}
        </>
    );
}
export default App;
```

**Person.jsx :- (Child Component)**
```jsx
import React from "react";
// ↓ Compulsory to use "props" keyword
const Person = (props) => {
    return (
        <>
            <h1> My Name = {props.name} </h1>
            <h2> My Age = {props.age} </h2>
            <h3> My Salary = {props.salary} </h3>
        </>
    )
}
export default Person;
```

**output:-**
My Name = Suman | My Name = Superman | My name = Spiderman
My Age = 24 | My Age = 100 | My Age = 10
My Salary = 100000 | My Salary = 500 | My Salary = 1

---

### More on Props :-
**App.jsx :-**
```jsx
import React from "react";
import Product from './Product';

const App = () => {
    const title = "iphone-17";
    const desc = {
        Screen: 5.9,
        Ram: '4GB',
        ROM: '16GB',
        Brand: 'Apple'
    }
    const price = 75000;
    return (
        <>
            <Product title={title} desc={desc} price={price} />
        </>
    );
}
export default App;
```

**Product.jsx :-**
```jsx
import React from "react";

const Product = ({title, desc, price}) => {
    return (
        <>
            <h1> Title = {title} </h1>
            <div> 
                <p> ScreenSize = {desc.Screen} </p> 
            </div>
            <div> 
                <p> Ram = {desc.Ram} </p>
                <p> ROM = {desc.ROM} </p>
                <p> Brand = {desc.Brand} </p> 
            </div>
            <h1> Price = {price} </h1>
        </>
    )
}
export default Product;
```

**output :-**
Title = iphone-17
ScreenSize = 5.9
Ram = 4GB
ROM = 16GB
Brand = Apple
Price = 75000

**Note :-** We can also pass function, array as a props from parent component to child component.

---

## VIII. && Operator, Ternary Operator & Conditional Rendering :-

**1. Ternary Operator :-** `() ? () : ()`

**Person.jsx :-**
```jsx
import React from "react";

const Person = () => {
    const age = 20;
    return (
        <>
            <div>
                {/* question mark */}
                <h1> { age > 18 ? (
                    <>
                        <div> You are eligible for Driving License </div>
                    </>
                ) : (
                    <>
                        <div> You are not eligible for Driving License </div>
                    </>
                )}
                </h1>
            </div>
        </>
    );
}
export default Person;
```

`() ? () : ()`
`↓    ↓    ↳ In case Condition false`
`Condition`
`     ↳ In Case Condition true`

**output :-**
You are eligibal for Driving License

**2. && operator :-**
**Person.jsx :-**
```jsx
import React from "react";

const Person = () => {
    const PANCARD = true;
    const gmailID = false;

    return (
        <>
            { (PANCARD) && <h1> You can Open Bank Account </h1> }
            { (gmailID) && <h1> You can Make YouTube Account </h1> }
        </>
    );
}
export default Person;
```
**output :-** You can Open Bank Account

**Explanation :-**
`&&` only run when statement true.
Incase of PANCARD it's true, that's why it showing.
Incase of gmailID it's false, that's why it's not showing.

---

## IX. Ways to Integrate CSS :-
There are three ways to Integrate CSS in react.js:
1. Inline
2. Internal
3. External

**Note :-** In React.js we have to use "className" in place of "class", because "class" is a reserve keyword in JavaScript.

**1. Inline Styling :-**
**Product.jsx :-**
```jsx
const Product = () => {
    const obj = {
        title: "iphone-17",
        price: 75000,
        Ram: '8GB',
        ROM: '2GB'
    }
    return (
        <>
            <div>
                {/* keyword ↓ */}
                <div style={{ textAlign: "center", backgroundColor: "grey", padding: "10px", margin: "10px" }}>
                    <h1> Title = {obj.title} </h1>
                    <h2> Price = {obj.price} </h2>
                    <h3> Ram = {obj.Ram} </h3>
                    <h4> Rom = {obj.ROM} </h4>
                </div>
            </div>
        </>
    );
}
export default Product;
```

**2. Internal Styling :-**
**Product.jsx :-**
```jsx
const Product = () => {
    const myStyle = {
        textAlign: "center",
        backgroundColor: "blue",
        padding: "20px",
        margin: "10px"
    }

    return (
        <>
            <div style={myStyle}>
                <h1> Title = Iphone-17 </h1>
                <h2> price = 75000 </h2>
                <h3> Ram = 8GB </h3>
                <h4> ROM = 2GB </h4>
            </div>
        </>
    );
}
export default Product;
```

**3. External Styling :-**
In Normal - HTML => "class"
In React - JSX => "className"

**Product.jsx :-**
```jsx
import React from "react";
import './product.css';

const Product = () => {
    const obj = {
        title: "Iphone",
        price: 75000,
        Camera: '16 MP'
    }

    return (
        <>
            <div className="product_style">
                <h1> Title = {obj.title} </h1>
                <h2> Price = {obj.price} </h2>
                <h3> Camera = {obj.Camera} </h3>
            </div>
        </>
    );
}
export default Product;
```

**product.css :-**
```css
.product_style {
    background-color: blue;
    text-align: center;
    margin: 10px;
    padding: 20px;
}
```

---

## X. Events in React :-
In React.js, events are handled similarly to how they are in vanilla JavaScript, but there are some syntactic differences.

**Commonly Used Events :-**
a. Form Events :- `onChange`, `onSubmit`
b. Mouse Events :- `onClick`, `onDoubleClick`, `onMouseEnter`
c. Keyboard Events :- `onKeyDown`, `onKeyUp`, `onKeyPress`
d. Focus Events :- `onFocus`, `onBlur`

**App.jsx :-**
```jsx
import React from 'react';

const App = () => {
    const handleClick = () => {
        alert('Button was clicked!');
    }

    return (
        <button onClick={handleClick}>
            Click Me
        </button>
    );
}
export default App;
```

**Passing Arguments to Event Handlers :-**
**App.jsx :-**
```jsx
import React from 'react';

const App = () => {
    const handleClick = (e) => {
        alert(`Button ${e} was clicked!`);
    }

    return (
        <button onClick={() => handleClick(10)}>
            Click Me
        </button>
    );
}
export default App;
```
**Note :-** If any event is taking argument, then always call that element via callback function.

---

## XI. Why useState :-
The normal variables are immutable in React.js, if we try to change the variable value then it will not reflect in-to the UI.

**Counter.jsx :-**
```jsx
import React from 'react';

const Counter = () => {
    let count = 0;

    const InCounter = () => count++;
    const DeCounter = () => count--;

    return (
        <> 
            <h1> {count} </h1>
            <button onClick={() => InCounter()}> InCrease </button>
            <button onClick={() => DeCounter()}> DeCrease </button>
        </>
    );
}
export default Counter;
```

---

## XII. useState :-
The 'useState' hook is a hook that is part of the Hooks API introduced in React 16.8. 'useState' is used to declare state variable in functional components, enabling them to hold & update state over the time.

**App.jsx :-**
```jsx
import { useState } from 'react';

const App = () => {
    const [counter, setCounter] = useState(0);
    //      ↓          ↓                    ↓
    // variable_name  function          Initial value/state

    return (
        <>
            <h1> {counter} </h1>
            <button onClick={() => setCounter(counter+1)}> Increase </button>
            <button onClick={() => setCounter(counter-1)}> Decrease </button>
        </>
    );
}
export default App;
```


**Notable Conditions & Best Practices:**
- **State updates are asynchronous & batched**: If you call `setCounter(counter + 1)` and immediately `console.log(counter)` on the next line, it will print the *old* value. React batches state updates for performance.
- If your new state depends on the previous state, use the callback function version of the setter: `setCounter((prevCounter) => prevCounter + 1)`.

---

## XIII. Map :-
In React, the 'map' function is used to iterate over an array & transform each element into a new element often a JSX element. This is very useful for rendering list of items dynamically.

**App.jsx :-**
```jsx
import React from 'react';

const App = () => {
    const items = ['Apple', 'Banana', 'Cherry'];

    return (
        <ul>
            {items.map((item, index) => (
                <li key={index}> {item} </li>
            ))}
        </ul>
    );
}
export default App;
```
**Note :-** In the above example, 'map' is used to iterate over the 'items' array & return a list item (`<li>`) for each element. The 'key' prop is used to give each list item a unique identifier, which helps React optimize rendering.

### More on Map :-
**App.jsx :-**
```jsx
import React from 'react';

const App = () => {
    const products = [
        { id: 1, title: 'Sony Xperia', price: 85000 },
        { id: 2, title: 'Iphone-16', price: 90000 },
        { id: 3, title: 'Galaxy S23 Ultra', price: 100000 }
    ]

    return (
        <>
            {products.map((data) => (
                <div key={data.id}>
                    <h1> {data.title} </h1>
                    <p> {data.price} </p>
                </div>
            ))}
        </>
    );
}
export default App;
```
**Note :-** To show list of Array use Map.


**Notable Conditions & Best Practices:**
- **Avoid using array indexes as keys**: If the list order can change, items can be added, or removed, using indexes as keys can cause rendering bugs and performance issues. Always try to use a unique ID from your data (like `data.id`).

---

## XIV. Filter :-
In React, 'filter' is used to create a new array that includes only the elements that pass a specific condition.

**App.jsx :-**
```jsx
import React from 'react';

const App = () => {
    const users = [
        { id: 1, name: 'Suman', active: true },
        { id: 2, name: 'Bharti', active: false },
        { id: 3, name: 'Spiderman', active: true }
    ];

    // Filter the users to get only the active ones
    const activeUsers = users.filter(user => user.active);

    return (
        <ul>
            {activeUsers.map(user => (
                <li key={user.id}> {user.name} </li>
            ))}
        </ul>
    );
}
export default App;
```

---

## XVI. useEffect :-
The 'useEffect' hook is used in React functional components to perform side effect in the components.
Side effects can include thing like data fetching, subscriptions, manually changing the DOM. 'useEffect' is called after the component renders & each update.

**App.jsx :-**
```jsx
import { useState, useEffect } from 'react';

const App = () => {
    const [counter, setCounter] = useState(0);

    useEffect(() => {
        document.title = counter; // changing title dynamically
        console.log(counter);
    }, []); // The empty array []. (dependency array)

    return (
        <>
            <button onClick={() => setCounter(counter+1)}> Click </button>
        </>
    );
}
export default App;
```
**Note :-** If empty array `[]` (dependency array) is blank, then useEffect runs just onces. but if we pass something, if that thing chang then useEffect rerender again.


### Component Lifecycle with useEffect
The `useEffect` hook can replicate the old class component lifecycle methods:
- **ComponentDidMount (Mounting)**: Run once when component loads. Use an empty dependency array `[]`.
- **ComponentDidUpdate (Updating)**: Run when specific variables change. Pass those variables in the dependency array `[count]`.
- **ComponentWillUnmount (Unmounting)**: Run a cleanup function before the component is removed from the screen.

### Cleanup Functions
If you set up an event listener, a timer (setInterval), or a subscription inside `useEffect`, you must clean it up to prevent memory leaks.
```jsx
useEffect(() => {
    const timer = setInterval(() => {
        console.log("Timer running");
    }, 1000);

    // Cleanup function runs when component unmounts or before re-running the effect
    return () => {
        clearInterval(timer);
        console.log("Cleanup: Timer stopped");
    };
}, []);
```

**Notable Conditions & Best Practices:**
- **Rules of Hooks**: Only call hooks at the top level of your component. Never call them inside loops, conditions, or nested functions.

---

## XVII. Data Fetching from API :-
**App.jsx :-**
```jsx
import { useState, useEffect } from 'react';

const App = () => {
    const [data, setData] = useState([]);

    // useEffect to fetchData from JSONPlaceholder API (Any-API)
    useEffect(() => {
        const fetchData = async () => {
            const api = await fetch("https://jsonplaceholder.typicode.com/todos");
            const result = await api.json();
            console.log(result);
            setData(result); // updating the state with fetched data
        }
        fetchData();
    }, []);
}
```
**Note :-** Sometime it will happen's that you will get two output in console, when you console logging the data `console.log(result)` because of the React Life-Cycle methods.

---

## XVIII. Form Handling :-
Form handling in React.js involves managing the state of form inputs & handling form submission.

**Form.jsx :-**
```jsx
import React, { useState } from 'react';

const Form = () => {
    const [name, setName] = useState("");
    const [email, setEmail] = useState("");
    const [pass, setPass] = useState("");

    // function to handle form submission
    const handleSubmit = (e) => {
        e.preventDefault(); // To prevent browser default behaviour
        alert("your form has been submitted");
    }

    return (
        <>
            <form onSubmit={handleSubmit}>
                Name: <input type="text" value={name} onChange={(e) => setName(e.target.value)} />
                Email: <input type="email" value={email} onChange={(e) => setEmail(e.target.value)} />
                Password: <input type="password" value={pass} onChange={(e) => setPass(e.target.value)} />
                <button>Submit</button>
            </form>
        </>
    );
}
export default Form;
```


**Notable Conditions & Best Practices:**
- **Controlled vs Uncontrolled Components**: The example above is a "Controlled Component" because the form data is handled by the React state (`value={name}`). An "Uncontrolled Component" is where form data is handled by the DOM itself, typically using `useRef` to get values when the form is submitted. Controlled components are generally recommended in React.

---

## XIX. Multiple Input Handling :-
**Form.jsx :-**
```jsx
import React, { useState } from 'react';

const Form = () => {
    const [formData, setFormData] = useState({
        name: '',
        email: '',
        message: '',
        age: '',
        password: ''
    });

    // Function to handle input changes
    const handleChange = (e) => {
        const { name, value } = e.target;
        setFormData({ ...formData, [name]: value });
    }

    // Function to handle Submit
    const handleSubmit = (e) => {
        e.preventDefault();
        alert("your form has been submitted");
    }

    return (
        <>
            <form onSubmit={handleSubmit}>
                Name: <input type="text" name="name" value={formData.name} onChange={handleChange} />
                Email: <input type="email" name="email" value={formData.email} onChange={handleChange} />
                Message: <input type="text" name="message" value={formData.message} onChange={handleChange} />
                Age: <input type="text" name="age" value={formData.age} onChange={handleChange} />
                Password: <input type="password" name="password" value={formData.password} onChange={handleChange} />
                <button>Submit</button>
            </form>
        </>
    );
}
export default Form;
```

---

## XXI. React-Router :-
React-Router-Dom is a library used with React.js for handling routing in web applications. It allows you to navigate between different components & pages within a single-page application without requiring a full-page reload.

**Basic Concepts & Components :-**
1. **BrowserRouter :-** The main router component that uses the HTML5 history API to keep your UI in sync with the URL.
2. **Routes :-** A wrapper components that contains all your 'Route' components.
3. **Route :-** Defines a mapping between a URL path & the component that should be rendered.
4. **Link :-** A component that renders a navigable link to different routes in your applications.
5. **useNavigate :-** A hook that allows you to navigate programmatically within your app.

### Installation :-
`npm install react-router-dom`

### Basic setup :-
**App.jsx**
```jsx
import React from 'react';
import { BrowserRouter as Router, Routes, Route } from 'react-router-dom';

const App = () => {
    return (
        <Router>
            <Routes>
                <Route path="/" element={<Home />} />
                <Route path="/about" element={<About />} />
                <Route path="/contact" element={<Contact />} />
            </Routes>
        </Router>
    );
}
export default App;

const Home = () => <h1> Home Page </h1>;
const About = () => <h1> About Page </h1>;
const Contact = () => <h1> Contact Page </h1>;
```

---

## XXII. Route-Creation, Dynamic-Route, Links :-
### Route-Creation & Links :-
**App.jsx :-**
```jsx
import React from 'react';
import { BrowserRouter as Router, Routes, Route, Link } from 'react-router-dom';

const Team = () => <h1> Team Page </h1>;
const Career = () => <h1> Career Page </h1>;
const About = () => <h1> About Page </h1>;

const App = () => {
    return (
        <Router>
            <nav>
                <ul>
                    <li> <Link to="/"> Home </Link> </li>
                    <li> <Link to="/about"> About </Link> </li>
                    <li> <Link to="/career"> Career </Link> </li>
                </ul>
            </nav>
            <Routes>
                <Route path="/" element={<Team />} />
                <Route path="/career" element={<Career />} />
                <Route path="/about" element={<About />} />
            </Routes>
        </Router>
    );
}
export default App;
```

### Dynamic-Routing :-
**App.jsx :-**
```jsx
import React from 'react';
import Home from './Home';
import UserProfile from './UserProfile';
import { BrowserRouter as Router, Routes, Route } from 'react-router-dom';

const App = () => {
    return (
        <Router>
            <Routes>
                <Route path="/" element={<Home />} />
                <Route path="/user/:id" element={<UserProfile />} />
                {/*          ↓               */}
                {/* /user/:id - dynamic route */}
            </Routes>
        </Router>
    );
}
export default App;
```

**Home.jsx :-**
```jsx
import { Link } from 'react-router-dom';

const Home = () => {
    return (
        <div>
            <ul>
                <li> <Link to="/user/1"> User 1 </Link> </li>
                <li> <Link to="/user/2"> User 2 </Link> </li>
                <li> <Link to="/user/3"> User 3 </Link> </li>
            </ul>
        </div>
    );
}
export default Home;
```


### Nested Routes & Outlet (React Router v6)
You can nest routes inside one another. The `<Outlet />` component is used in parent route elements to render their child route elements.
```jsx
import { Outlet, Link } from "react-router-dom";

const Dashboard = () => {
  return (
    <div>
      <h1>Dashboard Menu</h1>
      <nav>
        <Link to="profile">Profile</Link> | <Link to="settings">Settings</Link>
      </nav>
      <hr />
      {/* Child routes will be rendered here */}
      <Outlet /> 
    </div>
  );
};
```
And in `App.jsx`:
```jsx
<Route path="/dashboard" element={<Dashboard />}>
  <Route path="profile" element={<Profile />} />
  <Route path="settings" element={<Settings />} />
</Route>
```

---

## XXIII. React-Router-Hooks - [ useParams, useLocation, useNavigate ] :-
**1. useParams :-**
useParams hook use with dynamic Route Only.

**UserProfile.jsx :-**
```jsx
import React from 'react';
import { useParams } from 'react-router-dom';

export const UserProfile = () => {
    const { id } = useParams();
    return (
        <h1> {id} </h1>
    );
}
```

**2. useLocation :-**
The 'useLocation' hook allows you to access the current location object, which contain information about the URL of the current route. It is very useful when you need the pathname.

**App.jsx :-**
```jsx
import React from 'react';
import { useLocation } from 'react-router-dom';

const App = () => {
    const location = useLocation();
    return (
        <div> Current Path: {location.pathname} </div>
    );
}
export default App;
```

**3. useNavigate :-**
The useNavigate hook is used for programmatically navigating to different route within the application.

**App.jsx :-**
```jsx
import React from 'react';
import { useNavigate } from 'react-router-dom';

const App = () => {
    const navigate = useNavigate();

    const goToHome = () => {
        navigate('/home');
    }

    const goBack = () => {
        navigate(-1); // This will navigate to the previous page
    }

    return (
        <div>
            <button onClick={goToHome}> Go to Home </button>
            <button onClick={goBack}> Go Back </button>
        </div>
    );
}
export default App;
```

---

## XXIV. Dynamic Navigation bar & Conditional Rendering :-
**Navbar.jsx :-**
```jsx
import React, { useState } from 'react';
import { Link, useLocation, useNavigate } from 'react-router-dom';

const Navbar = () => {
    const [isLoggedIn, setIsLoggedIn] = useState(false);
    const location = useLocation();
    const navigate = useNavigate();

    const handleLogin = () => {
        setIsLoggedIn(true); navigate('/dashboard');
    }
    const handleLogOut = () => {
        setIsLoggedIn(false); navigate('/login');
    }

    return (
        <div>
            <ul>
                <li> <Link to="/"> Home </Link> </li>
                { isLoggedIn && (
                    <>
                        <li> <Link to="/dashboard"> Dashboard </Link> </li>
                        <li> <Link to="/profile"> Profile </Link> </li>
                        <li> <button onClick={handleLogOut}> LogOut </button> </li>
                    </>
                )}
                { !isLoggedIn && (
                    <>
                        <li> <Link to="/about"> About </Link> </li>
                        <li> <Link to="/contact"> Contact </Link> </li>
                        <li> <button onClick={handleLogin}> Login </button> </li>
                    </>
                )}
            </ul>
        </div>
    );
}
export default Navbar;
```

---

## XXV. useContext :-
The 'useContext' hook is a React hook that allows the functional components to consume values from a React context. It provides a way for components to access values from a context without having to explicitly pass them through each level of the component tree as props.

### Props Drilling :
Suppose Indian Government wants to send some money to his janta (people) then, first he need to send money to "State Government" then "District" then "Blocks" then "Panchayat" then "Janta (people)".

```text
[Money as props]  IndianGovernment.jsx [भारत सरकार]
    money         ↓
             StateGovernment.jsx [राज्य सरकार]
    money         ↓
             District.jsx [राज्य के जिले (शहर)]
    money         ↓
             Block.jsx [तहसील]
    money         ↓
             Panchayat.jsx [पंचायत (सरपंच आदि)]
    money         ↓
             Janta_People.jsx (Money Receive)
                           [गाँव के लोग]
```
भारत सरकार को अपने जनता को धन राशि भेजने के लिए इन सबसे गुजरना पड़ता था, ये था जब useContext नहीं आया था।


**Notable Conditions & Best Practices:**
- **Prop Drilling vs Context API vs Redux**:
  - **Prop Drilling**: Passing props down 1-2 levels. Perfectly fine and usually preferred for simple data.
  - **Context API**: Passing data (like theme, auth user) to many components at different nesting levels. Good for low-frequency updates.
  - **Redux Toolkit**: Complex global state management with high-frequency updates and complex business logic.

### Let's understands useContext :-
**Step 1 :- Create a Context**
**MyContext.jsx :-**
```jsx
import { createContext } from 'react';

const MyContext = createContext();

export default MyContext;
```

**Step 2 :- Create a provider Component**
**MoneyState.jsx :-**
```jsx
import MyContext from './MyContext.jsx';

const MoneyState = (props) => {
    const money = 10000;

    return (
        <MyContext.Provider value={{ money }}>
            {props.children}
        </MyContext.Provider>
    );
}
export default MoneyState;
```

**Step 3 :- Wrap index.jsx or App.jsx with state [MoneyState]**
**App.jsx :-**
```jsx
import React from 'react';
import People from './People.jsx';
import MoneyState from './MoneyState';

const App = () => {
    return (
        <>
            <MoneyState>
                <People />
            </MoneyState>
        </>
    );
}
export default App;
```

**Step 4 :- use the context (MoneyContext) in child component using useContext Hook.**
**People.jsx :-**
```jsx
import { useContext } from 'react';
import MyContext from './MyContext';

const People = () => {
    const data = useContext(MyContext);
    console.log(data);

    return (
        <>
            <h1> Money = {data.money} </h1>
        </>
    );
}
export default People;
```

---


---

## XXVI. Advanced Hooks [ useRef, useMemo, useCallback ]

### 1. useRef
The `useRef` hook allows you to persist values between renders without causing a re-render. It is commonly used to access DOM elements directly.
```jsx
import React, { useRef } from 'react';

const TextInputWithFocusButton = () => {
  const inputEl = useRef(null);
  
  const onButtonClick = () => {
    // `current` points to the mounted text input element
    inputEl.current.focus();
  };
  
  return (
    <>
      <input ref={inputEl} type="text" />
      <button onClick={onButtonClick}>Focus the input</button>
    </>
  );
}
export default TextInputWithFocusButton;
```

### 2. useMemo
Used to memoize (cache) expensive calculations so they are not re-calculated on every render.
```jsx
const expensiveCalculation = (num) => {
  console.log("Calculating...");
  for (let i = 0; i < 1000000000; i++) { num += 1; }
  return num;
};

// Only re-calculates when `count` changes
const calculation = useMemo(() => expensiveCalculation(count), [count]);
```

### 3. useCallback
Returns a memoized version of the callback function that only changes if one of the dependencies has changed. Useful when passing callbacks to optimized child components that rely on reference equality to prevent unnecessary renders.
```jsx
const memoizedCallback = useCallback(
  () => {
    doSomething(a, b);
  },
  [a, b],
);
```

---

## XXVII. Custom Hooks
Custom hooks let you extract component logic into reusable functions. A custom hook is just a JavaScript function whose name starts with "use" and that may call other Hooks.

**useFetch.js (Custom Hook):**
```jsx
import { useState, useEffect } from "react";

const useFetch = (url) => {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    fetch(url)
      .then((res) => res.json())
      .then((data) => {
        setData(data);
        setLoading(false);
      })
      .catch((err) => {
        setError(err);
        setLoading(false);
      });
  }, [url]);

  return { data, loading, error };
};
export default useFetch;
```
**Using the Custom Hook in App.jsx:**
```jsx
const App = () => {
  const { data, loading, error } = useFetch("https://jsonplaceholder.typicode.com/todos");

  if (loading) return <p>Loading...</p>;
  if (error) return <p>Error occurred!</p>;

  return <div>{JSON.stringify(data)}</div>;
}
export default App;
```

## Redux - Toolkit
### Terminology :-
1. **Redux Store :-** It is a central container that holds the entire state of application.
   **Easy Explanation :-** Assume ki app ek Shopkeeper (dukandaar) ho, aur stockroom hai jhai saare products ko organized aur list karke rkhte ho, jisse pure shop ko easily manage kiya ja ske.
2. **Reducers :-** Reducers are functions in Redux, responsible for specifying how the application's state changes in response to actions. They take the current state & an action as input & return a new state.
   **Easy Explanation :-** Imagine shop me different departments hai, like clothing, electronics, or groceries. Each department has staff members who know how to handle updates their product category.
3. **Slice :-** A slice refers to piece of the application's state & the corresponding reducer logic that handles updates to that piece. It combines a reducer function & the initial state for a specific part of the application state.
   **Easy Explanation :-** Picture of different section in shop for shoes, gadgets or snacks. Each section is like a slice, and there's someone in charge of making sure products are well-stocked & organized.
4. **useSelector :-** To Select with slice want to select
5. **useDispatch :-** To select with function/reducers went to use/dispatch

### Redux - toolkit In Just Four (4) Step
**Step 1 :- Install Redux Toolkit & React - Redux**
```bash
npm install @reduxjs/toolkit react-redux
```

**Step 2 :- Create a Redux Store :-**
`src/redux/store/index.js`
```jsx
import { configureStore } from '@reduxjs/toolkit';

export const store = configureStore({
    reducer: {},
});
```
**Wrap main.jsx or index.jsx with store**
**main.jsx :-**
```jsx
import { store } from './redux/store';
import { Provider } from 'react-redux';

ReactDOM.createRoot(document.getElementById("root")).render(
    <Provider store={store}>
        <App />
    </Provider>
);
```

**Step 3 :- Create a Redux state slice**
Slice means function [Normal function]
`=> redux/counterSlice/index.jsx` :-
```jsx
import { createSlice } from "@reduxjs/toolkit";

export const counterSlice = createSlice({
    name: "counter",
    initialState: 10,
    reducers: {
        increaseBy1: (state) => state + 1,
        decreaseBy1: (state) => state - 1,
        increaseBy10: (state) => state + 10,
        decreaseBy10: (state) => state - 10,
    },
});

export const { increaseBy1, decreaseBy1, increaseBy10, decreaseBy10 } = counterSlice.actions;
export default counterSlice.reducer;
```

**Step 4 :- Import the counterSlice in store & Use Actions**
`src/redux/store/index.js`
```jsx
import { configureStore } from "@reduxjs/toolkit";
import counter from "../counterSlice";

export const store = configureStore({
    reducer: {
        counter: counter,
    },
});
```

**Use Redux State & Actions in React Component**
```jsx
import { useSelector, useDispatch } from 'react-redux';
import { increaseBy1, decreaseBy1, increaseBy10, decreaseBy10 } from './redux/counterSlice';

const App = () => {
    const counter = useSelector((state) => state.counter);
    const dispatch = useDispatch();

    return (
        <>
            <h1> {counter} </h1>
            <button onClick={() => dispatch(increaseBy1())}> Increase by 1 </button>
            <button onClick={() => dispatch(decreaseBy1())}> Decrease by 1 </button>
            <button onClick={() => dispatch(increaseBy10())}> Increase by 10 </button>
            <button onClick={() => dispatch(decreaseBy10())}> Decrease by 10 </button>
        </>
    );
}
export default App;
```


### Handling Asynchronous Logic (createAsyncThunk)
To handle async logic (like API fetching) in Redux Toolkit, we use `createAsyncThunk`.
```jsx
import { createSlice, createAsyncThunk } from '@reduxjs/toolkit';

// 1. Create the thunk
export const fetchUserById = createAsyncThunk(
  'users/fetchByIdStatus',
  async (userId, thunkAPI) => {
    const response = await fetch(`https://jsonplaceholder.typicode.com/users/${userId}`);
    return await response.json();
  }
)

// 2. Add extraReducers to the slice
const userSlice = createSlice({
  name: 'users',
  initialState: { entities: [], loading: 'idle' },
  reducers: {},
  extraReducers: (builder) => {
    builder
      .addCase(fetchUserById.pending, (state) => {
        state.loading = 'loading';
      })
      .addCase(fetchUserById.fulfilled, (state, action) => {
        state.loading = 'succeeded';
        state.entities.push(action.payload);
      })
  },
})
export default userSlice.reducer;
```
