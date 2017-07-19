## Branching and Pull Requests

The `master` and `dev` branches are protected from pushing directly. The master branch is reserved for production-safe code, and the `dev` branch is used as a collaborative branch to develop features as we work our way up to the next release. The `dev` branch is built using continuous integration (CI), tested, and then approved for a merge into `master`. To contribute, your team will create a single branch to work with during your sprint.

Your team must submit pull requests (PR) to get your code accepted into the `dev` branch. When creating a pull request in the “Purpose of Pull Request” it is best to insert your assigned issue. For example, if you are working on issue 500 you insert #500. You must never submit code to master branch! Commit messages must accurately describe what your work entails, though your project manager may ask for a demo of your changes. As general advice, always pull `dev` to integrate other teams' code, resolve merge conflicts locally, and then open your PR. Any PR that contains substantial merge conflicts will be rejected. You may continue to work on your branch after opening a PR, but always pull `dev` and update your branch just before your code review.

If you need an experimental branch, do not push these to the remote repository.


## Classes

Classes must begin with a capital letter and CamelCase the remaining SuchAsThis, and methods/variables will begin with a lowercase letter and CamelCase the remaining suchAsThis. These standards apply to both Java and JavaScript. All database objects must be named with CAPS LOCK and underscore-separated words SUCH_AS_THIS. Using Ctrl+Space to name your variables is advised. All files must end with a new-line character. Most of our teams use either Eclipse, so before merging your code, use Ctrl+Shift+F, Ctrl+Shift+O, and Ctrl+I auto-format code. *Tabs not spaces* (sorry). For simplicity, our preferred formatting is the Eclipse default, so if you prefer another IDE, you may need to reconfigure your formatting settings. These conventions prevent any unnecessary spacing issues when resolving merge conflicts.

Use LF over CRLF line endings. To check if git is automatically converting your line endings do `git config core.autocrlf` if set to true, git will automatically ignore your line endings and convert them to CRLF. To change, run `git config core.autocrlf false`.


## Continuous Integration/Continuous Deployment (CI/CD)

Training Wheels leverages CI/CD practices to streamline build/test procedures, ensure higher quality, and increase awareness and transparency of project health. GitHub sends a webhook to Jenkins, who in turn will initiate a Sonarqube static code analysis. Jenkins will also fire a Maven build to cycle through compilation, testing, packaging, and installation. Using the tomcat-maven-plugin, Maven will deploy the WAR file to the Tomcat server for UAT.

If the build fails for any reason, the responsibility of fixing the build falls onto the team that pushed the new code.

![](https://s4.postimg.org/ajmd5063h/ci-cd.png)


## Logging

All logging must be processed through Logback. Pull requests that contain System.out.print() statements will be rejected. Simply create a logger with the following line of example code:

Logger log = Logger.getLogger(YourClass.class);

In the AngularJS code, your components must inject the $log service to perform logging. Any pull request containing console.log() or window.alert() statements will be rejected.