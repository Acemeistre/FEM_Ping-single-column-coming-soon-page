# Frontend Mentor - Ping single column coming soon page solution

This is a solution to the [Ping single column coming soon page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/ping-single-column-coming-soon-page-5cadd051fec04111f7b848da). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshots](#screenshots)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
    - [Achievements](#achievements)
    - [Challenges](#challenges)
    - [Continued development](#continued-development)
  - [AI Collaboration](#ai-collaboration)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the interface depending on their device's screen size
- See hover and focus states for all interactive elements on the page
- Receive an error message when the form is submitted if:
  - Any input field is empty
  - The email address is not formatted correctly

### Screenshots

#### Mobile default
![Screenshot](./images/mobile-default.jpg)
#### Mobile error
![Screenshot](./images/mobile-error.jpg)
#### Tablet default
![Screenshot](./images/tablet-default.jpg)
#### Tablet error
![Screenshot](./images/tablet-error.jpg)

*Desktop has been left out due to the exact same layout design as the tablet display.

### Links

- Solution URL: [GitHub repo](https://github.com/Acemeistre/FEM_Ping-single-column-coming-soon-page
/)
- Live Site URL: [Live site](https://acemeistre.github.io/FEM_Ping-single-column-coming-soon-page
/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Grid
- JavaScript

### What I learned

#### Achievements
- Since the starter files did not include social media icons, I integrated Font Awesome via its CDN. I learned how to structure accessible icon links using aria-label on the parent `<a>` tags while keeping the `<i>` tags purely decorative.
- Unlike previous projects where I used raster `<img>` icons that required CSS filter: brightness(0) invert(1) workarounds on hover, I learned that Font Awesome `<i>` elements behave like regular text, allowing to use standard color and background-color properties, and keep their circular borders uniform by styling the parent `<a>` tags (inline-flex, equal width and height, and border-radius: 50%).
- Building on my previous form validation work, I expanded the JavaScript logic using an if / else if / else chain to handle both empty submissions and improperly formatted email addresses with distinct, dynamic error messages injected via .textContent into an aria-live="polite" container.
- Responsive Form Layout with CSS Grid: On mobile, I stacked the form elements cleanly with Flexbox.
- I added intentional :focus-visible outlines across all interactive elements, customizing the outline thickness and outline-offset to match each component's shape.


#### Challenges
- Debugging why the input border wasn't turning red helped reiterate the difference between descendant selectors (form.error .email, where .error is toggled on the parent `<form>`) and compound selectors (.error-msg.error, where .error is toggled directly on the element itself).
- Applying margins directly to the input and button caused an unintended indentation on mobile block/flex layouts. Switching the mobile form to a Flexbox column with gap kept the elements flush on small screens while transitioning cleanly to CSS Grid on larger viewports.


#### Continued development
- While CSS layouts and responsive patterns now feel close to being second nature, JavaScript still feels very difficult, despite starting to see a pattern of:
  - Select: (Grab the elements needed).
  - Listen: (Wait for a user action, like .addEventListener).
  - React: Check a condition (like if / else) and toggle a class (.classList.add / .remove) so CSS handles the visual change. 

- In upcoming projects, I want to keep practicing the core DOM interaction loop—selecting elements, listening for events, and toggling state classes—until it becomes just as automatic as writing CSS.

- Return to freecodecamp.org to keep practicing JavaScript as it's now easily the thing I'm least confident in.

### Useful resources
- [W3Schools](https://www.w3schools.com/html/default.asp) - Quick syntax reference for Font Awesome icon integration and CSS pseudo-classes like :focus-visible.
- [CSS-Tricks](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) - Helpful visual guides for aligning responsive layouts with Flexbox and CSS Grid.
- [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide) - Go-to reference for semantic HTML form elements, aria-live accessibility attributes, and JavaScript regex validation.


### AI Collaboration

- Tools used - Google AI.
- Used for - debugging and brainstorming solutions.

## Author

- Website - [Glenn Niblett](https://acemeistre.github.io/Glenn-Portfolio/)
- Frontend Mentor - [@Acemeistre](https://www.frontendmentor.io/profile/Acemeistre)
- Twitter - [@Acemeistre](https://x.com/Acemeistre)
