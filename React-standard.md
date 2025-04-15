This document serves as a supplementary layer to the existing [code standards](https://github.com/HGustavs/LenaSYS/wiki/Code-standard), specifically addressing React development practices. Before implementing React to the code it is important that you follow the [Documentation for React](https://github.com/HGustavs/LenaSYS/wiki/React) on how to implement the library and which features we use. 

## Naming Conventions

- **Components**: PascalCase (e.g., `CourseActionButton`)
  - Naming the components using PascalCase makes it very clear that it is a React component and not an ordinary class.
- **Props**: camelCase (e.g., `onClickHandler`)
- **Event Handlers**: `handle` prefix (e.g., `handleClick`)
- **Boolean Props**: `is`, `has`, or `should` prefix (e.g., `isVisible`)
- **Files**: Match component name (e.g., `CourseActionButton.js`)
