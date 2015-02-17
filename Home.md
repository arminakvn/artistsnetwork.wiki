## Setup:

Fork the project to your github account, then clone the repo to your desktop/local machine, and cd into it in terminal (you can do the same if you downloaded it: unzip and cd into it in terminal). 

Then you need to have [Homebrew] (http://brew.sh) installed. You can run the following command in terminal:
```
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
then using hombrew to install the followings in terminal:
```
brew install npm
brew install mongodb
```
Then you will use npm to install [Brunch] (http://brunch.io):
```
npm install -g brunch
```
Then you can use the `npm install` and `bower install` for installing the node packages, and javascript libraries required for development.
Now you should be able to start the [mongoDB] (http://www.mongodb.org) database with:
```
mongod --path data/db --rest
```
Start the server:
```
node server.js
```
Finally start the development with watching for the project to compile:
```
brunch watch --server
```