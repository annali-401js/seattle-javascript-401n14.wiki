# Reading: Routing and Component Composition

## [React Basics Recap](https://www.freecodecamp.org/news/these-are-the-concepts-you-should-know-in-react-js-after-you-learn-the-basics-ee1d2f4b8030/)
- The Component Lifecycle
   - Details the life of a component
   - A component can only be in one stage at a time
      - It starts with mounting and moves onto updating
      - It stays updating perpetually until it gets removed from the virtual DOM
       - Then it goes into the unmounting phase and gets removed from the DOM
- Mounting
   - The first method that runs is the constructor method
      - Typically, the constructor is where you would initialize component state
   - Render method which returns your JSX.
- Updating
   - This phase is triggered every time state or props change
- Unmounting
   - Last stage of the component lifecycle 
   - You should use this method to clean up any open connections such as WebSockets or intervals
- Higher-Order Components
   - A higher-order component is a function that takes a component and returns a new component
   - Extremely useful because they let us reuse code and remove bloat
- React State and setState()
   - When there’s a state change, React will trigger a re-render on that component
   -  The only way you should change state is via the setState method
- React Context
   - Allows you to create global context objects that can be given to any component you make

## [Props.children](https://codeburst.io/a-quick-intro-to-reacts-props-children-cb3d2fce4891)
-  It is used to display whatever you include between the opening and closing tags when invoking a component

## [Browser Router Tutorial](https://blog.pshrmn.com/simple-react-router-v4-tutorial/)
- The Router
   - When starting a new project, you need to determine which type of router to use
      - For browser based projects, there are <BrowserRouter> and <HashRouter> components
         - <BrowserRouter> should be used when you have a server that will handle dynamic requests (knows how to 
            respond to any possible URI)
         - <HashRouter> should be used for static websites (where the server can only respond to requests for 
            files that it knows about)
- History
   - Each router creates a history object, which it uses to keep track of the current location and re-render the 
     website whenever that changes
- Rendering a <Router>
   - Router components only expect to receive a single child element
- The <App>
   - Our application is defined within the <App> component
- Routes
   - The <Route> component is the main building block of React Router
   - Anywhere that you want to only render content based on the location’s pathname, you should use a <Route> 
     element
   - Path
      - A <Route> expects a path prop, which is a string that describes the pathname that the route matches 
- Links
   - React Router provides a <Link> component to prevent page reload

## Additional Resources
- [Composition vs Inheritance](https://reactjs.org/docs/composition-vs-inheritance.html)

## Bookmark
- [Browser Router API Docs](https://reacttraining.com/react-router/web/api)