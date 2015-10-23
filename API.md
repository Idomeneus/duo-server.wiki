# Headers

All requests must include the following two headers.  As per the HTTP spec, header names are NOT case sensitive.  Header values are case sensitive.

- `x-api-key: <your-key-here>` used to identify the client application
- `duo-user: <private-user-key-here>` used to identify the user

To obtain a private user key, perform a [`GET` request to `/me`](https://github.com/Idomeneus/duo-server/wiki/GET-me) with an empty value for the `duo-user` header.  The response will include a newly generated private user key.  The client application is responsible for storing this private key in a secure location.

If an API request is made without either header, or the value of the header is invalid, a `400` error response will be given (see below).

# Request and Response bodies

All request bodies MUST be empty or JSON encoded and conform to the specs below.  If a request body is not empty or valid JSON, the server will respond with a `400` error.  See the section on errors below.

All response bodies MUST be empty or JSON encoded and conform to the specs below.  If you receive a response that is not valid JSON or does not conform to the specs below, please open a new issue and it will be addressed rapidly.

# Error Messages

Only four HTTP status codes are utilized in this API.

- `200` -- The request was valid and no issues occurred on the server side.  The response will conform to the specs below.

- `400` -- The request was not valid JSON or did not conform to the specs.  The response body will always contain a JSON object with a single key: `{ "errorMessage": "..." }`.  The value of the `errorMessage` key will be human readable and appropriate for display to the user.  
**The error messages are subject to change and should _NOT_ be relied upon for custom error handling.**

- `403` -- The user does not have permissions to perform the request.  The response will always be empty.

- `500` -- The server encounters an error unrelated to the request.  The response will always be empty.