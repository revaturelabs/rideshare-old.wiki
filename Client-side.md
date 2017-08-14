## Architecture and Development

The client-side application is implemented using HTML5, CSS3, and AngularJS. Babel enables the use of modern (ECMAScript 6/2015+) JavaScript during development while still supporting older browsers. Npm and webpack are leveraged to facilitate better code organization and easy management of third-party JavaScript dependencies. The [index.html](https://github.com/genesisb17/RideShare/blob/master/rideshare/src/main/webapp/static/index.html) file is the only document served by the Spring Boot application, and it's just an empty document that loads the bundled client application that is produced by webpack. 

View routing is managed using UI-Router. Router states are registered dynamically during client application startup in order to adapt to the different access permissions of different users. To create a new view, add a partial html file to `src/main/webapp/static/partials` and a corresponding JavaScript controller in `src/main/webapp/static/js/controllers`. Naming conventions for the JavaScript controllers should follow their HTML counterparts with .controller added. Ergo, a controller for the _driver.html_ should be named _driver.controller.js_. After creating a controller and template, modify [app.routing.js](https://github.com/genesisb17/RideShare/blob/master/rideshare/src/main/webapp/static/app.routing.js) by adding an `import` statement for the new controller after the existing import statements and including a call to `$stateRegistry.register()` for the newly created view in the correct part of the `routing` function. Follow the format used to add existing views and be sure to use `template: require('./partials/VIEW_NAME.html')` instead of `templateUrl: './partials/VIEW_NAME.html'`. Partial-page rendering only refreshes the portions of a page that have changed, thus removing the need for the whole page to be refreshed. To learn more about partial-page rendering, you can read a summary of it [here](https://msdn.microsoft.com/en-us/library/cc295299.aspx). Bundling the HTML partials into the application via webpack means that the client never has to request partials from the server once the application has loaded.

 As mentioned in the [[Development Process page|https://github.com/genesisb17/RideShare/wiki/Development-Process#logging]], logging should not be done with console.log() statements for completed JavaScript controllers.

To add new third-party dependencies to the client application please locate the desired dependency on either [npmjs.com](https://www.npmjs.com/) or [GitHub](https://github.com) and use `npm i --save NPM_PACKAGE_NAME` or `npm i --save github:GITHUB_USERNAME/REPO_NAME` respectively to add it to the package.json file. If the dependency's documentation does not provide any explanation for using it with webpack, then simply include an `import` statement in [app.js](https://github.com/genesisb17/RideShare/blob/master/rideshare/src/main/webapp/static/app.js) like the one used to import angular.js. These instructions apply to both JavaScript and CSS dependencies. Prefer obtaining dependencies from npm over GitHub. If you are importing an AngularJS module, you must also include its name in the call to `angular.module()`.

The Date/Time Picker is a custom AngularJS directive used in the Ride models. More information about this component can be found at this [[repository|https://github.com/dalelotts/angular-bootstrap-datetimepicker]].

Web pages are styled with CSS3 and applied uniformly through the [app.css](https://github.com/genesisb17/RideShare/blob/master/rideshare/src/main/webapp/static/css/app.css) file. The CSS is mainly composed of styles that are provided by Revature. The CSS document is separated into style categories that can be used to easily find the styling element you need. Inline styling is acceptable for minor needed changes within a page, such as removing text decoration.

The only section of the app.css that has not been pre-defined by Revature is the panel section. The panels have been added to style the various accordions used throughout the site for a more mobile-friendly design. Most importantly, the `panel-heading` style in the CSS sheet adds the arrows to the accordion headers that show if a section is expanded or not. Any new styling components should also follow Revature's branding guidelines. 

A few Bootstrap elements are included in the application to ensure the site is responsive, namely the navigation bar, the tabs, and the accordion.

When creating Bootstrap elements, make sure elements on the same page have unique `id`s. 
**Note:** Any Bootstrap element that users an anchor tag, `<a>`, needs to have the `target = “_self”` attribute so the UI-Router knows the link should not navigate to a new view.

When using an accordion with `ng-repeat`, the `data-target` and `id` of the collapsible `div` both need to be unique. The best way to autogenerate an `id` is to use of AngularJS Expression bindings so the `id` of the current element will be placed into the tag.

google maps api stuff here too
The Google Maps API was utilized to provide a map view of routes and common points of interest, as well as for maintaining the coordinates of locations. You can learn more about the Geocoding API, which was used for latitude and longitude retrieval, [[here|https://developers.google.com/maps/documentation/geocoding/intro]].  

Talk about path, folders where they should be stored??? \RideShare\rideshare\src\main\webapp
Someone that’s not theresa or chantel is going to have to add the webpack stuff (´・◡・｀)

[uml img]

## Technologies
- HTML5
- AngularJS
- JavaScript 
- Bootstrap 3
- CSS3