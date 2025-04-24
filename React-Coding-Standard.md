This document serves as a supplementary layer to the existing [code standards](https://github.com/HGustavs/LenaSYS/wiki/Code-standard), specifically addressing React development practices. Before implementing React to the code it is important that you follow the [Documentation for React](https://github.com/HGustavs/LenaSYS/wiki/React) on how to implement the library and which features we use.

## Review Considerations of Importance
* Component-based architecture is fundamental - build reusable components
* Keep component structure simple and focused
* Prefer functional components for simple UI elements
* Use class components for stateful logic and event handling
* Inline styling should be avoided - use CSS classes instead
* CSS/Styling should always be in its own file
* Use proper props handling with clear naming
* Static rendering is preferred when possible for performance
* Minimize external dependencies - vanilla React is preferred

## Code Standard for React Development

* Text that uses <-- are used for commenting the coding style only, and are not part of the code nor the comments in the file
* Three periods ... denotes any section of random code
* We use tabs rather than spaces and each tab corresponds to 2 spaces
* Component names use PascalCase naming convention (e.g., `ProductList`, `Sidebar`)
* All variables use camelCase naming standard (e.g., `productNames`, `handleClick`)
* All props should have descriptive names that clearly indicate their purpose
* No inline CSS in JSX markup - use className with external CSS files

### Component Structure

Components can be created in the [shared component folder](https://github.com/HGustavs/LenaSYS/tree/master/Shared/components) (/LenaSYS/Shared/components/) or, if more appropriate, directly in the file you're working on. However, the [component folder](https://github.com/HGustavs/LenaSYS/tree/master/Shared/components) is preferred.

## ~~~~! DO NOT FORGET TO WRITE COMMENTS ABOUT YOUR COMPONENTS FOR EASY FUTURE USE !~~~~

#### Functional Components
```jsx
// Simple functional component with props
function Product(props) {
  return <h1>{props.name}</h1>;
}

// Functional component with children props
function Sidebar(props) {
  return <div className='sidebar'>{props.children}</div>;
}

// Usage of components
function App() {
  return (
    <div>
      <Product name="Car A" />
      <Product name="Car B" />
      <Product name="Lorry A" />
    </div>
  );
}
```

#### Class Components for Stateful Logic
```jsx
// Class component with state and event handling
class Product extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      color: props.color,
      name: props.name
    };  
    this.handleClick = this.handleClick.bind(this);
  }
  
  handleClick() {
    alert("Hello!");
    this.setState({color: "Green"});  
  }  
  
  render() {
    return (
      <button onClick={this.handleClick}>
        {this.state.name} {this.state.color}
      </button>
    );
  }
}
```

### File Organization and Imports

```html
<!-- Main HTML file structure -->
<!DOCTYPE html>
<html>
<head>
  <title>React Example</title>
  <link rel="stylesheet" href="ComponentName.css">
</head>
<body>
  <!-- Root element for React rendering -->
  <div id="content"></div>
  
  <!-- React library imports -->
  <script src="https://unpkg.com/babel-standalone@6/babel.min.js"></script>
  <script src="https://unpkg.com/react@16/umd/react.development.js" crossorigin></script>
  <script src="https://unpkg.com/react-dom@16/umd/react-dom.development.js" crossorigin></script>
  
  <!-- Separate component files -->
  <script type="text/babel" src='React Subcomponent product.js'></script>
  <script type="text/babel" src='React Subcomponent app.js'></script>
  
  <!-- Main script -->
  <script type="text/babel">
    ReactDOM.render(
      <App />,
      document.getElementById('content')
    );
  </script>
</body>
</html>
```
### File Organization and Imports (CSS)
```
.Red {
  color: red;
}

.Green {
  color: green;
}
```

### State Management

```jsx
// Initialize state in constructor
constructor(props) {
  super(props);
  this.state = {
    color: props.color,
    name: props.name
  };  
  
  // Always bind event handlers in constructor
  this.handleClick = this.handleClick.bind(this);
}

// Update state with setState method
handleClick() {
  // Do not modify state directly, use setState
  this.setState({color: "Green"});  
}

// Access state in render method
render() {
  return (
    <button onClick={this.handleClick}>
      {this.state.name} {this.state.color}
    </button>
  );
}
```

### Event Handling

```jsx
// Event handler method
handleChange(e) {
  this.setState({ort: e.target.value});  
}

// Bind in constructor
constructor(props) {
  super(props);
  this.state = {
    ort: "Arjeplog"
  };  
  this.handleChange = this.handleChange.bind(this);
}

// Usage in JSX
render() {
  return (
    <input onChange={this.handleChange} />
  );
}
```

### Conditional Rendering

```jsx
// Conditional rendering with if/else in render method
render() {
  if (this.state.color == "Red") {
    return (
      <button 
        className={this.state.color} 
        onClick={this.handleClickRed}>
        {this.state.name}
      </button>
    );
  } else {
    return (
      <button 
        className={this.state.color} 
        onClick={this.handleClickGreen}>
        {this.state.name}
      </button>
    );
  }
}
```

### List Rendering

```jsx
// Rendering lists with map
render() {
  const listItems = this.props.productNames.map((name) =>
    <li key={name}>{name}</li>  
  );
  return (
    <ul>{listItems}</ul>
  );
}

// Using child components in lists
render() {
  const listItems = this.props.codes.map((code) =>
    <Product 
      key={code.code} 
      name={code.name} 
      color={code.color} 
    />  
  );
  return (
    <ul>{listItems}</ul>
  );
}
```

### Data Fetching

```jsx
// Basic fetch in component mount
async function getData() {
  const response = await fetch("../Avancerad-Webb-API/Climatecodes.php", {
    method: 'POST',
    headers: { 'Content-Type': 'application/json'}
  })
  .then((response) => response.json())
  .then(data => {
    console.log(data);
    ReactDOM.render(
      <ProductList codes={data} />,
      document.getElementById('content')
    );        
  });
}

// Fetch with click event
async handleClick() {
  const response = await fetch("../Avancerad-Webb-API/Ort.php", {
    method: 'POST',
    headers: { 'Content-Type': 'application/json'},
    body: JSON.stringify({ort: this.state.ort})
  })
  .then((response) => response.json())
  .then(data => {
    console.log(data);
    this.setState({data: data});  
  });
}
```

### Dynamic Updates and Timers

```jsx
// Clock component with periodic updates
function tick() {
  const element = (
    <div>
      <h1>Clock</h1>
      <h2>{new Date().toLocaleTimeString()}</h2>
    </div>
  );
  ReactDOM.render(element, document.getElementById('content'));
}

setInterval(tick, 1000);
```

### Form Handling

```jsx
// Form input with state binding
class Product extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      ort: "Arjeplog"
    };  
    this.handleChange = this.handleChange.bind(this);
  }
  
  handleChange(e) {
    this.setState({ort: e.target.value});  
  }

  render() {
    return (
      <div>
        <input onChange={this.handleChange} />
        <p>current ort: {this.state.ort}</p>
      </div>
    );
  }
}
```

### Props Handling

```jsx
// Pass simple data as props
<Product name="Car A" color="Red" />

// Pass arrays as props
var productNames = ["Car A", "Boat A", "Car B"];
<ProductList productNames={productNames} />

// Access props in functional components
function Product(props) {
  return <h1>{props.name}</h1>;
}

// Access props in class components
constructor(props) {
  super(props);
  this.state = {
    color: props.color,
    name: props.name
  };  
}
```

### Passing Children Props

```jsx
// Component that accepts children
function Sidebar(props) {
  return <div className='sidebar'>{props.children}</div>;
}

// Usage with children
function App() {
  return (
    <Sidebar>
      <h1>Content</h1>
      hello
    </Sidebar>
  );
}
```

### Component Reuse

```jsx
// Reusing component with different props
function App() {
  return (
    <div>
      <Product name="Car A" />
      <Product name="Car B" />
      <Product name="Lorry A" />
    </div>
  );
}
```

### Static vs. Dynamic Rendering

```jsx
// Static rendering example
var element = <h1>Hello World</h1>;

ReactDOM.render(
  element,
  document.getElementById('content')
);

// Dynamic rendering with variables
var product = "Car";
var element = <h1>We Sell: {product}</h1>;

ReactDOM.render(
  element,
  document.getElementById('content')
);
```

### Styling

```jsx
// CSS in head section
<head>
  <link rel="stylesheet" href="ComponentName.css">
</head>

// Using CSS classes in components
return <div className='sidebar'>{props.children}</div>;

// Conditional class application
<button className={this.state.color} onClick={this.handleClickRed}>
  {this.state.name}
</button>
```

### JavaScript vs. React Comparison

#### JavaScript Approach:
```javascript
// Vanilla JavaScript for DOM manipulation
var product = 'Car';
var str = `<h1>We sell: ${product}</h1>`; 
document.getElementById("content").innerHTML = str;

// JavaScript timer update
function tick() {
  const element = `
    <div>
      <h1>Clock</h1>
      <h2>${new Date().toLocaleTimeString()}</h2>
    </div>`;
  document.getElementById('content').innerHTML = element;
}

setInterval(tick, 1000);
```

#### React Approach:
```jsx
// React for rendering components
var product = "Car";
var element = <h1>We Sell: {product}</h1>;

ReactDOM.render(
  element,
  document.getElementById('content')
);

// React timer update
function tick() {
  const element = (
    <div>
      <h1>Clock</h1>
      <h2>{new Date().toLocaleTimeString()}</h2>
    </div>
  );
  ReactDOM.render(element, document.getElementById('content'));
}

setInterval(tick, 1000);
```
