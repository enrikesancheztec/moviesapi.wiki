# Main Role of @RestController Components
REST controllers are responsible for handling incoming HTTP requests and sending responses to the client. Here are their key functions:

1. Expose Endpoints
* Define specific routes so clients can interact with your application.
* Routes are configured using annotations like @RequestMapping or its variants, such as @GetMapping, @PostMapping, etc.

2. Handle HTTP Requests
* Manage different types of HTTP requests: GET, POST, PUT, DELETE, etc.
* Extract data from requests through parameters, headers, bodies, or path variables.

3. Send Responses in JSON or XML Format
* The data returned by the controller methods is automatically serialized (default is JSON) thanks to libraries like Jackson.

4. Validation and Error Handling
* You can validate incoming data using annotations like @Valid and handle errors via custom exceptions or annotations like @ExceptionHandler.

## Example of a @RestController:
https://github.com/enrikesancheztec/moviesapi/blob/main/src/main/java/com/kikesoft/moviesapi/controller/MoviesController.java

## Conclusion
The @RestController is essential for building REST APIs in Spring Boot projects. It simplifies handling HTTP requests and data serialization, making it a powerful tool for modern applications based on web services. 

## References:
https://www.baeldung.com/spring-controller-vs-restcontroller
