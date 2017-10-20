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
  
****What are wireframes but components?**** Nicely designed, well organized components that show us exactly what we need to do. Got wireframes where the UI is driven nearly entirely by data? It's not React's problem, why should it be yours? Focus on using React to build the UI. Mock the data however you prefer. Then, when it comes time to wire up your React components to the Redux Store, simply "unplug" the cord from your mock data and replace it with Redux. 
 
#### ****This plug and play technique won't always work perfectly, but more often than not, it does work fantastically well.****  
 
If it does ****not**** work, it is not the fault of React nor the fault of Redux. Responsibility rests with the person(s) who used these utilities/tools to craft an ineffective component architecture. As the saying goes:
###### _"It's a poor craftsman that blames his tools."_


