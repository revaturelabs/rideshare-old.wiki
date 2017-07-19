## Branching and Pull Requests

The `master` and `dev` branches are protected from pushing directly. The master branch is reserved for production-safe code, and the `dev` branch is used as a collaborative branch to develop features as we work our way up to the next release. The `dev` branch is built using continuous integration (CI), tested, and then approved for a merge into `master`. To contribute, your team will create a single branch to work with during your sprint.

Your team must submit pull requests (PR) to get your code accepted into the `dev` branch. When creating a pull request in the “Purpose of Pull Request” it is best to insert your assigned issue. For example, if you are working on issue 500 you insert #500. You must never submit code to master branch! Commit messages must accurately describe what your work entails, though your project manager may ask for a demo of your changes. As general advice, always pull `dev` to integrate other teams' code, resolve merge conflicts locally, and then open your PR. Any PR that contains substantial merge conflicts will be rejected. You may continue to work on your branch after opening a PR, but always pull `dev` and update your branch just before your code review.

If you need an experimental branch, do not push these to the remote repository.

## Classes

Classes must begin with a capital letter and CamelCase the remaining SuchAsThis, and methods/variables will begin with a lowercase letter and CamelCase the remaining suchAsThis. These standards apply to both Java and JavaScript. All database objects must be named with CAPS LOCK and underscore-separated words SUCH_AS_THIS. Using Ctrl+Space to name your variables is advised. All files must end with a new-line character. Most of our teams use either Eclipse, so before merging your code, use Ctrl+Shift+F, Ctrl+Shift+O, and Ctrl+I auto-format code. *Tabs not spaces* (sorry). For simplicity, our preferred formatting is the Eclipse default, so if you prefer another IDE, you may need to reconfigure your formatting settings. These conventions prevent any unnecessary spacing issues when resolving merge conflicts.

Use LF over CRLF line endings. To check if git is automatically converting your line endings do `git config core.autocrlf` if set to true, git will automatically ignore your line endings and convert them to CRLF. To change, run `git config core.autocrlf false`.


## Continuous Integration/Continuous Deployment (CI/CD)

Caliber leverages CI/CD practices to streamline build/test procedures, ensure higher quality, and increase awareness and transparency of project health. All approved PRs into v2 and master undergo automated builds, tests, and deployment to the UAT (user acceptance testing) server. GitHub sends a webhook to Jenkins, who in turn will initiate a Sonarqube static code analysis. Jenkins will also fire a Maven build to cycle through compilation, testing, packaging, and installation. Using the tomcat-maven-plugin, Maven will deploy the WAR file to the Tomcat server for UAT. If the Sonarqube analysis passes the Quality Gate, Maven will start a suite of Selenium automation tests directed by Cucumber framework and Gherkin feature files (scheduled Caliber v1.3). Build health notifications will be sent to the teams' Slack channel to maintain developer awareness.

If the build fails for any reason, the responsibility of fixing the build falls onto the team that pushed the new code.

CI-CD

Some projects leverage CI/CD/CD, which includes Continuous Delivery, but this project has yet to build sufficient automation testing to safely create a pipeline directly to the production system. When manual testing is replaced with a full suite of JUnit, Selenium, and Cucumber tests, then CI/CD/CD can be materialized.

Useful links

Jenkins: http://dev-caliber.revature.tech/jenkins

Sonarqube: http://dev-caliber.revature.tech:9000

Note: Please ask your project manager for login credentials for these services.

Documentation

New features and changes to existing components must be formally documented in the Wiki. When a feature is complete, update the User Guide to reflect the changes in process and/or newly developed functionalty. Include screenshots depicting step-by-step instructions for leveraging the feature and describe the proper usage of the system. Follow the layout and conventions in existing documentation for guidance.

For system components, update the Architecture documentation if your changes have refactored the design of the client-side, server-side, database, or other modules. As a general rule, creating new Java classes and Angular modules/services will require changes to component diagrams, and each new version requires updates to the Java docs.

All documentation, excluding Java docs, must have include the Revature logo at the top of the page and a copyright disclaimer at the bottom of the page preceded by three line breaks.

Class, method, and variable declarations must contain JavaDoc comments. AngularJS controller, factory, and function declarations must also have a similar notation to describe the features of the code.

/** Example */ public void go(){ }

Logging

All logging must be processed through Log4j. Pull requests that contain System.out.print() statements will be rejected. Simply create a logger with the following line of example code:

Logger log = Logger.getLogger(YourClass.class);

In the AngularJS code, your components must inject the $log service to perform logging. Any pull request containing console.log() or window.alert() statements will be rejected.

Caliber stores logs in one of three log files depending on the threshold:

caliber/logs/output.log -> DEBUG
caliber/logs/troubleshoot.log -> ERROR
caliber/logs/extreme.log -> FATAL
ERROR messages are used for general exception handling. This file is used to debug issues at runtime. The FATAL logs are strictly for exceptions that denote significant trouble with the application. In the future, extreme.log will cause alerts for application support team to fix the problem immediately. Example of when to use FATAL: catching an exception thrown by a framework that indicates a misconfiguration.