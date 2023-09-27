## CRUD

### Create

- While the initial request is loading the create entry form, all input are visible as skeletons
- Sending request after user pressed save button or enter key:
  - Before 
    - Form gets validated an shows errors in the specific input
  - While 
    - All inputs are disabled
  - After
    - The user get navigated to the edit page
    - The listing table get refreshed


## Error Handling

### Handling API Responses

There are two primary types of errors to consider:

1. Errors originating from the HTTP server, indicated by status codes such as 404, 500, and 502.
2. Errors arising from the API endpoint itself, triggered by the application's own code.

Unlike the REST approach, we distinguish between cases 1 and 2. This means that any unexpected issue in your API endpoint will result in a 500 internal server error. On the client side, any response other than 200 will display the critical error page. An exception to this rule is the 401 status code, indicating a missing or invalid token in the request.

Expected error scenarios, like logging in with incorrect credentials, will still return a 200 status code along with the error message embedded within the response. These types of errors should be handled gracefully on the client side, without being tracked in server logs or other tracking tools.

This approach to error handling makes it clear which errors need to be reported and fixed on the server side, and which errors are expected and should be handled on the client side.

An example of how **not** to handle errors is as follows:
- Making a Fetch API call to the URL /api/cars/123
- The API returns a 404 HTTP status code

In this scenario, the error is not crucial for the HTTP infrastructure but generates a log entry on the server. The client needs to handle the 404 status code. However, if the client were to call /api/aNotExistingUrl/123, this error wouldn't be detected, as 404 errors are routinely generated on the server side.

To handle this example correctly, the API should respond with a 200 HTTP status code and the content: {notFound: 'Entry with id 123 does not exist'}.
