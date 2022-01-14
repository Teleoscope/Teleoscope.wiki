# Frontend 

The frontend is based in NextJS, which is effectively an optimized React framework. If you don’t have a lot of experience with React, it can be a confusing at first. The most important parts of React to understand are the **virtual DOM/component lifecycle** and the forced **unidirectional dataflow**.

## Virtual DOM and Dataflow
You can think of any modern website that you visit as being composed of a an HTML document (e.g., `index.html`) that imports scripting languages, multimedia, and visual styles (CSS), and which has been rendered in your browser. The document object model (DOM) is essentially the HTML tags from `index.html` that your browser manipulates. Scripting languages can change the text of the DOM to create animations, user interactions, and more.

Pre-React (or Angular, etc.), if you wanted to make a pop-up in HTML, you would have to search for a parent node in the DOM and manually add the pop-up child to parent with all of the style attributes such as X/Y coordinates. Tools like JQuery helped to this faster, but it was very boring. Also, it meant that dataflow was very confusing, since any component could manipulate the DOM.

React solves this by (a) using a virtual DOM and (2) forcing dataflow to be unidirectional.