The previous design of user authentication uses the existing pipeline where the user clicks the register/login button on the web page, and the request will go through Stomp.ts → RabbitMQ → Celery. Then, the request is handled by tasks.py, which is one of the Celery workers. This design has some disadvantages: 1. This pipeline is set up for compute-oriented services, it is an overkill for user registration and login. 2. The current design of this pipeline is one-way, which means it is hard to send responses from server to client. The second disadvantage also forces the user authentication during the login process and the JSON Web Token (JWT) generation to happen on the frontend, which is unsecure. In order to complete the user login process and improve security, a backend server for authentication purposes is needed.


# Authentication (Server-side)
The requests are handled by the REST APIs on the authentication server. Flask is used to construct this server since it works well with this type of lightweight application compared to Django. 

## API Route: /register
This API route takes care of user registration requests. It accepts POST requests. This API endpoint is designed to work with the client-side registration code. It receives the user registration data, including the salted and hashed password, and processes the registration using the registerUser() function. If the registration is successful, it returns an appropriate response to the client.\
Code location: /backend/auth_server.py, line 22-49.
![image](https://user-images.githubusercontent.com/121971873/235326443-59afa110-4de0-4515-897d-862a7905e886.png)

### Code Breakdown
1. The @app.route() decorator defines the route for the API endpoint: /register, and specifies that it accepts POST requests.
2. The register() function handles the incoming requests to the /register endpoint.
3. The if request.method == 'POST': condition checks if the incoming request is a POST request. If it is, it proceeds with the following steps:
   * a. Retrieve the JSON data from the request body using request.get_json().
   * b. Extract the required parameters for registration from the JSON object: firstName, lastName, username, password, and salt. Note that the password parameter is already hashed, and the salt is a string.
   * c. Call the registerUser() function, which is not shown in the code snippet, but is assumed to handle the actual user registration process in the system. The function is passed the extracted parameters and is expected to return an integer result code:
     * 1: Successful registration
     * 0: Username already exists
     * Any other value: Unknown server error
   * d. Based on the result of registerUser(), create an HTTP response with an appropriate status code and message:
     * 201 (Created): Successful registration
     * 409 (Conflict): Username already exists
     * 500 (Internal Server Error): Unknown server error
   * e. Set the Access-Control-Allow-Origin header to * in the response. This allows cross-origin requests but should be replaced with a fully qualified domain name (FQDN) in a production environment to avoid security risks.
4. Finally, return the generated response to the client.

## API Route: /login
This API route handles login requests from the client. The process is similar to /register. This API endpoint is designed to work with the client-side login code. It receives the login data, including the salted and hashed password, and processes the authentication using the authUser() function. If the authentication is successful, it returns an appropriate response to the client, including a token and user ID.\
The app.secret_key is loaded from a .env file when the server is started. It is a 256-bit string. This value is passed to the issue_token() method in /backend/authenticate.py. The method will return a token with a payload that includes the username of the user, the issue date and the expiration date.\
Code location: /backend/auth_server.py, line 52-83.
![image](https://user-images.githubusercontent.com/121971873/235329281-fc67b790-b39e-4733-879c-42e2cff80ea3.png)

### Code Breakdown
1. The @app.route() decorator defines the route for the API endpoint: /login, and specifies that it accepts POST requests.
2. The login() function handles the incoming requests to the /login endpoint.
3. The if request.method == 'POST': condition checks if the incoming request is a POST request. If it is, it proceeds with the following steps:
   * a. Retrieve the JSON data from the request body using request.get_json().
   * b. Extract the required parameters for login from the JSON object: username and password.
   * c. Call the authUser() function, which is not shown in the code snippet, but is assumed to handle the user authentication process in the system. The function is passed the extracted parameters and is expected to return an integer authentication result:
     * 1: Successful authentication
     * 0: Incorrect password
     * -1: Username not found
     * Any other value: Unknown server error
   * d. If the authentication is successful (auth_value == 1), retrieve the user ID with the get_userid() function, which should return an integer. If the user ID is not -2, generate an authentication token using the issue_token() function with the app's secret key and username.
   * e. Based on the result of authUser(), create an HTTP response with an appropriate status code and message:
     * 200 (OK): Successful authentication, including the token and user ID in the response body
     * 403 (Forbidden): Incorrect password
     * 401 (Unauthorized): Username not found
     * 500 (Internal Server Error): Unknown server error
   * f. Set the Access-Control-Allow-Origin header to * in the response. This allows cross-origin requests but should be replaced with a fully qualified domain name (FQDN) in a production environment to avoid security risks.
4. Finally, return the generated response to the client.

## API Route: /salt
This API route is used to send back the salt value that is needed by the client. For security purposes, users’ passwords should not be stored and transported in plain text. This API endpoint is designed to work with the client-side registration and login code. For registration, it generates a random salt for hashing the user's password. For login, it retrieves the user's salt associated with the given username to verify the password. The endpoint returns the salt or an appropriate error message based on the request method and the result of the corresponding function call.\
Code location: /backend/auth_server.py, line 85-108.
![image](https://user-images.githubusercontent.com/121971873/235329865-46aabda9-9b5a-4f1f-82bb-8f77a039389a.png)
### Code Breakdown
1. The @app.route() decorator defines the route for the API endpoint: /salt, and specifies that it accepts GET and POST requests.
2. The salt() function handles the incoming requests to the /salt endpoint.
3. If the incoming request is a GET request (request.method == 'GET'), it proceeds with the following steps:
   * a. Call the get_rand_salt() function, which is not shown in the code snippet, but is assumed to generate a random salt. The returned salt is decoded from bytes to a string using decode('utf-8').
   * b. Create a response with the generated salt as its content.
   * c. Set the Access-Control-Allow-Origin header to * in the response. This allows cross-origin requests but should be replaced with a fully qualified domain name (FQDN) in a production environment to avoid security risks.
   * d. Return the response to the client.
4. If the incoming request is a POST request (request.method == 'POST'), it proceeds with the following steps:
   * a. Retrieve the JSON data from the request body using request.get_json().
   * b. Extract the username parameter from the JSON object.
   * c. Call the get_salt() function, which is not shown in the code snippet but is assumed to retrieve the salt associated with the given username. The function is expected to return an integer error code or the user's salt:
     * -1: Username not found
     * -2: Unknown server error
     * Any other value: The user's salt
   * d. Based on the result of get_salt(), create an HTTP response with an appropriate status code and message:
     * 200 (OK): The user's salt
     * 401 (Unauthorized): Username not found
     * 500 (Internal Server Error): Unknown server error
   * e. Set the Access-Control-Allow-Origin header to * in the response, as mentioned earlier.
   * f. Return the response to the client.

# Authentication (Client-side)
## User Registration
The page design of frontend user registration had been completed by Kenneth. I modified the onSubmit function only without touching any other page components.\
By retrieving a salt from the server and hashing the password on the client-side, this registration process helps improve the security of user data. The server never receives the user's plain-text password, but only the salted and hashed version of it, reducing the risk of exposing sensitive information.\
Code location: /frontend/components/Login/RegisterUser/Registration.jsx, line 37-78.
![image](https://user-images.githubusercontent.com/121971873/235329984-fa3ada5e-9db6-447a-8589-41d32dbf52da.png)
### Code Breakdown
1. The first fetch request is made to the /salt endpoint to obtain a salt.
   * The request method is set to GET.
2. The first then() block handles the response from the /salt request.
   * If the response is successful (HTTP status 200), it proceeds to the next step.
   * If the response is not successful, it redirects the user to the registration page and shows an error message.
3. The second fetch request is made to the /register endpoint to send the user registration data.
   * The request method is set to POST.
   * The Content-Type header is set to application/json.
   * The request body contains the user's first name, last name, username, salted password (hashed using bcrypt), and salt in JSON format.
4. The second then() block handles the response from the /register request.
   * If the response is successful, it redirects the user to the login page and shows a success message.
   * If the response is not successful, it redirects the user back to the registration page and shows an error message, indicating that the username already exists.
5. The catch() blocks handle any errors during the fetch requests.
   * If there is an error during any of the fetch requests, it redirects the user to the registration page and shows an error message.

User Login
User login is similar to user registration. The existing implementation of page design is used continuously. This authentication process provides a secure way to store and transmit passwords, as the server never receives the user's plain-text password. Instead, it receives a salted and hashed version of the password, which helps protect against attacks like dictionary and rainbow table attacks.\
Code location: frontend/pages/account/login.jsx, line: 34-90.
![image](https://user-images.githubusercontent.com/121971873/235330055-7f12d23a-1bef-4c86-a6fd-f6a80579234a.png)
Code Breakdown
1. The first fetch request is made to the /salt endpoint to obtain a salt for a given username.
   * The request method is set to POST.
   * The Content-Type header is set to application/json.
   * The request body contains the username in JSON format.
2. The first then() block handles the response from the /salt request.
   * If the response is successful (HTTP status 200), it proceeds to the next step.
   * If the response is not successful, it redirects the user to the login page and shows an error message.
3. The second fetch request is made to the /login endpoint to attempt authentication.
   * The request method is set to POST.
   * The Content-Type header is set to application/json.
   * The request body contains the username and the salted password (hashed using bcrypt) in JSON format.
4. The second then() block handles the response from the /login request.
   * If the response is successful, it stores the user ID, username, and authentication token in cookies, and then redirects the user to the main page.
   * If the response is not successful, it redirects the user to the login page and shows an error message.
5. The catch() blocks handle any errors during the fetch requests.
   * If there is an error during any of the fetch requests, it redirects the user to the login page and shows an error message.

# Authorization (Server-side)
The authorization is achieved by blocking unauthorized requests. The middleware can be used in server-side applications to protect sensitive routes by requiring a valid JWT token to be present in the request's cookies. If the token is valid, the request is allowed to proceed to the protected route handler; otherwise, an 'Unauthorized' response is returned to the client.\
Code location: frontend/middlewares/authDecorator.js, line: 6-42.
![image](https://user-images.githubusercontent.com/121971873/235331282-d7a52d72-c6eb-48ab-aca0-6982c01de573.png)
### Code Breakdown
1. Define the authToken() function that verifies the provided JWT token:
   * a. Use the jwt.verify() method to decode the token using the secret key from the environment variable process.env.SECRET_KEY.
   * b. Extract the expiration date eat from the decoded token.
   * c. Create a Date object (expDate) from the extracted expiration date string.
   * d. Create a Date object (currDate) representing the current date and time.
   * e. Check if the expiration date is in the past (i.e., the JWT is expired). If it is, return false, indicating an invalid token.
   * f. If any errors occur during the decoding process, catch them and return false.
   * g. If the token is valid and not expired, return true.
2. Define the authDecorator() function that acts as a middleware for request handlers:
   * a. The function takes a handler as an argument, which represents the protected route handler.
   * b. Inside the function, parse the cookies from the request header using the cookie.parse() method.
   * c. Extract the JWT token from the cookies.
   * d. If authorization is needed, call the authToken() function with the extracted token to verify its validity.
   * e. If the token is invalid, return a 401 (Unauthorized) status code and a JSON object with an 'Unauthorized' message.
   * f. If authorization is not needed, or the token is valid when authorization is needed, call the protected route handler with the request and response objects, allowing the request to proceed.
3. Export the authDecorator middleware to be used with protected route handlers.

# Authorization (Client-side)
Even though the authorization on the server-side is enough to prevent malicious parties to access user’s data, it is better for us to redirect the user to the login page if they haven’t logged in. This is done through a custom fetcher on the client side. The custom fetcher throws an error when a response is returned with an error code of 401 (Unauthorized). The HTTP redirect is not useful here since the frontend uses [SWR](https://swr.vercel.app/) to retreive data from the server, rather than a regular fetch.\
Code location: frontend/util/swr.js, line: 5-34.
![image](https://user-images.githubusercontent.com/121971873/235330145-995584e4-3b5f-483f-9dee-d0c600927a08.png)
### Code Breakdown
1. Define the custom fetcher function:
   * a. The function takes a url as an argument.
   * b. Perform a fetch request to the given url.
   * c. If the response status code is 401 (Unauthorized), create a new Error object with a message 'Unauthorized action.' and assign the status code to the error object's status property. Then, throw the error.
   * d. If the response status code is not 401, return the JSON data from the response.
2. Define the useSWRAbstract custom hook:
   * a. The hook takes two arguments: data_key, a string that represents the key for the data in the returned object, and url, the API endpoint to fetch data from.
   * b. Get a router object from the useRouter hook.
   * c. Initialize an empty object ret to store the data and related properties.
   * d. Call the useSWR hook with the url and the custom fetcher. Destructure the data, error, and mutate properties from the result.
   * e. If an error is defined and its status is 401 (Unauthorized), redirect the user to the '/account/login' page using router.push().
   * f. Set the properties of the ret object and return it.

# Deployment Notes
## Newly added Python packages on the backend
1. Flask
2. flask-cors
3. python-dotenv
4. bcrypt
5. pyjwt

## Newly added environment variables
### Backend
1. SECRET_KEY: a string value that should be 256-bits long and randomly generated. This is the secret key for encoding JWT.
### Frontend
1. NEXT_PUBLIC_AUTH_SERVER: a string value for the URL of the authentication server, e.g. https://auth.teleoscope.ca.
2. SECRET_KEY: a string value that should be 256-bits long and randomly generated. This is the secret key for decoding JWT. This key should be the same as the SECRET_KEY on the backend. 
3. NEXT_PUBLIC_NEED_AUTH: a value that can be either true or false. If this value is true, all requests sent to API routes in frontend/pages will be checked. If this value is false, then no checking will be performed.
