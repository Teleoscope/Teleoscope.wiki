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