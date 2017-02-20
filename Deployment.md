Presumably once you've written your service, you'll also want to deploy it somewhere. We've tried to make this package as platform agnostic as possible, so it should be able to run wherever you want it, whether that's an on-prem server, or a cloud service such as AWS, Azure or Google Cloud.

Our team only has experience with AWS Elastic Beanstalk so our documentation will be limited, however it shouldn't be hard to have a similar process under a different provider

## .Net Core deployment for AWS Elastic Beanstalk (See Cimpress.Nancy.DotnetCoreBeanstalk.Demo)

In order to deploy to .Net Core, you need to create a zip file with the result of `dotnet publish`. This gets bundled up with a deployment manifest into a final zip file, which is then ready to be deployed to Elastic Beanstalk with the `eb deploy` command.

## .Net Framework deployment for AWS Elastic Beanstalk

Deploying for .Net Framework is a little different than simple creating a zip file. For this you need to run msbuild with 'DeployOnBuild' set to true, and the default IIS app path as '"Default Web Site"'. Building in this way compiles the application to let IIS/Elastic Beanstalk know how it should be started. You should be able to upload the resulting zip file to beanstalk with `eb deploy` and you're good to go!