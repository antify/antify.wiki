## Error handling

### API response

Any unexpected case will throw an error with a http status code (401, 404, 500, etc). Client side, all responses not equal 200 show the critical error page.

Any expected error case, for example loggin in with wrong credentials, will return with 200 and the error message inside the response.
This kind of errors needed to be handled friendly on client side, and not tracked in server log or any kind of tracking tool.