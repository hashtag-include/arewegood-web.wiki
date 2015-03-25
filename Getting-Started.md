### Prerequisites
* Install [Ruby](https://www.ruby-lang.org/)  
* Install [Sass](http://sass-lang.com/) with `gem install sass` (after installing Ruby)
* Install [Node.js](http://nodejs.org/)  
* Install [Gulp](http://gulpjs.com/) with `npm install -g gulp` (after installing Node.js)
* Install a development environment such as [Atom](https://atom.io/) or [Sublime Text](http://www.sublimetext.com/)
* Install [Google Chrome](http://www.google.com/chrome/) for running the project. Please note, this is a requirement for the build tools to auto-launch the browser.
* Open the OneNote document and download authentication.json contained in `Files >> Config` and place in `arewegood-web/config`. This file is not tracked by git so it will not show up in the repository. This means if you are having an issue, check the document and the associated changelog to make sure everything is up to date. If you make a change, make sure to upload the new version and add your changes to the changelog.
* Add the following lines to your hosts file (for help, [see here](http://www.howtogeek.com/howto/27350/beginner-geek-how-to-edit-your-hosts-file/))  
`127.0.0.1 arewegood.local`  
`127.0.0.1 api.arewegood.local`  

### Running the Project
* After cloning the repository for the first time, run `(sudo) npm install` and from the project directory
* `gulp` to build an optimized, production-ready version to the `.build` directory
* `gulp watch` to build the project, start and preview the build, and watch for changes