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
