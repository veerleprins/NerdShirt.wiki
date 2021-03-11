# localStorage is not working

You probably recognize this. You have logged into your account on a website - for example your YouTube or Google account - but you decide to close this tab. A few minutes later you decide to go back to the same website and you are still logged in and you wonder how this is possible. This could be because of **localStorage**.

## What is localStorage?

**Localstorage** is a mechanism to store user data in the browser using value pairs. This is possible because browsers use the [_Web Storage API_](https://blog.logrocket.com/localstorage-javascript-complete-guide/) - a set of two mechanisms; sessionStorage and localStorage. LocalStorage is somewhat like a sessionStorage, only the difference is that with localStorage these value pairs are stored after the browser is closed.

## What if localStorage is not working?

It is possible that localStorage does not work. One reason for this is that localStorage may not be supported by the browser you are using. Although [96.17%](https://caniuse.com/?search=localstorage) of all browser versions are supported localStorage, there are people who can use a browser version that does not support localStorage.

There may also be users who prefer to have localStorage turned off. Consider the security of the data. There is no security on the localStorage, which can cause, for example, cross-site scripting attacks [XSS](https://dev.to/rdegges/please-stop-using-local-storage-1i04).

But of course the question now is: What happens to the experience if localStorage does not work? After all, things can go wrong when localStorage does not work. An example of this is when the user completes an online form. Suppose this user has to enter a lot of data but the browser suddenly crashes halfway through. In a spontaneous action, the user might close the tab and want to visit the website again. If the localStorage does not work then, the user would have lost all the data he has already entered. This does not have to be a problem with a small form. But in some cases where the form has multiple pages, this can be extremely frustrating.

## How can you test with disabling localStorage?

It is actually very simple to turn off localStorage in the browser. You can do this by going to settings and block everything with cookies.

## Current websites with problems

To see if there are sites that are currently causing problems, I looked a bit at different sites in different browsers, among other things.

When the cookies - and therefore localStorage - are disabled, you as a user immediately run into a major problem. Because localStorage is subject to the cookie condition and many companies use cookies, it is not possible to view the website.

### Coolblue

Coolblue uses cookies, among other things. For this reason it is impossible to view this site. Every time you try to refuse (or even accept) the cookies, the popup will appear again:
<video controls="controls" width="800" height="600" 
       name="Google - Testing movie" src="https://user-images.githubusercontent.com/35265583/110860338-f0c77c80-82bc-11eb-938d-1a0948eddf4f.mov"></video>

### Amazon NL

Amazon uses Cookies - just like Coolblue. The only difference is that the website can still be seen without accepting or refusing the cookies:

<img width="1111" alt="Screenshot 2021-03-11 at 23 13 52" src="https://user-images.githubusercontent.com/35265583/110862227-87953880-82bf-11eb-957b-d3b616ef86b6.png">  
 
When you as a user put an item in the shopping cart, it will not be recognized. This means that when the user closes the tab, the item is removed from the shopping cart. In addition, you cannot buy the product. When you as a user click on 'continue', you cannot go to the following page:     
<img width="1109" alt="Screenshot 2021-03-11 at 23 13 23" src="https://user-images.githubusercontent.com/35265583/110862223-86640b80-82bf-11eb-9cb9-b9fa1304fdd9.png">

<img width="1109" alt="Screenshot 2021-03-11 at 23 13 39" src="https://user-images.githubusercontent.com/35265583/110862226-86fca200-82bf-11eb-9ee5-d7b4941d76f9.png">

## Resources:

- Can I use... Support tables for HTML5, CSS3, etc. (n.d.). Can I Use. Retrieved 11 March 2021, from https://caniuse.com/?search=localstorage
- Degges, R. (2018, January 30). Please Stop Using Local Storage. DEV Community. https://dev.to/rdegges/please-stop-using-local-storage-1i04
- patches. (2011, June 18). Chrome/Chromium - disable HTML5 LocalStorage and Databases for all webpages /or ask user [Super User Post]. Super User. https://superuser.com/questions/298922/chrome-chromium-disable-html5-localstorage-and-databases-for-all-webpages-or
- bhargav. (2017, June 5). LocalStorage does not work on mobile? - SemicolonWorld [SemicolonWorld Post]. SemicolonWorld - Best Place for Developers. https://www.semicolonworld.com/question/7382/localstorage-does-not-work-on-mobile
- Obaseki, N. (2021, January 4). localStorage in JavaScript: A complete guide. LogRocket Blog. https://blog.logrocket.com/localstorage-javascript-complete-guide/
