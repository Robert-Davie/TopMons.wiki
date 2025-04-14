# **React Info**
**What it is:**
React is a library, not a framework, meaning it provides tools and functions for building UIs, but developers have flexibility in how they structure their applications.

**Purpose:**
It's designed to make it easier to create interactive and dynamic user interfaces by allowing developers to build reusable UI components. 
Component-Based:
React applications are built using components, which are essentially self-contained, reusable pieces of code that describe a portion of the user interface.

**JSX:**
React uses JSX, a syntax extension to JavaScript, that allows developers to write HTML-like structures within their JavaScript code, making it easier to define UI elements.

**Efficient Rendering:**
React uses a virtual DOM (Document Object Model) to efficiently update the UI when data changes, leading to smoother and faster performance. 

**React Native:**
While React is primarily known for web development, it also has a sister project called React Native, which allows developers to build native mobile applications using the same React principles. 

**Open Source:**
React is an open-source library, meaning it's free to use and has a large community of developers contributing to its development and ecosystem. 

**React's website** is the best place to learn about React: [React's Website](https://react.dev/)

VSCode is the most widely used IDE for React.

## **Node.js**

To run this on your machine, you need to download node.js for your OS: [here](https://nodejs.org/en/download)

Node.js is a runtime environment for executing JavaScript. It provides a platform where JavaScript code can be executed outside of a web browser, enabling server-side scripting and other applications.

In most front-end dev projects, you will probably end up needing to use this (I have used it to write typescript (.ts) with intellisense and use watch and build tasks to build a perfectly formatted .js file and update it in real time as I write).

That's it!. You can create your own react app to play with, or you can pull the prototype from here and play with it (best to do so on your own branch).

If you do not have a node_modules folder when you pull from the repository, please use `npm install`. This will allow you to run `npm start`.

Use `Ctrl + c` to stop your local development server.

# **Understanding the folder structure:**
Using topmons-prototype as an example. Most of these files we will ignore.

![image](https://github.com/user-attachments/assets/eabe69d3-324a-469c-a105-b3e919f7d41b)

Within your chosen "Root" folder (mine is called React), you will have:

**node_modules** which contains all the react-specific stuff.

**topmons-prototype**

* **Build folder** contains the production ready build for using in a component or website.

* **Public folder** contains static assets that are not processed or bundled during build, they are just copied directly (Should contain index.html or file references directly by URL.)

* **src folder** contains everything React compiles and runs. It's bundled, processed and optimised during build (Should contain App.css and App.js and other files such as .js, .jsx, .ts, .tsx):

* **components folder** best practice for storing individual react components with unique functionality.

* **images folder** this is documented to go inside the public folder, but it did not build and putting it inside src worked.

**package.json file** contains all scripts you will run and the homepage for the GitHub Pages link to deploy to.


# **Terminal commands:**
This is mainly for Windows. As we discover different OS nuances, we will add them.

Do not forget to **check if your terminal is inside your topmons-prototype folder**. If you need to navigate use:

`cd topmons-prototype`

## **Node.js**

**To ensure you have node_modules and all dependencies installed:**

`npm install`

**To create your own brand new react app**. This will take a few minutes to download and structure all the files:

`npx create-react-app your_app_name`

**To run your local development server** from your code:

`npm start`

**To stop your local development server**, click in the terminal and press [CTRL + C]

**You do not need to do the following until we have concrete deployment plans:**

To install a GitHub Pages package, the package.json in the root folder needs to be updated with a homepage attribute. Then run:

`npm install gh-pages --save-dev`

To build your production ready component fully optimised:

`npm build`

To build and deploy your production ready component (not always fully optimised), e.g. to GitHub Pages:

`npm run deploy`

## **Git**

To cut your connection to any current repository (repo):
`git remote remove origin`

To remotely connect to this specific repo (and by default you will be on the main branch):

`git remote add origin https://github.com/Robert-Davie/TopMons.git`

To check what repo you are connected to (should return a push and fetch):

`git remote -v`

To change the branch you are on:

`git checkout your_branch_name`

To create a new branch entirely:

`git checkout -b your_new_branch_name`

To check what branch you're on:

`git branch`

To push your modified code into git, you need to "Stage", "Commit" and "Push". To add/stage everything in topmons-prototype to your currently connected branch:

`git add .`

To add/stage a specific folder (e.g. src) in topmons-prototype to your current connected branch:

`git add src`

To commit:

`git commit -m "Useful comment or message here."`

To push:

`git push`

To push to a different branch than you're connected to:
`git push origin your_current_branch:your_target_branch`



