# 🚧 THIS PAGE IS UNDER CONSTRUCTION 🚧

This document serves as a supplementary layer to the existing [code standards](https://github.com/HGustavs/LenaSYS/wiki/Code-standard), specifically addressing React development practices. Before implementing React to the code it is important that you follow the [Documentation for React](https://github.com/HGustavs/LenaSYS/wiki/React) on how to implement the library and which features we use.

## Naming Conventions

- **Components**: PascalCase (e.g., `CourseActionButton`)
  - Naming the components using PascalCase makes it very clear that it is a React component and not an ordinary class.
- **Props**: camelCase (e.g., `onClickHandler`)
- **Event Handlers**: `handle` prefix (e.g., `handleClick`)
- **Boolean Props**: `is`, `has`, or `should` prefix (e.g., `isVisible`)
- **Files**: Match component name (e.g., `CourseActionButton.js`)

## Component Structure
### Functional Components

* Follow this structure for functional component declarations:
```
function ComponentName(props) {
  // Component logic
  return (
    // JSX
  );
}
```

# ## 
### Example Code from [Webbprogrammering](https://github.com/LenaSYS/Webbprogrammering-Examples/blob/master/Examples%20React/React%20Subcomponent.html) course

```
// Product component receives and displays a name prop
function Product(props) {
  return <h1>{props.name}</h1>;
}

// App component acts as the container and composes multiple Product components
function App() {
  return (
    <div>
      <Product name="Car A" />
      <Product name="Car B" />
      <Product name="Lorry A" />
    </div>
  );
}

// Mount the application to a specific DOM element
ReactDOM.render(
  <App />,
  document.getElementById('content')
);