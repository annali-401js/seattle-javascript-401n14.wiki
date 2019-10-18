# Express

## [Using Express Middleware](https://expressjs.com/en/guide/using-middleware.html)
- Express is a routing and middleware web framework
- An Express application is essentially a series of middleware function calls
- `Middleware` functions are functions that have access to the request object (req), the response object (res), and the next middleware function in the application’s request-response cycle
- The next middleware function is commonly denoted by a variable named `next`
- Middleware functions can perform the following tasks:
   - Execute any code
   - Make changes to the request and the response objects
   - End the request-response cycle
   - Call the next middleware function in the stack
- Application-level middleware
   - app.use()
   - app.METHOD() functions
- Router-level middleware
   - router.use()
   - router.METHOD() function
- Error-handling middleware
   - You must provide four arguments to identify it as an error-handling middleware function

## [Express Middleware](https://www.tutorialspoint.com/expressjs/expressjs_middleware.htm)

## Video
- [Express Middleware Explained](https://www.youtube.com/watch?v=9HOem0amlyg)

## Additional Resources
- [Using Express Routing](https://expressjs.com/en/guide/routing.html)
- [Supertest](https://github.com/visionmedia/supertest)
- [Express Middleware List](https://expressjs.com/en/resources/middleware.html)
- [HTTP Status Codes](https://www.restapitutorial.com/httpstatuscodes.html)