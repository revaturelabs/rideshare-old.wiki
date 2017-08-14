## Development Environment

- Requires Java 8 or higher
- Requires [Node.js](https://nodejs.org/en/) v6.11.x or higher (just use the latest available version so you get a newer version of npm)
- Requires Oracle 12g database (to test the application)


## Dependencies

Training Wheels leverages Maven and npm for dependency management.

For all dependencies, please consult the [pom.xml](https://github.com/genesisb17/RideShare/blob/master/rideshare/pom.xml) and [package.json](https://github.com/genesisb17/RideShare/blob/master/rideshare/package.json)


## Environment Variables
These must be set prior to running the program. Ask your team lead for their values.

- `RIDESHARE_DATABASE_URL`
- `RIDESHARE_DATABASE_USERNAME`
- `RIDESHARE_DATABASE_PASSWORD`
- `RIDESHARE_KEYSTORE_NAME`
- `RIDESHARE_KEYSTORE_PASSWORD`
- `RIDESHARE_SLACK_ID`
- `RIDESHARE_SLACK_SECRET`
- `RIDESHARE_SLACK_VERIFICATION`
- `RIDESHARE_SLACK_TEAM`
- `RIDESHARE_JWT_SECRET`