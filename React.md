# Using React and Babel Without a Bundle via CDN 

This guide explains how to set up **React** and **Babel** without a bundler like Vite, using **CDN links** for a quick and simple setup. React can be used to replace jQuery for DOM manipulations and event handling, providing a more modern and component-driven approach to building web interfaces.

To use react, the file must reference the necessary React and Babel scripts via CDN. React is usually rendered inside the HTML part of the PHP file, while the JavaScript (React) logic is typically written in external .js or -jsx files.

This is configuration requires adding the following scripts to the executable file:
```
<script src="https://unpkg.com/react@18/umd/react.development.js"></script>
<script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"></script>
<script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
```

Example of React setup in a sample *index.php* file:
```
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
## Create a react component *(Unfinished)*

There are different ways to create a React component, depending on how you want to structure your code. You can define it directly in the executable file or place it in a separate file for reuse.

The following examples demonstrates how to create and use a React component:

***To be continued…***

