# Readings: Node Ecosystem

##  The Module Wrapper
- Node.js wraps a modules code in a function wrapper before it is executed 

       (function(exports, require, module, __filename, __dirname) {
       // Module code actually lives in here
       });

- Keeps top-level variables scoped to the module rather than the global object.
- It helps to provide some global-looking variables that are actually specific to the module, such as:
   - The module and exports objects that the implementor can use to export values from the module.
   - The convenience variables __filename and __dirname, containing the module's absolute filename and directory 
     path.

## Test Driven Development (TDD)
### Why?
1. It forces one to think
   - What are you trying to achieve? 
2. It makes debugging easier
3. It makes coding more fun

### What is TDD?
- Where you write tests before you write application code
- Steps to TDD:
   - Red: Write a test and make sure it fails.
   - Green: Write the simplest, easiest possible code to make the test pass.
   - Refactor: Optimize and/or simplify the application code, making sure that all the tests still pass.
   - Once you finish step 3, you start the cycle again by writing another test.
- Writing tests
   - Write the simplest test possible first
   - Tests are written in the form: Describe [thing]. It should [do something]
   - Checking: expect(actualValue).to.equal.(expectedValue)
      - Use equal when comparing numbers, strings, or booleans, and use eql when comparing arrays or objects
   - No module code until there’s a failing test. 
   - When your tests pass, refactor your code

