# Welcome to the PushNotificationClient wiki!

##  About
This is the Repository for the Frontend Part of my Project. It is mostly written in Angular/Typescript/Javascript/Html/Css.
This is a Prototype for a PWA(Progressive Web App) which i'm creating for my Bachelors Degree. You can Install this Application aswell as recieve Push-Notifications

##  Getting started
What you're going to need is:
*  [Node](https://nodejs.org/en/download/)
*  [Angular Cli](https://www.npmjs.com/package/@angular/cli)
*  [Chrome](https://www.google.com/chrome/) or [Firefox](https://www.mozilla.org/de/firefox/new/) or [Edge](https://www.microsoft.com/de-de/edge)
*  [http-server](https://www.npmjs.com/package/http-server)

after you installed node and imported the Repository you have to install the http-server. Your Project is almost ready, you now have to build the project with **ng build --prod**. This will create a production version of your Project. This is needed as the Service worker only works in the production version

Now you can run your Project with **http-server -p 4200 dist/PushNotificationClient**

