## Error handling

### API response

Any unexpected case will throw an error with a http status code (401, 404, 500, etc). Client side, all responses not equal 200 show the critical error page.

Any expected error case, for example loggin in with wrong credentials, will return with 200 and the error message inside the response.
This kind of errors needed to be handled friendly on client side, and not tracked in server log or any kind of tracking tool.

With this case of error handling, it is clear which kind of error need to get reported and should be fixed and which kind of error is known and get handled client side.

A typical example of how it should NOT be done is: 
- Fetch api with url /api/cars/123
- The api return a 404 http status code

In this case, the error is not important for the http infrastructure but create a log entry into the server. The client need to handle 404 status code. But if the client call /api/aNotExistingUrl/123, this error will not get detected because 404 are spammed server side all time.

To handle this example propertly, the api should return a 200 http status code with {notFound: 'Entry with id 123 does not exists'} as response content.