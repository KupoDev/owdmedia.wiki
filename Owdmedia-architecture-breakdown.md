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
## src/app/collections
## src/app/home
## src/app/year