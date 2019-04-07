## Root Directory
This is where all the files for the Angular Owmedia project live divided in to several directories (folders)  
The most important files in the root directory is Index.html, styles.css and the src directory
## Index.html
This is the parent HTML file, all other HTML will live inside this one. Since Angular is a single page application framework
## styles.css
This file controls the main styles for all the project. Any changes done here will reflect on the whole site. 
## e2e
This directory contains all the automated tests that can be run before deploying to verify that the site is configured properly 
## src
This directory houses all of the main sub modules implemented for owdmedia it is divided in to 2 main components. App and assets
* In App you can find all the sub modules of the site such ass Collections and Galleries
* All assets required to run the site will live here
## src/app
In this directory you will find the mayor components grouped up.  
* Home  --> The home screen where the 4 mayor buttons exist (Collections, Search, gallery, download)
* Carousel --> This is the base for all carousel, a single html file to generate all
* Collections --> HTML bundle for the collection galleries
* year --> HTML bundle for the galleries sorted by year
## src/assets
see Asset management for more information
## src/app/carousel
Carousel component is divided in to 4 Files
* carousel.component.css --> If a specific CSS class or logic needs to be implemented ONLY for the carousel
* carouse.component.html --> This is the HTML file of the carousel any physical changes to the carousel can be made here
* carousel.component.spec.ts --> This is a file for running test (Ignore this file)
* carousel.component.ts --> Typescript file where business logic can be implemented requires typescript not javascript
## src/app/collections
Carousel component is divided in to 4 Files
* collection.component.css --> If a specific CSS class or logic needs to be implemented ONLY for the collection galleries
* collection.component.html --> This is the HTML file of the collection galleries any physical changes to the galleries can be made here
* collection.component.spec.ts --> This is a file for running test (Ignore this file)
* collection.component.ts --> Typescript file where business logic can be implemented requires typescript not javascript
## src/app/home
Homecomponent is divided in to 4 Files
* home.component.css --> If a specific CSS class or logic needs to be implemented ONLY for home screen
* home.component.html --> This is the HTML file of the home screen any physical changes to the home component can be made here
* home.component.spec.ts --> This is a file for running test (Ignore this file)
* home.component.ts --> Typescript file where business logic can be implemented requires typescript not javascript
## src/app/year
Year gallery component is divided in to 4 Files
* year.component.css --> If a specific CSS class or logic needs to be implemented ONLY for year galleries
* year.component.html --> This is the HTML file of the year galleries any physical changes to the galleries can be made here
* year.component.spec.ts --> This is a file for running test (Ignore this file)
* year.component.ts --> Typescript file where business logic can be implemented requires typescript not javascript