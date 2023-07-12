# Lambda
https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_lambda-readme.html

`lambda.Code.fromBucket(bucket, key[, objectVersion])` - specify an S3 object that contains the archive of your runtime code.

`lambda.Code.fromInline(code)` - inline the handle code as a string. This is limited to supported runtimes.

`lambda.Code.fromAsset(path)` - specify a directory or a .zip file in the local filesystem which will be zipped and uploaded to S3 before deployment. See also [bundling asset code](https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_lambda-readme.html#bundling-asset-code).

`lambda.Code.fromDockerBuild(path, options)` - use the result of a Docker build as code. The runtime code is expected to be located at /asset in the image and will be zipped and uploaded to S3 as an asset.

- update the description with the current datetime
- use s3.listObjectVersions and grab the first one
- fromEcr EcrImageCodeProps
- SSM in the codebuild
- Read the S3 file key from environment variables
- ! Add the code version as an env var that is passed to the Lambda function (personal favorite)
- Pass version options to lambda.Function
- update description

```js
code: aws_lambda.Code.fromEcrImage(
          aws_ecr.Repository.fromRepositoryName(
            this,
            'id',
            'ecrRepositoryName',
          ),
          {
            tag: aws_ssm.StringParameter.valueForStringParameter(
              this, 
              'parameterName'
            )
          }
        )
```

https://www.define.run/posts/cdk-not-updating-lambda/

- S3 file key
```js
const fn = new lambda.Function(this, 'MyFunction', {
  runtime: lambda.Runtime.NODEJS_14_X,
  handler: 'handler.hello',
  code: lambda.Code.fromBucket(bucket, process.env.RELEASE_FILE)
})
```
```sh
RELEASE_FILE="my-function/3badf1b7.zip" cdk diff --all
```
- environment when code changes like git commit SHA
```js
const fn = new lambda.Function(this, 'MyFunction', {
  runtime: lambda.Runtime.NODEJS_14_X,
  handler: 'handler.hello',
  code: lambda.Code.fromBucket(bucket, "my-function/latest.zip")
  environment: {
    GIT_VERSION: process.env.RELEASE_VERSION
  }
})
```
```sh
RELEASE_VERSION="3badf1b7" cdk diff --all
```
- currentVersion
```js
const fn = new lambda.Function(this, 'MyFunction', {
  runtime: lambda.Runtime.NODEJS_14_X,
  handler: 'handler.hello',
  code: lambda.Code.fromBucket(bucket, "my-function/latest.zip")
  currentVersionOptions: {
    codeSha256: process.env.RELEASE_VERSION
  }
})

fn.currentVersion
```
```sh
RELEASE_VERSION="3badf1b7" cdk diff --all
```

short git commit
```sh
export BITBUCKET_COMMIT_SHORT=$(echo $BITBUCKET_COMMIT | cut -c1-7)
export BITBUCKET_COMMIT_SHORT="${BITBUCKET_COMMIT::7}"
export BITBUCKET_COMMIT_SHORT=$(git log --pretty=format:'%h' -n 1)
```

- update description
```js
        const func = new lambda.Function(this, 'lambdaName', {
            // whatever properties you need...
            description: `Generated on: ${new Date().toISOString()}`,
        });

        const version = func.addVersion(new Date().toISOString());

        const alias = new lambda.Alias(this, 'lambdaName-alias', {
            aliasName: 'live',
            version: version,
        });

        new codedeploy.LambdaDeploymentGroup(this, 'lambdaName-deployment', {
            alias: alias,
            deploymentConfig: codedeploy.LambdaDeploymentConfig.LINEAR_10PERCENT_EVERY_1MINUTE,
        });
```

https://www.tecracer.com/blog/2021/04/cdk-lambda-deployment-takes-about-a-minute-how-about-sub-second-function-code-deployment.html
