## Architecture

Web page content is built in HTML5. All the HTML web pages are created as partial pages, with the UI-Router providing the appropriate page view[halp?]. Partial-page rendering only refreshes the portions of a page that have changed, thus removing the need for the whole page to be refreshed. To learn more about partial-page rendering, you can read a summary of it [here](https://msdn.microsoft.com/en-us/library/cc295299.aspx).  The [index.html](https://github.com/genesisb17/RideShare/blob/master/rideshare/src/main/webapp/static/index.html) file contains the header and all the CDNs needed for required libraries. Any changes to the header or the libraries imported should be done in the [index.html](https://github.com/genesisb17/RideShare/blob/master/rideshare/src/main/webapp/static/index.html). 

Individual controllers are written in JavaScript in each page. Naming conventions for the JavaScript controllers should follow their HTML counterparts with .controller added. Ergo, a controller for the _driver.html_ should be named _driver.controller.js_.  All JavaScript controllers must be mapped in the [app.js](https://github.com/genesisb17/RideShare/blob/master/rideshare/src/main/webapp/static/app.js) file. As mentioned in the [[Development Process page|https://github.com/genesisb17/RideShare/wiki/Development-Process#logging]], logging should not be done with console.log() statements for completed JavaScript controllers. 

AngularJS talk about stuff here? data-binding , forms, directives?  ui-router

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