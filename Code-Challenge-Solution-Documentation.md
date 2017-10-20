***

[Wiki Glossary](https://github.com/DaneTheory/Ridiculously-Awesome-Weather-App.wiki.git)

***

# Code Challenge Solution Documentation
##### The following documentation contains a description on my approach to the challenge and the steps taken to reach a solution
***


## The Game Plan
> ##### _"For this code test you are going to make a weather app using React and Redux."_  

****Despite it's quick rise to fame and massive popularity, React in and of itself is not fantastically ground-breaking.**** At it's core, it is simply a utility (framework) which aids in the rapid development of an application's View layer. In the world of JavaScript, React is merely one of ****MANY**** front-end frameworks that all serve to accomplish the same goal. In fact, there are many alternative JavaScript Frameworks that, out of the box, offer far less bloat than React and still accomplish essentially the same thing, such as Preact, VueJS, InfernoJS, etc.  

#### ****However, when used in conjunction alongside Redux, React takes a beautiful functional step into the software development spotlight.****  
 
###### _How?_  I'm glad you asked.  
  
Since React's only concern is literally the creation/manipulation of the View layer, it comes with plenty of awesome built in methods for managing the component life-cycle. Though components can exist as static entities, it is when data is used to dynamically drive the UI that we move into the realm of a full fledged software application. By passing "props" from component to child component, React inherently offers a hierarchal system to handle how data travels across the application life-cycle. Though this explanation is rather over simplified it clearly illustrates a glaringly obvious bottleneck for React. The rigidity of React's hierarchal nature makes maintaining data consistently across an application difficult to achieve. This is where Redux steps up to the plate.  
  
****Like React, Redux has one goal and one goal only; provide a means for data to "safely" and consistently exist anywhere it needs to, however it needs to, in and along the application life-cycle.**** It does so via a uni-directionally, or "one-way" flow. While this may sound a little confusing, especially for those who may not have much previous experience with "data flow" or "data modeling" concerns (i.e. the vast majority of front-end engineers) it is only important for now to recognize one incredibly fantastic point: using Redux alongside React releases React from it's rigid data handling bonds.  
  
****Using both React and Redux together means creating an application composed of versatile React components driven by Redux's uni-directional river of golden data (also known as the "store" or "data store") that can be as dynamic or as static as it ever needs to be.****  
  
As an engineer, this pays an obvious nod to the old adage of a "separation of concerns", but more importantly, this means having a functional programming paradigm inherently intertwined within the entire application development process. If you're not familiar with the concept of functional programming, or it's alternative paradigms like object-oriented programming, it would more than behoove you to do some research into the subject first before tackling a React/Redux build. I know, homework. Really? Bleh. Boring. ****You will save yourself an exponential amount of time and unnecessary frustration by having just a basic understanding of these concepts already under your belt.**** It's not the sexiest decision, especially for front-end engineers who have never had to understand these kinds of things. But you'll thank me for it later. As a guy who started out ****COMPLETELY**** within the realm of the front-end, do yourself a solid and learn from my mistakes.  
  
### Alright, time to step off the old soap box and dive into what all this information means in devising our strategy for solving the code challenge!  
![alt text](https://media.giphy.com/media/q4sdF9tchap6E/giphy.gif)  


***  

### Let's Get Started
> ##### _"You should also use React Toolbox to follow the material design wireframes we've provided."_

****Never will the word _"wireframes"_ bring you more oddly gleeful joy than it does after you begin regularly utilizing React and Redux in your software development arsenal.****  

###### _Why?_  I'm glad you asked.  

We know our application UI (a.k.a the View layer) falls to React. We also know that the data driving our application will be Redux's responsibility. _Soooo?_  

#### Two reasons:  
*** 

1.) ****What are wireframes but the UI guide represented as components?****  
Nicely designed, well organized components that show us exactly what we need to create with React. A header, the body, buttons, a navigation bar, etc. These are all commonly found in wireframes and are all going to be converted into React components for our application. What's even more fantastic are the various component designs within the wireframe itself. Simply observing a wireframe can easily illustrate any nesting or relational concerns between components. This provides the opportunity to more effectively plan and dissect the build and its scope before we even start.  

##### PRO-TIP:  _Got wireframes where the UI is driven nearly entirely by data?_  
###### It's not React's problem, why should it be yours? Focus on using React to build the UI. Mock the data however you prefer. Then, when it comes time to wire up your React components to the Redux Store, simply "unplug" the cord from your mock data and replace it with Redux.  
###### _However_, this plug and play technique may not always work.  
###### If it does ****NOT**** work, it is not the fault of React nor the fault of Redux. Responsibility rests with the person(s) who used these utilities/tools to craft an ineffective component architecture.  As the saying goes:  
###### _"It's a poor craftsman that blames his tools."_  
###### Spending more time and diligence on planning rather than jumping directly into building something is how we work smarter, not harder.  

***

2.) ****What are wireframes but the UX guide represented as state?****
###### _State? Say what?_
If application "state" is a new concept for you, no worries. It isn't particularly difficult to grasp, and more than likely you'll discover you did already know the meaning but just were unfamiliar with the hip, jive lingo commonly used when discussing the flow and structural representation of data in an application. Simply put, an application's "state" is just that, the state of the application at any one time. For example, when shopping online at Amazon.com you have a digital "cart" to store items intended for purchase. If the cart is empty, the cart's "state" is exactly that, empty. From this empty state, we can delve a step deeper and begin to infer what our overall application data may look like, almost like a snapshot. An empty cart means your current pending item total for checkout is zero. The current total cost of your cart would, likewise, be zero as well. The item amount total and item cost total represent different pieces of data, data that exists when the cart "state" is empty. This may seem trivial, but in an application dynamically driven by data understanding what our data looks like at any given state can also provide insight into what our UI may need to be in order to deliver the intended UX. For example, having a cart with an empty "state" could mean the UI should not display a "checkout" button yet. Or if the user needs to provide some kind of authorization, like a valid credit card, before browsing items can even begin, then the UI would update to reflect the intended UX based off of the available data at a given application "state". Visiting a site like Facebook, without having already logged in, would make your user "state" anonymous. The act of logging in would change your user "state" to pending. Upon successful login, your user "state" would then become user. And so on and so forth.  
When looking at wireframes we are often provided with various designs that visually demonstrate application state. As previously described in the Facebook user login example, an anonymous user will not be able to see profile pages. A wireframe will typically demonstrate the various UX experiences needed by providing designs for each state a user will encounter in the login process.

***  

****The code challenge mentions wireframes provided as design reference for our React/Redux app.****  
  
###### _Feeling the Christmas morning joy creeping in yet?_  
  
No? Did you skip coffee this morning or something?  
  
****When building an application using React and Redux, wireframes become something much more than a design reference with an interesting color scheme.****  
They serve as the ****ultimate**** cheatsheet for rapid development. Wireframes provide a window into the very soul of our entire application. Before writing any code at all, we can clearly plan out out the necessary components we will need to build in React. Before we even open our favorite IDE, we can effectively compose a list of each state our application will need to provide in order to ensure the correct UX intended for the end user and thusly map out exactly what our data will need to look like along the entire application life-cycle.  
  
![alt text](https://media.giphy.com/media/dkGhBWE3SyzXW/giphy.gif)  
  
***  
  
  

### The Build Strategy  
##### Below are screenshots taken from the original wireframes provided as a Sketch file with the code challenge.  
  
***  
***  
  
#### Global Application Data Specifications  
###### _During the initial examination of each wireframe, shared commonalities that exist between all states became apparent. As such, the first step to completing the code challenge is to assess and compile a list of all global application data._  
  
##### Specs  
  
* React Components
  * Loadable - (A third part React component used to make loading animations easier to do between relevant state changes. 
  * App Container - (Highest level Container component which is composed of the three Containers listed directly below) 
  * Main Container
  * Navbar Container
  * FAB Container
  
* Redux  
  
 ****GLOBAL STATES****
  * Empty State: No favorite weather cards created  
  * Selected State: Basic Card thats clicked expands into full detailed page about weather for selected location
  * Active State: When the edit button is clicked and Basic Cards can be deleted.
  * Open State: when the auto complete user input is open and user can input locations to submit for weather detais.  
  * Loading State: Toggle on and off to show spinner as a transition between other state changes. Mostly for ensuring Google API Scripts load correctly. (This as an alternative to including the Google API script in the head of the index.html to avoid bad practice and bottleneck on page performance.
  * Error State: error loading Google API script state.
  * Loaded State: the success state called after Loading state completes.  
  
 ****GOOGLE 3RD PARTY SCRIPT LOAD STATES**** - (Unfortunately, the boilerplate provided with the code challenge is configured to use Webpack and Webpack-dev-server with minimal config settings provided. Out of the box, Webpack-dev-server does not support loading 3rd party scripts into the injection process without some serious hacking around. Since the primary motivator behind using webpack-dev-server was to retain use/config of working Hot module Reload setup, then a better alternative that I have used in the past is to setup webpack, but forego the included dev-server. Instead, I've enjoyed to many benefits that you can get from proxying webpack itself into BrowserSync's server, which is actually an express server with BrowserSync wrapper. Since that server would be just another Express server, handling the injection of 3rd party dev deps becomes no problem at all. TO avoid the bad practice of included the script tag in the head of my index page, I'm using a React module to handle loading the script instead. This module simple loads the necessary 3rd party script you program it to load. It provides states to handle as helpers, though the original loading globals I created work just fine without them. Included them as a safety measure just in case something failed using this react component.)
  * scriptLoading: Equivalent to Loading State
  * scriptLoaded: Equivalent to Load State
  * scriptError: Equivalent to Error State  
  

***  
***  
  
#### Global Application Data Specifications  
###### _During the initial examination of each wireframe, shared commonalities that exist between all states became apparent. As such, the first step to completing the code challenge is to assess and compile a list of all global application data._  
  
  
1. #### TODO State  
![alt text](https://github.com/DaneTheory/Ridiculously-Awesome-Weather-App/blob/master/images/screen1.png)  
  

##### Specs  
  
* React  

 
  
* Redux  
  

 
***  
***  
  
#### Global Application Data Specifications  
###### _During the initial examination of each wireframe, shared commonalities that exist between all states became apparent. As such, the first step to completing the code challenge is to assess and compile a list of all global application data._  
  
  
2. #### TODO State
![alt text](https://github.com/DaneTheory/Ridiculously-Awesome-Weather-App/blob/master/images/screen2.png)  
  
  
##### Specs  
  
* React  

 
  
* Redux  
  

 
***  
***  
  
#### Global Application Data Specifications  
###### _During the initial examination of each wireframe, shared commonalities that exist between all states became apparent. As such, the first step to completing the code challenge is to assess and compile a list of all global application data._  
  
  
3. #### TODO State
![alt text](https://github.com/DaneTheory/Ridiculously-Awesome-Weather-App/blob/master/images/screen3.png)  
  
  
##### Specs  
  
* React  

 
  
* Redux  
  

 
***  
***  
  
#### Global Application Data Specifications  
###### _During the initial examination of each wireframe, shared commonalities that exist between all states became apparent. As such, the first step to completing the code challenge is to assess and compile a list of all global application data._  
  
  
4. #### TODO State
![alt text](https://github.com/DaneTheory/Ridiculously-Awesome-Weather-App/blob/master/images/screen4.png)  
  
  
##### Specs  
  
* React  

 
  
* Redux  
  

 
***  
***  
  
#### Global Application Data Specifications  
###### _During the initial examination of each wireframe, shared commonalities that exist between all states became apparent. As such, the first step to completing the code challenge is to assess and compile a list of all global application data._  
  
  
5. #### TODO State
![alt text](https://github.com/DaneTheory/Ridiculously-Awesome-Weather-App/blob/master/images/screen5.png)  
  
  
##### Specs  
  
* React  

 
  
* Redux  
  

 
***
***  
  
#### Global Application Data Specifications  
###### _During the initial examination of each wireframe, shared commonalities that exist between all states became apparent. As such, the first step to completing the code challenge is to assess and compile a list of all global application data._  
  
  
6. #### TODO State
![alt text](https://github.com/DaneTheory/Ridiculously-Awesome-Weather-App/blob/master/images/screen6.png)  
  
  
##### Specs  
  
* React  

 
  
* Redux  
  

 
***
  
 
  
  
  
 
  
  
  
  
  

***  
  



