# Workflow
For this project, we'll be using the following standard workflow:

1. Absolutely every change to the repo needs a corresponding issue.
2. Create a new branch with `<first initial><last initial>_<short isssue name>`, e.g., `pb_menufix`.
3. Make your changes on the new branch.
4. Run any automated tests. Fix any errors.
5. Merge `main` into your branch (not the other way around!). Deal with any merge conflicts. Go to (3) until no errors or conflicts remain.
6. Make a pull request into `main`. Tag whomever you would like to review it.
7. The OTHER person reviews your code, and, if it's reasonable code, merges into `main`.
8. Close the issues you were working on.
9. Write new issues if needed.

Your job is to stay active with `main` and with each other. For an idea of frequency, you should be making pull requests daily. If you're working on a feature that has ANY interdependency with others, it is essential that you regularly ensure the coherence of your code by doing this.

Here's a good reading on branch management: [Branching guide](https://gist.github.com/digitaljhelms/4287848).


# Data flow diagram
![Data flow diagram](https://github.com/Teleoscope/Teleoscope/blob/12787d3855a803caa30eeb5e3a41d884eeddb9b5/images/Screenshot%202023-02-08%20133125.png)

# Frontend

The frontend is based in [NextJS](https://nextjs.org/), which is effectively an optimized [React](https://reactjs.org/) framework. If you don’t have a lot of experience with React, it can be a confusing at first. The most important parts of React to understand are the **virtual DOM/component lifecycle** and the forced **unidirectional dataflow**.

## Virtual DOM and Dataflow
You can think of any modern website that you visit as being composed of a an HTML document (e.g., `index.html`) that imports scripting languages, multimedia, and visual styles (CSS), and which has been rendered in your browser. The document object model (DOM) is essentially the HTML tags from `index.html` that your browser manipulates. Scripting languages can change the text of the DOM to create animations, user interactions, and more.

Pre-React (or Angular, etc.), if you wanted to make a pop-up in HTML, you would have to search for a parent node in the DOM and manually add the pop-up child to parent with all of the style attributes such as X/Y coordinates. Tools like JQuery helped make this faster, but it was very boring. Also, it meant that dataflow was very confusing, since any component could manipulate the DOM.

React solves this by (a) using a virtual DOM and (2) forcing dataflow to be unidirectional. The practical effect is that components are constantly being re-rendered, and therefore are effectively stateless. There are two ways that information can be passed between components:

1. Hierarchically from parent to child, or from child to parent through a [callback](https://reactjs.org/docs/faq-functions.html).
2. Indirectly by using a common data [store](https://redux.js.org/api/store).

A heuristic for deciding between the two methods would be:

Use (1 - hierarchical) if the dataflow is always from parent to child (e.g., username is known by the highest level component, and the lowest level needs to know about it).

Use (2 - stores) if the dataflow needs to go back up to a parent, and down to another child.

This project uses (1) more than (2) but is moving towards (2). However, see the next section for considerations.

## MongoDB and Dataflow
Teleoscope needs to deal with a number of different latency problems. There is **internet latency** from passing messages back and forth from the LEAP server. There is **big-data latency** from searching and processing many documents. There is **ML latency** from building and calling ML models. 

Ideally, we would like to enforce a dataflow policy of:
- MongoDB holds canonical state control
- Celery workers can check out a MongoDB item, mutate it, and update MongoDB.
- The Frontend only reads from MongoDB and requests a mutation from Celery.

However, certain user interactions require faster latency than that policy would allow. For example, if you click a button on the interface, it should have immediate feedback like we are normally used to on webpages. Therefore, React has to manage **some** state. Further, if every UI interaction required a call to the LEAP server, we would quickly bottleneck traffic.

For now, take a “constantly pull” and “push as needed” approach. Luckily, NextJS has a robust [API framework](https://nextjs.org/docs/api-routes/introduction) that uses [SWR](https://swr.vercel.app/docs/with-nextjs) to keep data fresh, so you don’t have to worry about pulling if you use SWR and the API. Pushing protocol is still being designed and we need active input on design decisions!

## Frontend structure
```
frontend
├── pages
├── components
├── stores
└── actions
```
The frontend is still actively being developed and has not completely stabilized. For now, we'll just focus on these important folders. 

### Pages
The folder `pages` is the entrypoint for the app and the API:
```
frontend/pages
├── api
│   ├── counts
│   ├── docsets
│   ├── posts
│   └── queries
└── index.js
```
`_app.js` is the App component needed by NextJS whereas `index.js` is the actual entrypoint for the React structure. You only really need to pay attention to `index.js`. Everything under `api` is a connection to MongoDB structured as [dynamic API routes](https://nextjs.org/docs/api-routes/dynamic-api-routes). For example, connect to the LEAP server, start the development server with `npm run start` and navigate to http://localhost:3000/api/queries/wifi to see what documents would be returned for a simple text search for "wifi". Then, say you wanted to check out the post with id `f5hpvi`, you would navigate to http://localhost:3000/api/posts/f5hpvi.

If you need a new API endpoint, then follow the structure as given by the previous examples:
```
frontend/pages/api/posts
├── [postid].js
└── index.js
```
Where `api/<the kind of object of interest>/index.js` gets the full collection (up to a page limit) of some kind and `[<the id of interest>]
.js` returns a single value.

### Components

```
frontend/components
└── Workspace.js
   ├── LeftMenu.js
   │   └── PostList.js
   │            └── PostListItem.js
   │ 	            └── Note.js
   ├── DocSet.js
   │   └── PostList.js
   │       └── PostListItem.js
   │ 	            └── Note.js
   │
   ├── WorkspaceItem.js 
   │ 	            └── Note.js
   │
   └── TopBar.js
```
This structure is for the current design iteration, but will likely change for the next. However, it's useful to look at the current component structure to get an idea of how to design for the next iteration. 

All components are contained in `Workspace.js`. This top-level component will direct all data flow downwards for hierarchical dataflow. However, as noted above, we're moving to a system of using stores instead:

```
stores
└── store.js
actions
└── fav.js
```
Files under `stores` such as `store.js` are where the data is stored and read from. Files under `actions` are where the actions that can mutate store data are kept. Right now there is only one action and store implemented. You can use these as a template. See below for details.

### MaterialUI
All of our components make heavy use of [MaterialUI](https://mui.com/getting-started/usage/). This makes prototyping very quick. Before trying to redesign the wheel, check and see if there is a pre-made MaterialUI component that you can use. You simply include the component that you want to use in the header and use it in your component:

``` //MyComponent.js
import Card from '@material-ui/core/Card';
import { makeStyles } from '@material-ui/core/styles';

const useStyles = makeStyles((theme) => ({
  root: {
    marginBottom: theme.spacing(2),
    },
  },
}));

export default function MyComponent(props) {
  const classes = useStyles();
  return (
        <Card className={classes.root}></Card>
  )
}
```

### Components, Stores, and Actions
![](https://github.com/Teleoscope/Teleoscope/blob/1e5f14951c7ceb8f22167e68b6203467cc30e0b2/images/Screen%20Shot%202022-01-19%20at%2010.51.35%20AM.png)
When designing a new local state that needs to be shared among components, create new `store` and `action` file for it. The rough rule is up to one store per component. Initialize your store with the action:

``` newStore.js
import { configureStore } from '@reduxjs/toolkit'
import NewAction from "../actions/newAction" 
export default configureStore({
  reducer: {
  	myAction: NewAction,
  },
})
```

and your action with:

``` newAction.js
import { createSlice } from '@reduxjs/toolkit'
export const NewAction = createSlice({
  name: 'myAction',
  initialState: {
    value: false, // make this type the same as action.payload for consistency
  },
  reducers: {
    myActionReducer: (state, action) => {
        state.value = action.payload
    },
  },
})

// Action creators are generated for each case reducer function
export const { newAction } = NewAction.actions

export default NewAction.reducer
```

Now you can use and mutate the state from your component:

``` MyComponent.js
import { useSelector, useDispatch } from 'react-redux'
import {newAction} from "../actions/newAction"

export default function MyComponent(props) {
  const myActionVal = useSelector((state) => state.myActionReducer.value)  
  return (myActionVal ? 
    <span 
      onClick={() => dispatch(newAction(true))}
    >OK</span> 
    : 
    <span 
      onClick={() => dispatch(newAction(false))}
    >Good</span>
  )
}
```

# Backend
![](https://github.com/Teleoscope/Teleoscope/blob/59655087d6a4ff69f4756f9835f213d48fd1025b/images/Screen%20Shot%202022-04-06%20at%201.07.44%20PM.png)

## Celery and RabbitMQ
[Celery](https://docs.celeryproject.org/) is the technology that handles concurrency for Teleoscope. Celery workers consume tasks that are in the [RabbitMQ](https://www.rabbitmq.com/) queue. These were chosen after playing around with many other libraries and were chosen for its simplicity and wide adoption. However, they can be a little difficult to wrap your head around to begin with. We strongly suggest playing with toy examples to get your development environment set up.

For example, work through the [Getting Started](https://docs.celeryproject.org/en/stable/getting-started/index.html) tutorial with a local copy of RabbitMQ and Celery to understand how it works. However, since it is installed and run on the LEAP Machine, you do not have to do this unless you’re developing for the backend (i.e., `tasks.py` or `server.py`).

## MongoDB
[MonogoDB](mongodb.com/) is a no-SQL database that uses JSON-like objects to store data. It was chosen after playing around with SQL databases that weren't quite doing the trick. MongoDB has good cross-platform support (e.g., we use [pymongo](https://pymongo.readthedocs.io/en/stable/) and [plays well with NextJS](https://www.mongodb.com/developer/how-to/nextjs-with-mongodb/)). You'll want to install [MongoDB Compass](https://www.mongodb.com/products/compass) to help inspect the database, debug connections, and more.

## Developing a new API call and UX feature

In this example, we extend the project to allow user collaboration. 

The model for collaboration the team settled on was one that would be simple yet effective. A user can add another user to their session. By doing so, multiple users can have read and write access to the same session and collaborate on the same session objects. 

The first step in developing the collaboration model was to extend the existing data design of the session object. Initially, when working on the project, sessions were associated with the user that created it, and by a label representing the session's object ID. 

We begin by creating distinctions between sessions to make testing easier. Session labels are a randomly generated one-word string and are visually distinguished by generating a random colour. These are generated on the frontend in TopBar.js and passed to the API via [initialize_session()](https://github.com/Teleoscope/Teleoscope/wiki/Interface-standard#initialize_session). The initialize_session() API call writes a new session to the database, including the random label and colour arguments.

![](https://github.com/Teleoscope/Teleoscope/blob/67fc28630f36693a67048b4d93939e6545000ffd/images/dev-demo-1.png)

The image on the left depicts a session object in the database. The label and colour attributes are stored in a history object. The image on the right depicts a session on the interface.

To support the assignment of multiple users to a session, we must change the ‘user’ field to a dictionary named ‘userlist’. ‘userlist’ has two keys:
- ‘owner’ - a single user ID representing the user that initialized the session
- ‘contributors’ - an array of user IDs that have been added to collaborate on the session
These database design changes were done in the creation of a session under the initialize_session() request.

![](https://github.com/Teleoscope/Teleoscope/blob/67fc28630f36693a67048b4d93939e6545000ffd/images/dev-demo-2.png)

The above shows a session object. This time focusing on the new ‘userlist’ field with its associated ‘owner’, and ‘contributors’ keys.

Having set up the session object to handle multiple user assignments, we then want to create an API call for a user to add a collaborator to their session. A user should be able to add another user to their session, such that the other user can access said session from their session list. Thus, the key components are: who is being added and what session are they being added to. These aforementioned components will be identified on the frontend, and passed as arguments to be processed on the backend.

All of the frontend code is implemented in TopBar.js. We first add a button titled ‘Add User to Session’ that prompts a dialogue component. The dialogue component has a drop-down form with the helper titled ‘Select User’, a cancel button to exit, and a submit button titled ‘Add’. The drop-down form is populated with the username of every user available on the database. Upon selecting a user from the form, pressing ‘Add’ sends off a backend request containing the active session's ID and the username of said user (that was selected). 

![](https://github.com/Teleoscope/Teleoscope/blob/67fc28630f36693a67048b4d93939e6545000ffd/images/dev-demo-3.png)

The images above depict the interface's ‘Add User to Session’ feature. 

The backend request that is submitted is passed to the API via [add_user_to_session()](https://github.com/Teleoscope/Teleoscope/wiki/Interface-standard#add_user_to_session). The objective of this task is to write to the database in two ways. First, we look up the session in question and push the user that is being added to the array of collaborators in the session’s userlist field. Next, we look up the user being added and push the session to the user’s ‘sessions’ field.

![](https://github.com/Teleoscope/Teleoscope/blob/67fc28630f36693a67048b4d93939e6545000ffd/images/dev-demo-4.png)

The image on the left depicts the fields of a session object. The image on the right depicts the fields of a user object. Following the add_user_to_session() request, the user is listed as a contributor to the session and the session is listed on the user’s array of sessions.

## Connecting the Front and Backend
