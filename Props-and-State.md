# Props and State

## [setState Explained](https://css-tricks.com/understanding-react-setstate/)
- React components with state render UI based on that state
   - When the state of components changes, so does the component UI
- `setState()` is the only legitimate way to update state after the initial state setup
- The reconciliation process is the way React updates the DOM, by making changes to the component based on the change in state
- When the request to setState() is triggered, React creates a new tree containing the reactive elements in the component (along with the updated state)
   - This tree is used to figure out how the Search component’s UI should change in response to the state change 
    by comparing it with the elements of the previous tree
   - React knows which changes to implement and will only update the parts of the DOM where necessary

## [Functional vs Class Components](https://medium.com/@Zwenza/functional-vs-class-components-in-react-231e3fbd7108)
- A functional component is just a plain JavaScript function which accepts props as an argument and returns a React element
- A class component requires you to extend from React.Component and create a render function which returns a React element
- Functional component are much easier to read and test 

## [Handling Events](https://reactjs.org/docs/handling-events.html)
- React events are named using camelCase
- With JSX you pass a function as the event handler, rather than a string
- You cannot return false to prevent default behavior in React
   - You must call preventDefault explicitly `e.preventDefault();`
- In JavaScript, class methods are not bound by default
   - If you forget to bind this.handleClick and pass it to onClick, this will be undefined when the function is 
    actually called

## [Forms](https://reactjs.org/docs/forms.html)
- In HTML, form elements such as <input>, <textarea>, and <select> typically maintain their own state and update it based on user input
- In React, mutable state is typically kept in the state property of components, and only updated with setState()
- We can combine the two by making the React state be the “single source of truth”
   - Then the React component that renders a form also controls what happens in that form on subsequent user input
   - “controlled component”
- With a controlled component, every state mutation will have an associated handler function
   I - This makes it straightforward to modify or validate user input
- In React, a <textarea> uses a value attribute instead
   - This way, a form using a <textarea> can be written very similarly to a form that uses a single-line input
- React, instead of using this selected attribute, uses a value attribute on the root select tag
- When you need to handle multiple controlled input elements, you can add a name attribute to each element and let the handler function choose what to do based on the value of event.target.name

## Additional Resources
- [State and Lifecycle](https://reactjs.org/docs/state-and-lifecycle.html)

## Bookmark
- [Components and Props](https://reactjs.org/docs/components-and-props.html)