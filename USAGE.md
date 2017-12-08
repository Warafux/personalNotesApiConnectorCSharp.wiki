# How to use PersonalNotesApiConnectorCSHarp
Every public method has some arguments and always a callback function which takes 2 arguments, a bool (indicating the result of the query) and a string (which is an unparsed JSON response).
## Methods
### getStatus(Action<bool, string> callback)
This function will ask to the api the status of the client (with its token, empty string by default). When the response is ready, the callback function will be called.
### createUser(string username, string password, string email, Action<bool, string> callback)
Creates a new user. Username must be unique, aswell as the email. Password must pass some security policies. If the password doesn't meet the required parameters, the return message will say what is needed in order to continue.
### attemptLogin(string username, string password, Action<bool, string> callback)
This fucntion will perform a login attempt with the indicated username and password. When the query response is ready, the callback function will be called.
> Important: If the login is correct, the api will return a TOKEN, which must be saved in order to perform more actions.
### setToken(string token)
This will save the introduced token into the class so it will be automatically introduced with future queries.

###