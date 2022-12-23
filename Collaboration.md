# Designing User Authentication for Collaboration

## Introduction
Identifying pertinent themes and conclusions in text-based datasets, such as Reddit forums, transcripts, and research papers, requires the time-consuming technique of document analysis, which is frequently used in qualitative studies. A careful balance must be struck between automating text-based analysis and providing options for the user or researcher to direct how codes or themes are suggested, allowing them to retain control over their interpretive lens. This is true when developing a tool to assist in data mining such as datasets for codes or themes. 
With support for the full range of user personas involved in literature reviews and qualitative research techniques, including exploratory users, users with general search keywords in mind, and users looking for specific documents, the Teleoscope project aims to fill this gap in tooling for qualitative researchers. It does this by utilizing NLP techniques to provide a UI for filtering down a large number of documents to guide qualitative analysis.

## Why Collaboration - User Authentication in Teleoscope is Needed
As a program, Teleoscope creates a more efficient process for users within a research environment. Just as collaboration within research groups is an inherent quality of working with a team, it should be so that this feature is also reflected within Teleoscope. As seen in the proposed structures for collaboration, a team has the resources to better organize their collaborative efforts to reach higher quality qualitative analysis that deviates less from any initial intuition from which the team started with. In order to accomplish a proper collaboration for research groups within Teleoscope, user authentication is a key tool. Having unique users allows the program to assign appropriate permissions to users within a group when undergoing thematic analysis. Permission’s role within because the proposed collaborative workflows all involve a level of restriction for users when coding documents. 

## High-Level Design for User Authentication
The overall goal of Teleoscope user authentication is to provide appropriate security for certain user interactions.  This involves multiple processes within the code base and from user-inputted information. Firstly, when a user registers their information with Teleoscope hashing and tokenization measures are taken to ensure that the users are protected. More specifically, user registration involves bcrypt password hashing which incorporates a salt. A cryptographic salt is where random bits are added to each password instance before it is hashed. This creates a case where even when two users select an identical password, salts provide distinct passwords. By requiring attackers to recompute hash table assaults using the salts for each user, salts aid in mitigating hash table attacks. To accompany password hashing, users are tokenized. A token is a string that the server generates for the client that can be passed along inside an HTTP request. The idea is that the client application exchanges authentication credentials for an authentication token and in subsequent requests just send the token. When the server receives the token, it can then look up the credentials of the user and determine whether or not it is authorized to the information it is requesting. Tokens are typically given out with an expiration timer, and Teleoscope plans to utilize this feature as well. After which the expiration time becomes invalid there needs to be a new token obtained. The potential damage that can be caused if a token is leaked is much smaller due to its short lifespan. A server easily determines whether a token is too old and rejects the request if it does not view it as valid. The token is generated using JSON Web Token (JWT) and will be stored alongside the user information and an expiry date in the user-labeled section of our MongoDB. The token then becomes a three-sequence plain-text password in essence that can be easily verified using JWT’s HMASHA256 comparison method. In a JSON Web Token, there are three parts: Header, Payload, and Signature. The header and payload are Base64 encoded, then concatenated by a period, and finally, the result is algorithmically signed producing a token in the form of header.claims.signature. The header consists of metadata including the type of token and the hashing algorithm used to sign the token. The payload contains the claims data that the token is encoding. Tokens are not encrypted; instead, they are signed to prevent tampering. This suggests that it is simple to decode a token and discover its contents. We can view the header and payload if we go to jwt.io a generated token there, but the token is meaningless without the corresponding secret, and we get the message "Invalid Signature." In this case, the secret is the string UniqueSecretForTeams. If we add the right secret, we will then receive a message that reads, "Signature Verified.".

<img width="631" alt="Screen Shot 2022-12-22 at 8 33 51 PM" src="https://user-images.githubusercontent.com/68562756/209271465-c6f054d2-87f3-438c-a32e-b87f31e3cf3e.png">

The process of User Authentication begins with registration. A user inputs the required data and pipes to Stomp.ts for bcrypt salt and hashing, along with attaching a token. There needs to be an update to the current User Authentication implementation that allows users to add their group’s unique secret. Stomp.ts then offers a web socket connection to our RabbitMQ server, our stack's message/request broker, RabbitMQ, transmits requests to our task queue, Celery, which handles them. Stomp.ts uses RabbitMQ to send data to our backend dispatch.py and tasks.py where tasks are created and dispatched to MongoDB. The information is stored under the user’s collection. Here the login authentication system collects a user’s credentials and sends them to util/authenticate.js to compare passcodes and verify tokens. 
Following this, when approaching an appropriate level of security it is important to cater to the user base, where there can be different implementations based on who uses Teleoscope. The three main considerations are open (for users on AITA data), closed (closed studies), and semi (a middle case of a non-structured user study. 

| Security Level  | User Registration | Authentication  | Analytics (all will have it) |
| ------------- | ------------- | ------------- | ------------- |
| Open  | Anyone Web Portal  | In this instance, we might consider the case where we do not need authentication at all. The goal for this one is to have people interact with the product and see how they use it which may be seen as a barrier. We would want to have cookies on their computer for some data collection (check how they are using the tool within history)  | Not Real ids  |
| Closed  | Only via script against DB (disabling the feature through some programmatic way)  | yes  | Real ids  |
| Semi  | Anyone via the web until disabled  | Possibly (depends on the degree of semi-structured study)  | Reals ids  |

## Technologies Used for User Authentication
### React 
- As can be seen in the Teleoscope Development guide, the front end is written in NextJS, which is an optimized React framework. The style of React we use in our codebase is slightly different, but this document gives you enough information to talk about React and how our frontend works, and will also allow you to read most of the frontend components of our codebase. (React Form Hooks)
Global variables behave strangely in React development, which may be challenging for developers accustomed to writing programs in differently structured languages like Java. The idea behind React is that the page is constantly being re-rendered. As a result, variables might be reinitialized unless you include some particular logic that maintains the variable's state between renderings. That is the main driving force for hooks.
### SWR 
- You'll notice certain lines based on the SWR Hook library when you begin to read the source. SWR only collects outdated information that is displayed on the screen once a revalidated request is made. The updated data is then shown when it returns.
### StompTS 
- This is the library that we employ to offer a web socket connection from the browser to RabbitMQ. It establishes a protocol (a uniform, standardized format) for sending messages containing JSON objects. It enables our system to communicate with the defined API by communicating with RabbitMQ.
### RabbitMQ 
- Every technology product, as you're starting to realize, needs to use an overused word to get search engine success, and RabbitMQ is no exception. Our stack's message/request broker, RabbitMQ, transmits requests to our task queue, which handles them.
### Celery
- Our distributed task queue that handles requests is called Celery. A message request is made over StompTS to RabbitMQ as something is clicked on the front end, such as to start a new Teleoscope instance, and RabbitMQ then sends it to Celery. Because we employ two queues in our slightly unusual Celery design, the first messages must be processed in a Python file named dispatch.py before running the tasks.py file's backend logic. 
### MongoDB 
- MongoDB is the database of choice for this project. This is where all the backend processing that alters stateful behavior is stored, and it is lightweight, versatile, and powerful. After that, the front end reads from MongoDB to render various aspects.
### Yup API 
- Yup is a JavaScript schema builder for value parsing and validation. Define a schema, transform a value to match, validate the shape of an existing value, or both. Yup schemas are extremely expressive and allow modeling complex, interdependent validations, or value transformations. Yup’s purpose within the codebase is to create a set of input rules that the user has to follow in order to successfully submit registration and login information.
React Form Hooks - Within this API, the workflow uses useForm, which is a custom hook for managing forms with ease. It takes one object as an optional argument. By default, input will be retained when input is removed. 
### Custom Apis 
- A custom API was built to call user data from MongoDB in order to authenticate User logins. This is done through the [authenticate].js API. 
### BcryptJS 
- Besides incorporating a salt to protect against rainbow table attacks, bcrypt is an adaptive function: over time, the iteration count can be increased to make it slower, so it remains resistant to brute-force search attacks even with increasing computation power. While bcrypt.js is compatible with the C++ bcrypt binding, it is written in pure JavaScript, and this is slower (about 30%), effectively reducing the number of iterations that can be processed in an equal time span. The maximum input length is 72 bytes and the length of generated hashes is 60 characters. The solution could not incorporate the normal bcrypt API because there is then produced an fs error. Bcrypt is designed based on the blowfish cipher. https://github.com/dcodeIO/bcrypt.js 

## User Authentication Implementation
### File Structure
- frontend
   - …
   - components
      - Cluster
      - Context
      - Documents
      - Login
	- Layout
           - index.js
           - Layout.jsx	
        - RegisteredUsers
	   - AddEdit.jsx
	   - index.js
	   - Layout.jsx
	   - Registration.jsx
	   - RegistrationPage.js
	- Alert.jsx
	- index.js
	- Link.jsx
	- LoginForm.jsx
	- Nav.jsx
	- NavLink.jsx
	- Spinner.jsx
   - Posts 
   - …
   - helpers
      - API
        - jwt-middleware.js
   - …
   - pages
      - account
        - login.jsx
        - register.jsx
      - API
        - authenticate
           - [authenticate].js
	   - index.js
   - …
   - services
      - alert.service.js
        - index.js
	- user.service.js
   - stores
   - …
   - util
      - authenticate.js
All of the listed documents with the front end were added for the implementation of User Authentication.   Documents with a strike-through are present in the implementation however serve less of a purpose, due to taking different coding routes, to the point of irrelevance. 
In the frontend design of Teleoscope, there were changes to the /pages, /components, /util,  /stores, and config files. The front end also had additions of /pages/account, /services, /helpers, .eslintignore, .eslintrc, /components/Login,  /pages/api/users, and /pages/api/authenticate. The components folders underwent a restructuring by adding the folders /components/Cluster, Context, Documents, Login, Posts, WindowFolder, and WindowModules.
In the backend there were no additional folders or files created, there were additions to existing files. Those files were /backend/dispatch.py and /backend/tasks.py. 

### Frontend:
#### Login 
To begin with, in the Frontend we can examine the implementation of _app.js, which permits whether a URL path is valid in reference to a user login. 

<img width="612" alt="Screen Shot 2022-12-22 at 8 54 50 PM" src="https://user-images.githubusercontent.com/68562756/209273513-d59988e7-61a2-4c53-b68a-2f4b8756f0db.png">

The reason for developing the function authCheck(URL) is to have the inability for a user to redirect themselves to the Teleoscope main workspace without logging in and verifying their credentials. This poses a security risk in cases where sensitive data is attached to a certain pre-populated Teleoscope session as well as presenting the requirement for user registration. To provide an example, if a user runs the program locally on their machine and input “localhost:3000” they will be redirected to our login page at  “localhost:3000/account/login”. The heart of this file is the function authCheck(URL)which takes in a URL and checks to see if it is valid against the list. The current implementation has the valid paths known under the variable name const publicPaths = ['/account/login', '/account/register', '/'];. Where ‘/’ is considered a valid path (for testing). The ‘/’ path should only be added when the user has valid credentials when logging in. A solution in development is creating a store that holds the publicPaths, adding and deleting ‘/’ from the array when the user logs in and logs out. For pages associated with user authentication, _app.js uses next’s router functionality, which enables the program to switch between pages, the ones in use are login and registration screens. 
In Logins there are two main functions for handling the authentication of users, async function handleFetch(username, password)and function onSubmit({ username, password }. The purpose that these functions hold is relevant to sending user data to our helper authenticate.js file. The onSubmit({ username, password })function’s purpose is derived from handling the user data that is submitted when the form is completed by a user. In this event, when the user mouse clicks the login button, the username and password are passed in as parameters as they are needed to help verify whether a user is valid. The purpose for handleFetch(username, password) lies in the sole reason that when calling const data = await fetch(`/API/authenticate/${username}`); in onSubmit, the data returns nulls and creates the case where we are unable to authenticate the user. This led to the extraction of the fetch logic to be created into a new function.
 
<img width="620" alt="Screen Shot 2022-12-22 at 8 55 30 PM" src="https://user-images.githubusercontent.com/68562756/209273565-bf8ac3c3-3e22-46ba-8c7f-0b502a05239e.png">

On submit is called when the user submits their login form filled with appropriate data. For example, if I were to recently have created an account with the username: kenny and password: example. I would then input those credentials into the login form and select the login button, on that action my information is sent to the onSubmit function and handled as described in order to authenticate whether I am a valid user. To handle user input rules, yup API is used to create a validation schema. The schema implemented currently requires the user to have an input for both username and password before logging in. The onSubmit function, when it is called, runs handleFetch, which in turn collects the JSON data from our custom authenticate API and passes along the information to our authenticator file. It was necessary to call the API within the function rather than having the variable more global because the variable does not update. The variable is also unable to be called within the jsx code as the API would not allow for references that are not inside a functional component. Following the user logging in, our next step is to analyze /util/authenticate. When pulling information from MongoDB we receive a user’s first name, last name, username, and hashed password.

- As we use the same salt input for every call to const salt = bcrypt.genSaltSync(10);, there is no need to save the salt value stored separately for comparing the hashed password. This is because when const hashedPassword = bcrypt.hashSync(password, salt); is called, bcrypt stores the salt alongside the number of iterations of the hash result itself. Meaning as well, that the salt is automatically included in the output string. 

In calling our custom authenticate API, we retrieve the information using the provided username imputed by the user. In the finished implementation, there should be database testing to only allow unique usernames. As handled in the handleFetch and /util/authenticate, a user is tested to exist through whether or not there is any data returned from the API call. In the case that there is not, then the user will be null and return the user to the empty login page with an error message. In the case where the user is not null, we then test the inputted password against the hashed password in the database. 

<img width="621" alt="Screen Shot 2022-12-22 at 8 57 19 PM" src="https://user-images.githubusercontent.com/68562756/209273737-878513fa-1e01-4eb5-a4a0-cf58e694d1e3.png">

Recommendation for future implementation: the space where the conditional statement is considered true would be home for the logic to update the publicPath variable. Previously, there were tests to use React cookies to save the data, however, those were not fully implemented and remain a valid option as well. Once logged in, the router routes the user to the main ‘/’ page which is run by index.js. This file starts the heart of the program by running the workspace and initializing the stores, cookies, and SWR. 

#### Registration 
Registration begins similarly to Login in that the path to the registration UI is set as a valid path in the publicPath variable found in _app.js. The route to registration begins with /pages/accounts/register.jsx which wraps the actual logic in a store and then runs /components/Login/RegisterUser/Registration.jsx. With the switch from a more functional component-based design to that of a class structure in stomp.ts, wrapping of register.jsx is no longer an essential functionality and can be simplified to just host all the code currently in Registration.jsx to register.jsx. There exists a validation schema using the yup API requiring every field to have an input and an extra restriction for passwords which requires that field to be at least six characters long. The jsx code consists of an HTML form tag and is handled by useForm from react-hook-form. On submit, the registration form takes the user information and sends it to our stomp.ts file. 

#### Stomp.ts 
The user information is destructured into its four parts in the register_account(jsonData: any)function. The passcode is then hashed using salt, and the rest of the data is packaged inside the body and published with its task label to rabbitMQ for the backend to pick it up for the further organization and pushing.

<img width="308" alt="Screen Shot 2022-12-22 at 8 58 49 PM" src="https://user-images.githubusercontent.com/68562756/209273869-8280aa2d-0e7c-4598-83ca-95c3b56efe4f.png">

The current implementation is lacking the field for token generation, this is because the previous implementation tested out storing tokens on the client side. However, the code for generating the token can be found ./frontend/helpers/api/jwt-middleware.js. As discussed before there exist multiple implementations for User Authentication based on user demographic. Tokens are used for those that require registration. To add a token, a request is made to jwtMiddleware to generate a token. This token can then be created as a kwargs within Stomp.ts and sent to be packaged in a task. 

<img width="464" alt="Screen Shot 2022-12-22 at 8 59 50 PM" src="https://user-images.githubusercontent.com/68562756/209273961-fea8e3f9-f399-4260-8624-3c5f0e32b666.png">


### Backend: 
#### Dispatch.py
A task was created for the register account in order to organize the relevant data and send that package to MongoDB. This task assigns the kwargs that were sent from Stomp.ts to the "register_account" task for later distribution to tasks.py. Any callable can be used to create the class known as a task. In that it specifies both what occurs when a task is called (sends a message) and what transpires when a worker gets that message, it serves two distinct functions. 
Every task class has a distinct name, which is used in messages to help the worker identify the appropriate function to call. 
Prior to a worker acknowledging a task message, the message remains in the queue. A worker can reserve a lot of messages in advance, and even if the worker is killed for whatever cause (such as a power outage), another worker will receive the messages.
	https://docs.celeryq.dev/en/stable/userguide/tasks.html

<img width="464" alt="Screen Shot 2022-12-22 at 9 00 59 PM" src="https://user-images.githubusercontent.com/68562756/209274077-e3e306d0-87cf-4b89-8de7-018c54a80fed.png">

#### Tasks.py 
Below is the implementation of the register_account(*arg, **kwargs)function in tasks.py. The purpose of this function is to send a user’s registered account information to MongoDB. The function creates an object that holds all the fields of information on the registration page, including a creation time, session, and action. For example, if you were to want to add a field to this object there would be a couple of considerations that you would want to check off. The first being, where is the origin of this data. For instance, the origin of firstName comes from the user, while creation time comes from the DateTime function. Take the case that we wanted to add a token and the expiry date, first, we would want to understand where the data is originating. The token is generated in Stomp.ts and sent within the kwargs. In order to retrieve that data we need to make sure it is represented within dispatch.py. Currently, if we look up, there is no category for a token, so corresponding to the data sent with Stomp.ts we would add an entry for the token. This enables us to access that data from the **kwargs parameter in the register_account(*arg, **kwargs)function. From here we can assign a variable to our token, token = kwargs["token"], and input it into the object that will be sent to mongoDB. 

<img width="464" alt="Screen Shot 2022-12-22 at 9 02 34 PM" src="https://user-images.githubusercontent.com/68562756/209274230-d060dc82-1bfe-44a3-b711-65fef98e0a05.png">
<img width="462" alt="Screen Shot 2022-12-22 at 9 02 49 PM" src="https://user-images.githubusercontent.com/68562756/209274253-7363522a-589f-4d6b-aef2-7d661c526fdd.png">

To finish the function, we commit the transaction session through the use of 
utils.commit_with_retry(transaction_session).



