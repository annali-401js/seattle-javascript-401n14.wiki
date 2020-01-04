# Hooks API

## [Hooks API](https://reactjs.org/docs/hooks-overview.html)
- Let you use state and other React features without writing a class
- useState is a Hook, we call it inside a function component to add some local state to it
   - useState returns a pair: the current state value and a function that lets you update it
- The only argument to useState is the initial state
- Declaring multiple state variables

      `function ExampleWithManyStates() {
       // Declare multiple state variables!
       const [age, setAge] = useState(42);
       const [fruit, setFruit] = useState('banana');
       const [todos, setTodos] = useState([{ text: 'Learn Hooks' }]);
       // ...
       }`

- Hooks are functions that let you “hook into” React state and lifecycle features from function components
- Only call Hooks at the top level. Don’t call Hooks inside loops, conditions, or nested functions
- Only call Hooks from React function components

## [Effects Hook](https://reactjs.org/docs/hooks-effect.html)

## Additional Resources
- [Global State Management with Hooks](https://blog.usejournal.com/global-state-management-with-react-hooks-5e453468c5bf)

## Video
- [Making sense of hooks](https://medium.com/@dan_abramov/making-sense-of-react-hooks-fdbde8803889)

## Bookmark 
- [Use Hooks](https://usehooks.com/)
- [Hooks List](https://github.com/rehooks/awesome-react-hooks)
- [Hooks API Reference](https://reactjs.org/docs/hooks-reference.html)