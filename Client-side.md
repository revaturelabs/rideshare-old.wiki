## Architecture

Web page content is built in HTML5. All the HTML web pages are created as partial pages. Partial-page rendering  only refreshes the portions of a page that have changed, thus removing the need for the whole page to be refreshed. To learn more about partial-page rendering, you can read a summary of it [here](https://msdn.microsoft.com/en-us/library/cc295299.aspx).  The [index.html](https://github.com/genesisb17/RideShare/blob/master/rideshare/src/main/webapp/static/index.html) file contains the header and all the CDNs needed for required libraries. Any changes to the header or the libraries imported should be done in the [index.html](https://github.com/genesisb17/RideShare/blob/master/rideshare/src/main/webapp/static/index.html). 

Web pages are styled with CSS3 and applied uniformly through the [app.css](https://github.com/genesisb17/RideShare/blob/master/rideshare/src/main/webapp/static/css/app.css) file. 

Individual controllers are written in JavaScript in each page. Naming conventions for the JavaScript controllers should follow their HTML counterparts with .controller added. Ergo, a controller for the _driver.html_ should be named _driver.controller.js_.  All JavaScript controllers must be mapped in the [app.js](https://github.com/genesisb17/RideShare/blob/master/rideshare/src/main/webapp/static/app.js) file. As mentioned in the [[Development Process page|https://github.com/genesisb17/RideShare/wiki/Development-Process#logging]], logging should not be done with console.log() statements for completed JavaScript controllers. 

[uml img]

## Technologies
- HTML5
- AngularJS
- JavaScript 
- Bootstrap 3
- CSS