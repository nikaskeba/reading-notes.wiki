[Component-Based Architecture](https://www.tutorialspoint.com/software_architecture_design/component_based_architecture.htm)

What is a “component”? In React, a component is a reusable piece of the user interface (UI). Think of it as a building block or a widget. Each component is responsible for rendering a part of the UI and can have its own state, logic, and rendering methods. Components can be combined and nested within other components to build more complex UIs.
What are the characteristics of a component?
Reusability: Components are designed to be reusable. For example, a button component can be used in multiple places across an application.

Encapsulation: Components encapsulate their own logic, structure, and presentation. The internal workings of a component are hidden from the outside world.

State: Class-based components (and function components using hooks) can maintain their own state. State is a way to store information that can change over time and affect the component's render output.

Props: Components can receive inputs, called "props", from their parent components. Props are read-only and help components communicate with each other.

Lifecycle Methods: Class-based components in React have lifecycle methods that get executed at different stages of a component's life, such as when it's mounted to the DOM or updated.

Render Method: Every React component has a render method (or its equivalent in function components) that returns what should be displayed on the screen.

Composability: Components can be nested within other components, enabling the creation of complex UIs from simpler building blocks.

What are the advantages of using component-based architecture?
[What is Props and How to Use it in React](https://itnext.io/what-is-props-and-how-to-use-it-in-react-da307f500da0#:~:text=%E2%80%9CProps%E2%80%9D%20is%20a%20special%20keyword,way%20from%20parent%20to%20child)

What is “props” short for?
Props stand for properties and is a special keyword in React
Props are being passed to components like function arguments
Props can only be passed to components in one way (parent to child)
Props data is immutable (read-only)

How are props used in React?
What is the flow of props? - Top-Down/Unidirectional: