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
  
#### Empty State Specifications  
###### _Initial application state on load and when no favorite locations are currently set by the user (i.e. the user removed all existing favorite weather cards. The application will return to this state.)_  
  
1. #### Empty State  
![alt text](https://github.com/DaneTheory/Ridiculously-Awesome-Weather-App/blob/master/images/screen1.png)  
  
##### Specs  
  
* React Components  
  * Empty State Display Container - Is rendered within Main Container. Contains Stateless Functional Components for the SVG icon and text displayed beneath it.  
  

* Redux  
  
 ****Utilizes Empty State defined already within Global Application Data Settings. This was done because the Empty State can be used across other Containers and components to assist in conditional rendering of Containers.  
  
***  
***  
  
#### Basic Weather Card Favorite State Specifications  
###### _If Empty State is no longer true, the user has submitted a favorite location to view weather data about. This state displays a grid of cards containing data relevant to selected locations via Googles autocomplete dialog API. The latitude and longitude of selected user favorites provided by Googles Autocomplete API is passed to an asynchronous ActionCreator (UserFavoriteActions) called fetchBasicDetails. This uses the Dark Sky API to return the necessary weather data for generating display of Basic Weather Card: Current temp, Min temp, Max temp, A condition string which is then used as a condition for a loop that returns the corresponding weather Icon, and location title information. Since the API is inconsistent in how it returns a location title because of an impossibly complex amount of possible variation (i.e. inputting the restaurant STK returns the full address for STK restaurant but not the Country whereas inputting New York City will return the correct format to mimic the desired UI described in the wireframe. To remedy this, I chose a general format for tile display based on the API response. In most cases, a state - city - country will populate the the title display. In cases where the user searches for locations outside the US, a title is generated to get as close as possible in displaying three separate location descriptors. However, in most cases this will default to the city - country only (i.e. London, England or Helsinki, Finland). In other scenarios where the user selects an entire continent or country as a favorite, then a single field is provided as the location title display (i.e. Uganda, China, or Australia))_  
  
2. #### Basic Weather Favorite Card State
![alt text](https://github.com/DaneTheory/Ridiculously-Awesome-Weather-App/blob/master/images/screen2.png)  
  
##### Specs  
  
* React  
  * Basic Favorite Weather Card Container - Is rendered within Main Container. Composed of Basic Weather Card Stateless Functional Components generated based on the number of user favorites submitted by the user via the autocomplete input. After the user submits a location, Google Places API returns the latitude and longitude of the submitted location. This is then passed to the fetchBasicDetails Action Creator found in the UserFavorite Actions group. The fetchBasicDetails function is an asynchronous request to the 3rd party Dark Sky API and returns the relevant data needed to generate the UI as described in the wireframe.
  * Additional Add Favorite Location single Card - Creating a single component for this conditionally rendered display would be overkill. Instead, the display for this single card is generated at the same time Basic Favorite Weather Card Container renders all Basic Weather Card Stateless Functional Components and is placed at the end of the list as per the wireframe. Inside the cars, a button is displayed that when clicked fires off the same logic handler used by the FAB button to toggle the display of the user input dialog box for selecting additional locations. As a personal preference driven by the desire to create a more intuitive UX, when both this button or the FAB button is clicked, the action is fired to automatically disable the active edit button display state which prevents additional clicking tom foolery that would have other been placed as a burden on the end user to get back to the intended UI for this state.
  * Current Date in Day - Month - Year format - Is rendered within Navbar Container. Uses the MomentJS library for convenience in generating the correct Date format as per wireframes.  
  * Edit Button Component - Is conditionally rendered within Navbar Container based on Empty State. If Empty State is true, the button is not displayed. If the opposite is true, the edit button is clearly displayed and ready for action. It's active state (achieved on user click) toggles a delete button for each active basic favorite weather card. It also changes the components test from Edit to Save. Again, if and when the user clicks on either of the two available buttons to add additional favorites then the Edit Buttons active State is diabled.
  
* Redux  
  ##### In order to provide the end user with a better overall UX, two separate states are used here to handle desired favorite locations. First is the ****Temp Favorites State****, second is the ****Selected Favorites State.  
 ****Temp Favorites State****  
 _When the user clicks either of the two buttons available that trigger the input dialog display to search for favorite locations, and subsequently selects multiple locations via the autocomplete input field within the dialog model, a temporary list of favorites is generated which reference the current state of locations active in the actual dialog itself. Since no wireframe was provided for what the user input dialog should look and act/feel like , I chose to go with what I felt would be a UX I would enjoy using. On search using the autocomplete dialog, the user can select up to 5 locations at one time to add to their favorites (and subsequently generating corresponding basic favorite weather cards for). The user can remove an unwanted selection before submission by clicking the provided X icon located on each location tag currently selected. This fires off an action which removes the user selected location from the Temp Favorites State array. The user then is visually notified of the removal by decreasing the number of currently active selections in the Dialog by one. The user can see in advance before the 5 location selection max and avoid any surprises from forgetting the current number versus the hard limit in a manual fashion. A better UX overall, I believe. Also, temp favorites may not be duplicated and code was written to ensure this seamless experience would always be consistent. If the user has many active favorites currently selected, they do not need to worry about accidentally duplicating location choices. This occurs twice, once if the user selects a location already present in the Temp location state array ****AND**** if the user selects a location already available in the current active list of favorites (i.e. denoted as basic favorite weather cards.) When the user is satisfied with their 5 location selections and clicks submit, Then the currently active temp locations from the input dialog are passed off to the fetchBasicDetails function referenced above. All subsequently selected favorite locations are passed to the function as well. This ensures no data currently displayed ends up going stale and inaccurate because of a lack of use to manually update_  
  * location: a temporary holder for the user's input value in the dialog modal.
  * selectedFavorites: the list of temp favorites intended for submission. Avoids any accidental duplicate submission errors made by the user.  
  
 ****User Favorites State****  
 _After deciding the up to 5 locations limit, and clicks the submit button provided within the dialog input modal, the data existing data from the Temp State array is used to build a new, or add on the the existing Active User Favorites State. Locations in the state are visually displayed as cards._  
  * favs: The title location as a string of active user favorites.  
  * favsLatLng: Contains an array of lat long coordinates used in the fetchBasicDeatils ActionCreator.
  * favsWeatherData: Contains an array of weather data returned from fetch to Dark Sky API.
  * favsFullData: generated from a successful response that's carried back from the Dark Sky API. Using response and existing data to build the final basic favorites weather card(s) in the main contain. This data is the farthest away in terms of how close it is functionally to any other function that may invoke a state change. This was done by design to avoid any potential errors that may randomly occur during active use across multiple user. 
 
  
***  
***  

  
#### Individual Favorite Detail State  
###### _This state represents a more detailed weather description for a single location not applicable for the Basic Favorite Weather Card State. The data needed to generate a UI that matches the requirements described in the wireframe forces a significant increase in the size of the response from the Dark Sky API. So much so that simply piggy backing this data from the fetchBasicDetails ActionCreator ****SIGNIFICANTLY**** reduces overall application performance with each additional favorite location added by the user. To combat this, a separate request is made entirely to the Dark Sky API and is provided via an entirely different ActionCreator altogether (found in its own Actions group of IndividualFavoriteDetails). Though an additional request is made, the performance hit the app takes is negligible and alongside the loading display feels like a natural app transition all around._  
  
4. #### Individual Favorite Detail State
![alt text](https://github.com/DaneTheory/Ridiculously-Awesome-Weather-App/blob/master/images/screen5.png)  
  
##### Specs  
  
* React  
 ****IndividualDetailContainer IMPORTANT Notes****  
 ##### The background color of this container is the same as the unique color is had from the Basic Favorite Weather Card State. An SVG containing a gradient is provided as a Stateless Functional Component and thusly rendered with the container and then styled appropriately to reflect wireframe requirements. One unique fact that really makes this Container shine is the Graph Component. Rather than rely on traditionally used graphing libraries like D3JS, ChartJS, or ChartistJS to generate this visual design, I instead opted for the dependency free route by generating HTML elements to build the graph dynamically. A bit of math was used to calculate the dynamic cell sizes. Then a 3rd party NPM library for generating complimentary called chromatism colors was brought in to generate the cell background colors. More math was used to ensure these values where visually appealing, while at the same time reaming completely random. No one graph display is ever like another. Instead of using simple rgba black to handle the cell color and alpha needed to reflect what is shown in the wireframes, only to run into visually unsettling color clashes from cards that did not look good with the black; I side stepped this issue completely by dynamically generated complimentary colors with alpha to always match the card it is display on. Another note of interest is in the grid generation found in this component. A pure CSS solution using a combination of Flexbox techniques as well as the brand new Grid style CSS display.      
  * IndividualDetailContainer: is conditionally rendered within the Main Container based on a false Empty State and a true Selected State. Is Composed of Four Stateless Functional Components: IndividualDetailHeroComponent, IndividualDetailForecastComponent, IndividualDetailGraphComponent, and HourlyGraphComponent which is a sub-component to the IndividualDetailGraphComponent.  
  * IndividualDetailHeroComponent: Contains the display logic needed to generate what is in the wireframe. represents the top left design from the wireframe.
  * IndividualDetailForecastComponent: Contains the display logic needed to generate what is in the wireframe. represents the top right design from the wireframe. 
  * IndividualDetailGraphComponent: Contains the display logic needed to generate what is in the wireframe. represents the bottom middle design from the wireframe.
   * HourlyGraphComponent: Contains the display logic needed to generate what is in the wireframe. represents the graph found in the IndividualDetailGraphComponent design from the wireframe.  
  
* Redux  
 ****SEE IndividualDetailContainer IMPORTANT Notes**** for relevant state info on this Container.  
  
  
***  
***  
  
#### Bonus Options State  
###### _After completing the code challenge, I took care of a few of the bonus requests as well. No screenshot or wireframe was provided for these, but I will be adding an animated GIF to these docs soon to showcase the additions._  
  
5. #### Bonus Options State (No current picture/GIF available, but will be soon!)
![alt text](https://github.com/DaneTheory/Ridiculously-Awesome-Weather-App/blob/master/images/screen6.png)  
  
  
##### Specs  
  * Added an Icon Menu to the Navbar that when clicked displays: A button to toggle all Degrees between Celsius and Fahrenheit, complete with a switch component hacked to reflect the change in state in an animated fashion. An non-clickable cell containing the current number of favorites the user has selected. Updates correctly when adding or deleting favorites. And finally, a master reset button to remove all selected favorites in fell swoop. This seemed like a logical UI move to create a more intuitive UX. Removing favorites individually feels tedious and this works well to solve that problem.  
  * Degree Type Toggle Button: As mentioned, clicking this changes all degrees between Celsius and Fahrenheit dynamically on the fly. A cool addition was getting this to "persist" between state changes. This means changing the Degree type to Celsius (Fahrenheit by default) while viewing the user's currently selected favorites in card form, but then clicking a card to get to the Detailed display persists Celsius as being the degree type displayed. This remains true in nearly all cases, even removing all favorites or ****ADDING**** any amount of new favorites will not affect its state. The Degree type listed in the menu on click it the Degree type the user is seeing.  
  
  
***
***  
***  
  
  
# Additional Notes and Features  
  * Persistence: Using local storage, all currently selected User favorites (i.e. those seen in Basic Favorite Weather Card State) are cached to the Browser local storage. Refreshing the page, navigating away to another URL, etc. does not affect the state of selected Favorites. They are always there. This solves the persistence part of this code challenge as described:
#### >_" If the user refreshes the browser their favorite cities should continue to show on the landing page."  
  * Default Error Page Display: I chose, as a personal challenge/preference, to forego the traditional history state change via the URL to navigate around the application. My reasoning for this was not an attempt to be combative, not at all actually. Looking at the wireframes first and then throughout the entire development process I never felt like I was using something based in the browser. It felt entirely like an actual standalone application or even mobile experience versus anything typically found on the interwebz. I took this thought process and applied it to my build methodology, forcing user navigation to be delegated to a series of conditionals inherit within the app itself. This admittedly added some extra code bloat. Using React and Redux adds much more boilerplate than I typical enjoy. What's a little extra? All that being said, I still took care to solve this part of the challenge:  
#### >_Navigating to a city not in the user's favorite's list - You do not have to implement this, but have at least have an error state.  
  
If the user tries altering the URL in any way and then subsequently tries to navigate to said URL, a 404 error page is displayed. It includes a custom Icon and styling, along with a link to get right back to the actuall weather app. State remains preserved even if you hit the Error page and come back.
  
  

