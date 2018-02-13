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

## AWS CodeDeploy
1. [Create an IAM User for CodeDeploy](https://docs.aws.amazon.com/codedeploy/latest/userguide/getting-started-provision-user.html)
  * Programmatic access
  * Attach directly: AWSCodeDeployFullAccess
  * Add access key id and secret access key to Travis CI repository settings -> environment variables (display value in build log OFF)
  * The names of these environment variables will need to be added to the `.travis.yml` file.
2. [Create a service role for CodeDeploy](https://docs.aws.amazon.com/codedeploy/latest/userguide/getting-started-create-service-role.html)
3. [Create an IAM instance role for CodeDeploy](https://docs.aws.amazon.com/codedeploy/latest/userguide/getting-started-create-iam-instance-profile.html#getting-started-create-iam-instance-profile-console)
  * IAM -> Create Policy
  * Service: S3
  * Actions: S3:List*, S3:Get*
  * Resources: All resources (or specific buckets)
  * IAM -> Create Role
  * Service: EC2
  * Use Case: EC2
  * Permissions: search for the policy that was just created and check the box next to it
4. [Create an EC2 instance for CodeDeploy](https://docs.aws.amazon.com/codedeploy/latest/userguide/instances-ec2-create.html#instances-ec2-create-console)
  * Use the IAM instance role created above
  * Advanced Details: Add the script to install the code deploy agent upon launch (as described in the link above)
  * Add Tags: Key: Name, Value: <pick a name>
  * Configure the security group
5. [Verify the CodeDeploy agent is running](https://docs.aws.amazon.com/codedeploy/latest/userguide/codedeploy-agent-operations-verify.html)
6. [Create a CodeDeploy application and deployment group](https://docs.aws.amazon.com/codedeploy/latest/userguide/tutorials-github-create-application.html)
  * CodeDeploy -> Create Application
  * Platform: EC2
  * Environment Configuration: EC2 Instances -> Key: Name Value: <name picked in step 4 above>
  * Service Role: select the service role created in step 2.
7. [Create an AppSpec file](https://docs.aws.amazon.com/codedeploy/latest/userguide/application-revisions-appspec-file.html?icmpid=docs_acd_console)
  * specify files, hooks, and scripts
  * place in root directory of project
  * create a `server-scripts` directory (named as desired) to hold scripts to manage the deployment on the EC2 instance
  * create the necessary scripts and reference them in the AppSpec file for CodeDeploy to execute
8. Make an initial deployment
  * Configure `.travis.yml` to reference private AWS info via environment variables
  * Set the environment variables in the Travis CI repository settings
  * See Travis CI Docs [for CodeDeploy](https://docs.travis-ci.com/user/deployment/codedeploy/) and [for S3](https://docs.travis-ci.com/user/deployment/s3/) for more details
  * If deploying from Github, manually deploy in AWS console
    * Sign in to Github to allow access to the account
  * If deploying from S3
    * create the bucket and set up Travis CI to first deploy to S3
    * then set travis up to deploy to codedeploy with the S3 bucket info

With everything configured correctly, a push to a branch should trigger Travis CI to run your tests, build, and deploy to AWS CodeDeploy, stopping if an error occurs at any point along the way.
