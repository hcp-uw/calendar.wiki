# Overview
One HTML file and at least one JS file that it refers to.

- HTML:
        - imports library with a URL. File is called `index.global.js`
        - then link your external JS with calendar configuration!
	- has a div in the body called "calendar". May need more scripts like CSS. Those can be linked to locally or online.
- JS:
	- don't import anything, since it can access the library imported by the HTML.
	- make... object that comes from document getElementId('calendar').
	- create calendar object with that object as the parameter and specify options.

