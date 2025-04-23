# React and Babel Without a Bundle via CDN 

This page explains how to set up **React** and **Babel** without a bundler like Vite, using **CDN links** for a quick and simple setup.  It also covers different ways to create and use React components. For coding standards and conventions in React, refer to the [React Coding Standard](https://github.com/HGustavs/LenaSYS/wiki/React-Coding-Standard).

React can be used to replace jQuery for DOM manipulations and event handling, providing a more modern and component-driven approach to building web interfaces. To use react, your file must reference the necessary React and Babel scripts via CDN. React is usually rendered within the HTML portion of a PHP file, while the JavaScript (React) logic is typically written in external `.js` or `-jsx` files.


React can use and read JS, which makes it efficient for creating dynamic UIs by enabling logic-driven rendering, state management, and component reusability within the JSX syntax.
### React and Babel Setup
To configure React and Babel, include the following CDN links in your file:
```jsx
<script src="https://unpkg.com/react@18/umd/react.development.js"></script>
<script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"></script>
<script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
```

### Example of React Setup in a Sample `index.php` File
```jsx
<!DOCTYPE html>
<html lang="en">
    	<head>
    	    	<meta charset="UTF-8">
    	    	<meta name="viewport" content="width=device-width, initial-scale=1.0">
    	    	<script src="https://unpkg.com/react@18/umd/react.development.js"></script>
    	    	<script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"></script>
    	    	<script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    	</head>
<body>
    	<div id="root"></div>
   	<script type="text/babel" src="app.js"></script>
</body>
</html>

```
## Creating a React Component

React components can be created in different ways depending on the structure and usage. You can define a component directly in the file where it’s needed or place it in a separate file for reuse. For better maintainability, scalability, and clarity, it's recommended to place each React component in its own folder, preferably under `/LenaSYS/Shared/components/Button.js`.

### Example: React Component Defined in a Separate File

React component `Button.js` defined in `/LenaSYS/Shared/components/Button.js`:
```jsx
class Button extends React.Component {
    render() {
        const { onClick, children, ...rest } = this.props;
        return (
            <button onClick={onClick}{...rest}>
                {children}
            </button>
        );
    }
}
```
`render()` is a method required in class components that returns the JSX to be rendered.

`onClick` is a function passed as a prop to handle click events.

`children` refers to anything placed between `<button>...</button>` tags, such as text or icons.

`...rest` collects any additional props (e.g. className, id, title etc.) and passes them to the button.

**Equivalent alternatives to** `Button.js`  

Using a functional component:
```jsx
const Button = ({ onClick, children, ...rest }) => {
    return (
        <button onClick={onClick} {...rest}>
            {children}
        </button>
    );
}
```
Or using the `function` syntax:
```jsx
function Button({ onClick, children, ...rest }) {
    return (
        <button onClick={onClick} {...rest}>
            {children}
        </button>
    );
}
```
### Referencing the External React Component in for Instance `sectioned.php`
`sectioned.php` can be found at `/LenaSYS/DuggaSys/sectioned.php`  

To use a React component, reference it in your PHP file like this:
```jsx
<script type="text/babel" src="../Shared/components/Button.js"></script>
```
### Prerequisite: Adding CDN Links for React and Babel in `sectioned.php`
Make sure to include the necssary CDN links for React and Babel:
```jsx
<script src="../Shared/js/jquery-1.11.0.min.js"></script>
<script src="../Shared/js/jquery-ui-1.10.4.min.js"></script>
<script src="https://unpkg.com/react@18/umd/react.development.js"></script>
<script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"></script>
<script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>

<script type="text/babel" src="../Shared/components/Button.js"></script>

<script src="../Shared/dugga.js"></script>
<script src="sectioned.js"></script>
```
### Rendering the External React Component
In React, especially when working in a mixed environment like HTML or PHP, it's considered best practice to define components that render other components when building larger or more interactive features. However, for smaller and simpler interactions, it’s often more convenient to define and render them directly within the HTML structure.

For example, to render an external `Button.js` component, you can define a wrapper component in your main executable file (like `sectioned.php`) outside the HTML structure:
```jsx
<!-- Confirm Section Dialog START -->
	<div id='sectionConfirmBox' class='loginBoxContainer display_none'>
		<div id="deleteConfirmBox" class='formBox DarkModeBackgrounds DarkModeText'>
			<div class='formBoxHeader'>
					<h3>Confirm deletion</h3>
					<div class="cursorPointer" onclick='confirmBox("closeConfirmBox");' title="Close window">x</div>
			</div>
			<div id="deleteConfirmText" class="formBody">
					<h4>Are you sure you want to delete selected items?</h4>
					<p>(You can always undo!)</p>
			</div>
			<div id="deleteBtnPlacement" class="formFooter" ></div>
		</div>
	</div>
	
	<script type="text/babel">
		function ConfirmButtons() {
			return (
				<>
					<Button id="delete-item-button" className="submit-button" title="Yes" onClick={() => confirmBox("deleteItem")}> Yes </Button>
					<Button id="close-item-button" className="submit-button" title="No" onClick={() => confirmBox("closeConfirmBox")}> No </Button>
				</>
			);
		}
		ReactDOM.createRoot(document.getElementById('deleteBtnPlacement')).render(<ConfirmButtons />)
	</script>
	<!-- Confirm Section Dialog END -->

```
Alternatively, for smaller components, you can render them directly within the HTML structure like this:
```jsx
<!-- Confirm Section Dialog START -->
<div id='sectionConfirmBox' class='loginBoxContainer display_none'>
	<div id="deleteConfirmBox" class='formBox DarkModeBackgrounds DarkModeText'>
		<div class='formBoxHeader'>
				<h3>Confirm deletion</h3>
				<div class="cursorPointer" onclick='confirmBox("closeConfirmBox");' title="Close window">x</div>
		</div>
		<div id="deleteConfirmText" class="formBody">
				<h4>Are you sure you want to delete selected items?</h4>
				<p>(You can always undo!)</p>
		</div>
		<div id="deleteBtnPlacement" class="formFooter" >
			<script type="text/babel">
				ReactDOM.createRoot(document.getElementById('deleteBtnPlacement')).render(
					<>
						<Button id="delete-item-button" className="submit-button" title="Yes" onClick={() => confirmBox("deleteItem")}> Yes </Button>
						<Button id="close-item-button" className="submit-button" title="No" onClick={() => confirmBox("closeConfirmBox")}> No </Button>
					</>
				)
			</script>
		</div>
	</div>
</div>
<!-- Confirm Section Dialog END -->
```

### Clearer and Streamlined Example of Creating and Using a React Component.
For a more structured example of using React components, refer to `React Subcomponent app.js` and `React Subcomponent linked.html`

- `React Subcomponent app.js` can be found at [Web programming](https://github.com/LenaSYS/Webbprogrammering-Examples/tree/master/Examples%20React):

```jsx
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
- `React Subcomponent linked.html`can be found at [Web programming](https://github.com/LenaSYS/Webbprogrammering-Examples/tree/master/Examples%20React):
```jsx
<!DOCTYPE html>
<html>
<head>
<title>React Example</title>
</head>
<body>
<script src="https://unpkg.com/babel-standalone@6/babel.min.js"></script>
<script src="https://unpkg.com/react@16/umd/react.development.js" crossorigin></script>
<script src="https://unpkg.com/react-dom@16/umd/react-dom.development.js" crossorigin></script>
<div id="content"></div>

<script type="text/babel" src='React Subcomponent app.js'></script>
<script type="text/babel" src='React Subcomponent product.js'></script>
  
<script type="text/babel">

ReactDOM.render(
  <App />,
  document.getElementById('content')
);

</script>

</body>
</html>
```

