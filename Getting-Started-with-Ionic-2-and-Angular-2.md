The official documentation and some helpful resources for development in Ionic can be viewed [here](https://ionicframework.com/docs/developer-resources/). At the time this tutorial was written, the Ionic 2 Crash Course was slightly outdated.

# Install the Dependencies
First, have Node.js installed. In the Node.js command line, enter the command 
```
npm install -g cordova ionic
```
After the dependencies have been installed, we can create our first Ionic Angular project. Enter the command
```
ionic start myApp --type=ionic-angular
```
This will create a new directory called myApp in the current working directory. Select the tutorial starter code. Enter the newly created directory by entering the command
```
cd myApp
```
We can run the application in a testing environment by entering the command
```
ionic lab
```
We can view how our application appears on different platforms by clicking the Platforms drop-down menu on the top right, and checking off the platforms we want to view. 

If you are using the Atom text editor, you can open up the project by entering the command ```atom .``` into the command line while in the project directory. Here are some folders and a brief explanation of their purpose.

## hooks
The hooks folder contains scripts that are run before, during, and after building and testing the app. Could be useful for preparing a Cordova build.

## node_modules
This is where Node.js and npm store all the JavaScript dependencies that the app is going to use like Angular 2 and Ionic.

## resources
The resources directory stores our icon and splash screen that get generated with Cordova to actually become our splash screens and icons in the app. 

## www
The www folder is the static output folder for our app. Every time Ionic builds our code and runs it, that code goes in this directory. Can be thought of as the root of a static web server, so it's really just running index.html and accessing a few files.

## src
The src directory is where most of our app code runs and this is where we're going to spend most of our time. The first folder inside the src folder is the app folder.

## src/app
Runs the initial code that jump starts, or bootstraps the app. 
In Angular 2 and Ionic 2, the app is just a tree structure of components. Meaning, there is one component at the top called the **root component** or **app component** that is basically the first component that runs the app.


### Files

```app.scss``` A global css and sass to theme the app. 


```main.ts``` An entry point for the app that tells Angular to bootstrap and run.

## src/assets
The assets folder is where you will store static assets like images that get bundled in the build process and output in the www/assets folder.

## src/pages
This is where the code for every single one of our pages live.

## src/themes
We can go in here to change the look and feel our app.


***
# Notes/Observations
**NG module declaration** Angular 2 Requires every single app to have an NG module declaration. In the NG module definition, we have to list out all the components that we're using, import the Ionic module, and specify other entries and providers. 
 


