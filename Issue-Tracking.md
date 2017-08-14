## Bugs and Enhancements

No software is without bugs. When a bug inevitably reaches production, please report the issue [here](https://github.com/genesisb17/RideShare/issues). Click the 'New Issue' button, and you will be provided a form to submit the issue.

### Conventions

Please follow the issue template provided in the form. Complete the following:

- Issue Description
- Expected behavior
- Actual behavior
- Steps for replicating the bug
- To the right of the form, you will notice Assignees, Labels, Projects, and Milestone. Do not select an assignee or milestone, as the project manager will allocate the appropriate time and resources for the issue.

An issue must be assigned a descriptive label:

- **Feature:** new functionality for the application, such as a new graph or workflow
- **Bug:** reporting unexpected behavior in the production system
- **Enhancement:** new ways to improve non-functional requirements (performance, security, maintainability, etc)
- **Cosmetic:** UI/UX improvements, alignment with Revature branding guidelines, etc
- **Production:** a change not related to application functionality that is necessary before the application can be put into full production
- **Question:** general questions and suggestions

When a new issue is raised, the application support team must respond by attaching a priority label to the issue and assigning the ticket to a team member. If no resources are available to respond to the ticket, leave the Assignee blank until another wave of developers arrive. Only one priority label may be selected from the following:

- **Critical:** The issue poses severe threats to security, data integrity, or continuity of the system. The issue must be resolved as rapidly as possible. Typically not used to describe a new feature, unless that feature is demanded by a client or high priority stakeholder. Examples include security vulnerabilities, severe performance issues, or race conditions.
- **High:** The issue prevents the user from performing tasks within the application with no known workaround. The issue must be resolved by the next release. Usually used to describe a feature that has been released but is no longer functioning properly. Examples include user input being lost, unaccessible features or views, or null/inaccurate data in reports.
- **Medium:** The issue does not interfere with the user's duties and generally have little impact. Includes bugs where a reasonable workaround exists. The issue should be resolved by the next release as time and resources permit. Usually used to describe UI layout problems, code cleaning and enhancements, and refactoring duties. Examples include CSS positioning, missing automation tests, and other issue that are not client-facing.
- **Low:** The issue has significantly low impact to the operations of the application. The issue should be resolved as time and resources permit. Usually used to describe cosmetic flaws outside of client-facing modules. Examples include typographical erorrs, formatting issues, and remaining TODO comments.


### Completion

Create a separate branch to keep your work isolated from development and production code. When a fix is made, comment on the ticket to explain the solution, attaching any screenshots if applicable. Once the ticket has been resolved and approved by a team lead, close the ticket.