Welcome to the Clock-App-TLP wiki!
03/21/2021-- learned that I need to have the main.scss separate from the other files. I needed to put the other files in folders. 

03/23/2021-- After reading, I realized that I needed more semantic element tags in my html. I also realized from reading that I could enter a lot of my information using JS. I decided to focus on the JS side of the app first before the CSS. 

03/26/2021-- Learning about how to use JS to add information and style to html. 

03/27/2021-- Started over. Goal is to use JS to bring in background and other information. Analyzed other code. Person used unordered list for details, had a separate section for top widgets. I reorganized my html to use the unordered list and to rename my ids and classes. 
Used https://www.w3resource.com/javascript-exercises/javascript-basic-exercise-1.php for current time function
I learned how to add a background picture in a js function and add the alt information. 
Needed to use querySelector instead of getClassName
Referring to using Axios with JS: https://www.digitalocean.com/community/tutorials/js-axios-vanilla-js -- Axios allows me to make requests like get, post, and delete; can use to make js applications; used a get/catch err for world clock api based on ip address. 
Used Free IP Geolocation and axios; 
https://github.com/lukePeavey/quotable for random quotes
Used display: grid for the quote container

03/28/2021-- Trying a new CSS Reset and styling page according to my details. Used a px to rem converter 
https://nekocalc.com/px-to-rem-converter

03/29/2021: WoooHooo! I successfully use fetch today! https://dev.to/asaoluelijah/understanding-fetch-2-building-a-random-quote-generator-app-25nj

03/30/2021-- I got my 'fetch' right today!!! 

04/01/2021-- Learning about using 'content' in my css; Content is a CSS property that replaces an element with a generated value. Objects inserted using the content property are anonymous replaced elements (MDN).
https://developer.mozilla.org/en-US/docs/Web/CSS/content

04/02/2021-- starting app style again; reviewing 'revealing and hiding sticky footer'; Found information about hiding/revealing sticky footer with transitions. 
https://stackoverflow.com/questions/4528085/toggle-show-hide-div-with-button
Learned that 'innerText' can be used to change the writing on a button. I had an error with the jS. After stepping away, I figured out that I had one extra = sign. 

04032021: Got the JS organized. Now working on page design. What is max-content in a grid layout? 

04102021: Learned that it matters how you nest the classes/ids in SASS. 

04/18/2021: Why does the arrow disappear after I click the button?

05/01/2021: I have been feeling like an imposter lately. I decided to redo my CSS on my own. when I copy other code and try to understand, I do understand it. However, it didn't fit me. So I went back to basics. I started with the sizing and position of the items on the page. I used flex this time ( I love flex!).

05/02/2021: I was able to get my show/hide footer event listener to work. However, the words aren't changing correctly. 
05/07/2021: I added style visibility for quote__container so that when the 'More' button is clicked the quote container disappears and returns when the button Less is clicked. 

05/13/2021: The project assets included an img for an up arrow. I was having a hard time getting the up arrow to start as a down arrow on the button. After reviewing other's project code, I realized that I could use another image (Duh!). I have now replaced the given image with a fontawesome icon. Realized that I needed to use a grid layout for the md and lg breakpoints
05/15/2021: Finally understood that I forgot the grid-area designations to make the grid work. 
08/13/2021: Starting my styling again. 
08/15/2021: I was having a problem getting an element to style a certain way. I realized it was where I placed the style in the CSS. 
Referred to emestabillo (Emmilie Estabillo) and Roman Jean-Elie (romanjeanelie) for reference. 

08/16/2021: Adding styling to clock sections. 

08/18/2021: Realized it was ok to use a CSS grid generator to help layout my clock app. 

08/21/2021: Learning that less for CSS is sometimes better. I was stuck on positioning. Decided to follow another coder's example. Forgot to add the 62.5% size for html font. That messed up everything initially. I kept thinking everything looked too large. 