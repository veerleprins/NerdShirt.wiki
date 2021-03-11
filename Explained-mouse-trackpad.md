# Mouse / Trackpad does not work

The perfect user situation for every frontend developer is of course where the user is sitting in front of the latest laptop, has a connection to a large screen, an external mouse is operated, types with a properly working keyboard, the internet connection is the fastest, the latest browser is installed and the user has his full focus on the website. However, this is of course not a realistic picture. Because what many people do not realize is that there are also people who, for example, do not use a mouse or trackpad.

## Why don't people use a mouse / trackpad?

Now, of course, the question for the people who do use this is: But why don't others use this feature? This can be for several reasons.

Perhaps the most obvious situation is where the user has a disability. This can be congenital (for example someone who was born without arms or where there was a pinch during birth) but also due to an illness or accident (for example due to a spinal cord injury or MS).

But there are also cases where there is no disability. Think of the breakdown of your mouse / trackpad or when you have your hands full and want to navigate quickly with a keyboard.

These are all possible situations for a mouse or trackpad not 'working'.

## What problems do people experience without a mouse / trackpad?

When a mouse or trackpad does not work, you as a user are therefore dependent on other ways to view a website. In most cases, these users depend on a keyboard.

The computer itself has to a large extent already made keyboard accessible, in contrast to the internet itself. Here are quite a few problems that users can run into:

- **Focus indicators have been removed / changed**
  Frontend developers often remove the focus on elements by, for example, placing `outline: 0` or `outline: none` on the element. But because of this, keyboard users can no longer see whether they are focused on that element or not when they move through the page with the tab key.
- **Navigation sequence is not intuitive**
  For keyboard dependent users, the hierarchy of site navigation is important. For example, there are websites that do not follow the reading order of the user. This is due to frontend developers who use a tab index that is higher than 1. This changes the hierarchy.
- **Incorrect elements that have a keyboard focus**
  For a user who is keyboard dependent, it is important that there is only a tab focus on interactive elements on the page. So these should only be links, buttons and forms. But in some cases frontend developers put a tab index on elements that are not necessary for the user. This creates a lot of confusion.
- **Very long navigation**
  Users who are keyboard dependent sometimes have to go through a lot of links in the navigation with only the tab key. This can be very demanding for users with disabilities.

## How can we test when a mouse / trackpad is not working?

For a frontend developer it is very simple to test whether the website is sufficient for users who are keyboard dependent. This can be done by simply using only the keyboard while surfing the internet. But the trackpad / mouse could also be disabled in the system of your Operating System.

## Current websites with problems

To see if there are sites that are currently causing problems, I looked a bit at different sites in different browsers, among other things.

### Google

First we looked at the most famous and perhaps most visited website: Google. Since it has such a 'simple' purpose for the user, it seems logical that it should be accessible to keyboard users.

#### Browser 1 - Firefox:

After typing in google.nl it is noticeable that not every link is accessible with the tab key. Some elements can be reached with the tab, but many are not. This way you jump from the 'I'm guessing' right to the 'Settings' at the bottom right of the page. As a user, you will therefore not reach the links 'about' to Conditions. Also, only 4 elements can be reached with the tab key:
<video controls="controls" width="800" height="600" 
       name="Google - Testing movie" src="https://user-images.githubusercontent.com/35265583/110849153-32e9c180-82af-11eb-8bad-b58993130ab9.mov"></video>

#### Browser 2 - Brave:

After typing google.nl on Brave, on the other hand, you notice that it is accessible to keyboard users. Every link on the page can be reached with the tab and it is clearly visible when you as a user have focused on a part of the page, except on the search bar. This could have been a bit clearer for the user:
<video controls="controls" width="800" height="600" 
       name="Google - Testing movie" src="https://user-images.githubusercontent.com/35265583/110849175-367d4880-82af-11eb-8810-f8f53adf0ae7.mov"></video>

### Kinepolis

Then we looked at the Kinepolis website where I am currently working myself. Somehow I already knew here (since the website doesn't look great either) that this site would not really be accessible.

#### Browsers - Brave & Firefox

After typing the Kinepolis.nl link in both browsers, the first thing to see is a list of the different locations where you have to make a choice. But if you only depend on the keyboard, you cannot see what you are focused on. The links at the bottom show that you are focused on the element, but this is unclear to the user. In addition, there are so many links that you feel endlessly tabbing:

<video controls="controls" width="800" height="600" 
       name="Google - Testing movie" src="https://user-images.githubusercontent.com/35265583/110850641-4f3a2e00-82b0-11eb-8443-dd51726dcc6f.mov"></video>

<img width="806" alt="Screenshot 2021-03-11 at 21 23 18" src="https://user-images.githubusercontent.com/35265583/110850443-14d09100-82b0-11eb-9f3f-22691cfab28d.png">

## Resources:

- WebAIM: Keyboard Accessibility. (2020, 10 november). WebAim. https://webaim.org/techniques/keyboard/
- How to browse websites using a keyboard only. (z.d.). Accessibility Developer Guide. Geraadpleegd op 11 maart 2021, van https://www.accessibility-developer-guide.com/knowledge/keyboard-only/browsing-websites/
