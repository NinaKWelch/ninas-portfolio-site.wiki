# Guide to setting up a project

## Seting up a local server for iOS

1. Install [XCode Developer Toolset](https://developer.apple.com/xcode/)
2. Install [Homebrew Package Manager for macOS](https://brew.sh/)
3. Open the Terminal and install latest version of [Python Programming Language](https://www.python.org/) via Homebrew with `brew install python`
4. In Terminal, open the project directory, ie. `cd name/project`
5. Then run `python3 -m http.server 8000` (for Python 3)
6. To view the project, write http://127.0.0.1:8000 to the address bar in your browser
7. To exit the local server, go to the terminal and press **control + C**

## Installing [Node.js](https://nodejs.org/en/) and [npm](https://www.npmjs.com)
Node.js is an open-source, cross-platform JavaScript run-time environment that executes JavaScript code server-side.

* Open the Terminal and install Node.js globally via Homebrew with `brew install node`
* If Node.js is already installed, run `brew update` and then `brew upgrade node`
to ensure you're using the latest version
* Once Node.js is up to date, check that it has the latest version of **npm** JavaScript package manager (npm gets updated more frequently than Node.js). To test, run `npm -v`. If npm needs to be updated, run `npm install npm@latest -g`

## Installing other global packages

### [Grunt](https://gruntjs.com/)
Grunt is a JavaScript task runner, a tool used to automatically perform frequent tasks such as minification, compilation, unit testing, and linting.
* To install Grunt, run `npm install -g grunt-cli`

### [Gulp](https://gulpjs.com/)
Gulp is a toolkit for automating painful or time-consuming tasks in your development workflow, so you can stop messing around and build something.
* To install Gulp, run `npm install --global gulp-cli`

### [Git](https://git-scm.com/)
Git is a version control system for tracking changes in computer files and coordinating work on those files among multiple people.
* To install Git, run `brew install git`

### [Sass](https://sass-lang.com/)
Sass (Syntactically Awesome Style Sheets) is an extension of CSS that enables you to use things like variables, nested rules, inline imports and more. It also helps to keep things organised and allows you to create style sheets faster.

There are [few options](https://sass-lang.com/install) for installing Sass globally. I used Ruby Sass, but looks like Dart Sass would be a good alternative.
* To get the newest version of [Ruby](https://www.ruby-lang.org/en/), run `brew install ruby`
* To install Sass, run `sudo gem install sass`

### [Image Magick](https://www.imagemagick.org/script/index.php)
ImageMagick is a free and open-source software suite for displaying, converting, and editing raster image and vector image files.
* To install Image Magick, run `brew install imagemagick`

### [Graphics Magick](http://www.graphicsmagick.org/)
GraphicsMagick is a robust collection of tools and libraries to read, write, and manipulate an image in any of the more popular image formats including GIF, JPEG, PNG, PDF, and WebP. 
* To install Image Magick, run `brew install graphicsmagick`

## Homebrew maintenance
* To check what packages are installed, run `brew list`
* To check that Homebrew is up to date, run `brew update`
* To update packages, run `brew upgrade`
* To check if all packages are working without issues, run `brew doctor`

[Homebrew FAQ](https://docs.brew.sh/FAQ)

***

## Setting up the project files
+ Create a project folder with three subfolders: **css**, **img** and **js**
+ Create `index.html` and place it in the project folder
+ Create `styles.css` and place it in the **css** subfolder
+ Create `scripts.css` and place it in the **js** subfolder
+ Create `README.md` and place it in the project folder
+ Create `package.json` file (required for projects that use Node.js)
    - Open Terminal and go to the project directory, ie. `cd name/project`
    - Run `npm init` to create a basic `package.json` 
+ Run `npm install grunt --save-dev` to install the latest version of Grunt locally
+ Create `gruntfile.js `and place it in the project folder
     - More info at [https://gruntjs.com/getting-started](https://gruntjs.com/getting-started)
