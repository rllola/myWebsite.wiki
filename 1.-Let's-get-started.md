# The structure #

The structure of an application is really important because it can pretty easily become messy. We might also want the app to be scalable, to easlily add features, so starting with a good structure of your project is quite important.

I used the really good [scotch.io](https://scotch.io) article to create the structure :
https://scotch.io/tutorials/angularjs-best-practices-directory-structure

It will look like this : 
```
myWebsite/
-- app/
   |-- src/ #For images, videos, ...
   |-- styles/ #For css & fonts
   |-- shared/ #shared composants like directives, header, footers
   |-- features/ #For the different features of the website controllers views & factories
   |-- index.html
   |-- app.js
-- Package.json
-- Gruntfile.js
```
You don't have to use the exact same structure but try to keep a logic and avoid grouping your files by type but more by use. Once again there is no define structure for project.


So go in you workspace and create a new directory for this project : 
```
$ mkdir myWebsite
$ cd myWebsite
$ mkdir app
$ cd app
$ mkdir src
$ mkdir styles
$ mkdir shared
$ mkdir features 

```
Now we can start installing Grunt then Bower.

