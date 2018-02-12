Welcome to the upgraded-octo-guacamole wiki!


## Travis CI
1. Activate repository in travis-ci profile page.
2. Add `.travis.yml` file to repository root.
3. Push changes to trigger builds

### .travis.yml configuration
* specify language and version (e.g., node_js 8)
* add to `install` section for prerequisites (e.g., `npm install`)
* add to `scripts` section to do the main processes (e.g., lint, build, test)
* add to `deploy` section to configure deployment
* add to `branches` section to specify which branches will trigger the process
