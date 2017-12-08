# How to use PersonalNotesApiConnectorCSHarp
Every public method has some arguments and always a callback function which takes 2 arguments, a bool (indicating the result of the query) and a string (which is an unparsed JSON response).
## Methods
### getStatus(Action<bool, string> callback)
This function will ask to the api the status of the client (with its token, empty string by default). When the response is ready, the callback function will be called.

### attemptLogin(string username, string password, Action<bool, string> callback)