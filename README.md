# Building a Secure File Upload Solution: Amazon Quick Suite custom action connectors to upload text files to Google Drive using OpenAPI specifications

This solution addresses common challenges organizations face when managing file operations across cloud storage systems, such as maintaining security compliance, managing user permissions, and reducing the technical barriers for users. By leveraging the natural language understanding capabilities and custom connectors available in Amazon Quick Suite, organizations can transform Google Drive operations into simple, conversation-based interactions while supporting proper authentication and access controls. The solution demonstrates the power of combining agentic AI capabilities of Amazon Quick Suite with enterprise storage systems to create a more efficient and user-friendly file management experience. 

This solution demonstrates how Amazon Quick Suite OpenAPI custom connector can be used to upload a text file to shared drive in Google Drive.

## What You Will Learn

By following this tutorial, you will gain hands-on experience with:

- Creating an OpenAPI custom connector in Amazon Quick Suite
- Setting up a Google Drive data source with customized configuration and domain-wide delegation
- Configuring Google Workspace service accounts with appropriate API scopes and authentication
- Building AWS Lambda functions for file upload processing with permission validation
- Creating Amazon API Gateway endpoints with Cognito authorization and OpenAPI specifications
- Implementing Amazon Cognito user pools with Google federated identity integration
- Managing shared drives in Google Drive with proper user and service account permissions
- Securely storing Google service account credentials using AWS Secrets Manager
- Working with OpenAPI schemas for both API Gateway and Amazon Quick Suite actions using OpenAPI custom connector
- Implementing multi-layer security with role-based access control and permission validation
- Managing AWS IAM Identity Center users and groups for enterprise authentication

## Architecture Overview

![Architecture](./static/images/architecture.png)

The following is a summary of the functionality of the architecture:

* The UI for the chatbot is built using a Amazon Quick Suite.
* The user authentication and authorization are handled by AWS IAM Identity Center.
* Relevant actions are identified based on natural language queries from the users using actions defined using Amazon Quick Suite custom connectors. Amazon Quick Suite uses the configured third-party OpenAPI specifications to dynamically determine which API operations to perform to fulfill an end user request. Additionally, the API calls are authorized using Cognito authorizer which uses Google federated identity for authorization
* The APIs are implemented using Amazon API Gateway and AWS Lambda functions.
* The Lambda Function has the logic to check if the authorized user has the necessary permissions to upload a file to the folder mentioned in the query and calls the Google service by leveraging the service account credentials stored in AWS Secrets Manager to upload the file to Google Drive.

# Quick Start
**Note**: This solution requires proper AWS service configuration and Google Workspace setup. Ensure all prerequisites are met before deployment.

## Prerequisites

* [Create an AWS account](https://portal.aws.amazon.com/gp/aws/developer/registration/index.html) if you do not already have one.
* The Amazon Quick Suite administrator must have permissions to make the necessary AWS service calls and manage AWS resources mentioned in this post. 
* You must enable [AWS IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/get-set-up-for-idc.html).
* Amazon Quick Suite Enterprise subscription. This is required to configure and setup actions. For pricing information, visit the [Amazon Quick Suite pricing page](https://aws.amazon.com/quicksuite/pricing/), where Enterprise subscription starts at $40 per user per month.
* **Python 3.8 or higher** installed on your local machine for Lambda function development. Download from [python.org](https://www.python.org/downloads/) or install via package manager:
  - **macOS**: `brew install python`
  - **Windows**: Download installer from python.org
  - Verify installation by running the following commands.
  - `python3 --version`
  - `pip3 --version`

## Setting up Google Workspace Configuration:

Before we can integrate the Google Drive functionality into our Amazon Quick Suite solution, we first need to set up the necessary configurations within the Google Workspace environment. This setup process will involve creating a service account, enabling the required APIs, and configuring the appropriate permissions and access controls.

1. Log in to the [Google API console](https://console.cloud.google.com/welcome) as an admin user.

   ![Google API Console](./static/images/google-api-console-login.png)

2. Click the button to the left of the search box and click on New Project
  
   ![New Project](./static/images/google-project-creation-1.png)

3. Provide the Project name and choose the organization

   ![Project Name](./static/images/google-project-creation-2.png)

4. Once the project is created, from the left side navigation menu search for APIs and Services and click on Enabled APIs and services.

   ![Enable APIs](./static/images/google-enable-apis-1.png)

5. Click on the button + Enable APIs and services .

   ![Add APIs](./static/images/google-enable-apis-2.png)

6. Scroll to find Google Workspace and enable Google Drive API and Admin SDK APIs

   ![Google Drive API](./static/images/google-drive-api.png)

   ![Admin SDK API](./static/images/google-admin-sdk-api.png)

7. The next step is to create Service Account. From the left navigation menu, search for IAM & Admin and Click on Service Accounts.

   ![Service Account Creation](./static/images/google-service-account-creation-1.png)

8. Click on + Create Service account.

   ![New Service Account](./static/images/google-service-account-creation-2.png)

9. Enter the service account name, service account ID, and description, and choose Done. Make note of the service account email, this will be used to share the folders in Google Drive to the service account, this is needed because the files are uploaded to the folder as a service account.

   ![Create Service Account](./static/images/google-service-account-creation-3.png)

10. Click on the service account email, Click on Keys tab, and click on Add key and click on Create new key. Make a note of this private key as we are going to use it to create a secret in the secret manager in the next steps.

   ![Private Key Creation](./static/images/google-private-key-creation.png)

11. The next step is to do Domain wide delegations, login to the admin console by clicking on [admin.google.com](http://admin.google.com/), provide the admin email address with which you setup the Google Workspace account, search for security from the left side menu and search for Access and data control and click on API controls. Click on Manage Domain Wide Delegation and click on Add new.

   ![Domain Wide Delegation1](./static/images/google-domain-wide-delegation-1.png)

12. From the private key created on the service account, find the Client ID and paste it in the Client ID field and Add the following comma delimited API scopes to OAuth scopes field.

   ![Domain Wide Delegation Clientid](./static/images/google-clientid-privatekey.png)

   ![Domain Wide Delegation2](./static/images/google-domain-wide-delegation-2.png)

Add the following comma delimited API scopes and click on Authorize

```
https://www.googleapis.com/auth/drive.readonly,
https://www.googleapis.com/auth/drive.metadata.readonly,
https://www.googleapis.com/auth/admin.directory.group.readonly,
https://www.googleapis.com/auth/admin.directory.user.readonly,
https://www.googleapis.com/auth/cloud-platform
```

   ![Domain Wide Delegation Oauth scopes](./static/images/google-domain-wide-delegation-3.png)

## 2. User Creation in Google Workspace:

With the Google Workspace configuration completed, the next step is to create the test user accounts that will be used to demonstrate the file upload capabilities of our solution. Having these test users set up in the Google Workspace will allow us to validate the end-to-end functionality of the integration.

1. In the admin console from directory choose Users and click on Add new user
  
  ![Add new user](./static/images/google-user-creation-workspace-1.png)

2. Add two users test user1 as shown below and repeat the same process for test user2:

   ![User creation](./static/images/google-user-creation-workspace-2.png)

These two users will be used to test the access control/permissions to upload file to shared drive in Google Drive.

## 3. Create a shared drive folder in Google Drive:

Login to Google Drive by signing in as test user1 and create a shared drive and keep a note of the shared drive id which can be found from the URL. 

   ![Shared Drive Creation](./static/images/google-shared-drive-creation.png)

For the users to successfully upload the file to this shared drive, this drive should be shared with the Service account email you made note of earlier with Manager permission and change the logged in user permission to Content manager.

   ![Manage members shared drive](./static/images/google-manage-member-shared-drive.png)

The next step is to configure users in AWS, open your AWS management console and proceed with the next steps.

## 4. Configure users and permissions on AWS

With the Google Workspace configuration completed, the next step is to create the test user accounts that will be used to demonstrate the file upload capabilities of our solution. Having these test users set up in the Google Workspace will allow us to validate the end-to-end functionality of the integration.

### Configuring Users:

Create 2 new users within IAM Identity Center matching the Google Drive user details.
1. Go to IAM Identity Center by searching it on the search bar in AWS Management Console.
2. Add test user1 as shown below.

   ![test user1 new user](./static/images/google-user1-idc-creation.png)

Choose "Next", "Next" on subsequent steps and then click "Add User".

Follow these steps for creating test user2.

### Create a group with the above two users

Create a group within IAM Identity Center with the above two users.

![Identity Center group](./static/images/google-idc-group.png)


## 5. Create a secret for Google Service Account Credentials in Secrets Manager:

To facilitate the integration between AWS and Google Drive, store the service account credentials that will be used by the Lambda function to interact with the Google Drive API in [AWS Secrets Manager](https://aws.amazon.com/secrets-manager/).

1. The next step is to create a secret for service account credentials  in Secrets Manager. Go to Secrets Manager and create a new secret by selecting Other type of secret and in Plaintext copy paste the JSON private key generated for the service account in Google Workspace and create a secret. 

   ![Secret for service account creds](./static/images/google-serviceacc-creds-secret.jpg)

2. Once the secret is created successfully, make a note of the secret ARN, we are going to use this in some of our next steps.

   ![Secret ARN](./static/images/google-secret-servacc-creds-arn.png)

## 6. Create Quick Suite account:

With the necessary configurations in place for both Google Workspace and AWS, the next step is to create the Amazon Quick Suite account that will provide the user interface for the file upload solution.

1. From the management console, search for Amazon Quick Suite and click on  the button "Sign up for Amazon Quick Suite".

   ![Sign up for Amazon Quick Suite](./static/images/google-amazonquicksuitesignup.png)

2. Provide a name for the Quick Suite account and email for account notifications and select Authentication method as IAM Identity Center. In the Admin Pro group search for the group you created in IAM Identity center with the two test users added.

   ![Amazon Quick Suite account creation 1](./static/images/google-amazonquicksuiteacccreation-1.png)

3. Select AWS-managed key for Encryption and Click on Create account.

   ![Amazon Quick Suite account creation 2](./static/images/google-amazonquicksuiteacccreation-2.png)

4. Account successful creation page should look something like below.

   ![Amazon Quick Suite account](./static/images/google-amazonquicksuiteacc.png)

## 7. Configure Cognito, Lambda and API Gateway:

The next step is to configure Amazon Cognito for user authentication, set up the AWS Lambda function that will handle the file upload logic, and integrate the API Gateway to provide the necessary API endpoints.

### Configuring Cognito:

The first step is to set up the Amazon Cognito user pool and associated app client. This will serve as the authentication mechanism for the solution, ensuring that only authorized users can access and interact with the file upload capabilities.

1. Create a user pool in Cognito as shown below

   ![Cognito userpool creation](./static/images/google-cognito-user-pool.jpg)

2. Configure an App client in the userpool as show below

   ![Configure AppClient](./static/images/google-app-client.png)

3. Go to Branding, Click on Domains and edit the Cognito domain Branding version and select Hosted UI (classic) and Save changes. Make note of the Cognito domain, you will use this to configure the Authorized redirect URIs in Google Workspace in the next steps.

   ![Branding Domain](./static/images/google-cognito-domain.png)

4. The next step is to create OAuth Credentials in Google Workspace and configure Authorized Redirect URIs. For this you need to complete OAuth consent screen by going back to the [Google API console](https://console.cloud.google.com/welcome)  and choosing OAuth consent screen from APIs and Services. Follow these instructions to configure [OAuth consent screen](https://developers.google.com/apps-script/guides/cloud-platform-projects#completing_the_oauth_consent_screen). Now let us create the OAuth credentials. Go back to APIs and Services and search for Credentials. Add a new credential for OAuth client ID.

   ![Oauth credentials](./static/images/google-oauth-creds1.png)

5. Select application type as Web application. Provide a name and add Authorized Redirect URIs as the Cognito domain you made a note of previously and append oauth2/idpresponse. Once the credential is created successfully, make note of the Client ID and Client secret, we are going to use them in the next step where we configure Google as an Identity Provider in cognito.

   ![Oauth type and creation](./static/images/google-oauth-creds2.png)

6. On AWS Console for Cognito, search for Social and external providers and configure Identity provider as Google, Copy paste the Client ID and Client secret you made note of earlier and Authorized scopes as profile email openid, make sure these scopes are separated with spaces. Under attributes, map email, name and username to the Google attributes.

   ![Google Identity Provider](./static/images/google-identity-provider.png)

   ![Google Identity Provider Attributes](./static/images/google-identity-provider-user-attributes.png)

7. Come back to the App client, choose Login Pages tab and click on Edit Login Page, provide the Allowed callback URLs as `https://<your-region>.quicksight.aws.amazon.com/sn/oauthcallback`. Under Identity provider choose Google and OAuth 2.0 grant types as “Authorization code grant” and from OpenID connect scopes choose Email, OpenID and Profile.

   ![Edit cognito Login Page](./static/images/google-cognito-login-page.png)

### Configure Lambda Function:

AWS Lambda function, will contain the core logic for validating user permissions, interacting with the Google Drive API, and ultimately uploading the files to the designated folder.

1. On your local, open Code Editor such as VS Code and create a folder with name "lambda_function". Make this folder as your current working directory.

2. Create a new text file with name as 'requirements.txt' which has the details of the dependencies necessary for the lambda funcion that can be referred from `requirements.txt`.

3. Run the command `pip3 install -r requirements.txt -t .`
4. Verify if the dependencies are installed by running the following command
`ls -la requirements.txt`.
5. Create a new python file named “lambda_function.py” to add the code for the lambda function that can be referred from `lambda_function.py`

   This Lambda function has the logic to get the service account credentials from the secrets manager you configured as part of the previous steps and check if the user trying to upload the file to a particular folder has access to the folder and then allow them to perform the upload action. Once, the permissions are validated the function makes calls to the Google Drive service to upload a file with particular file name and content in the folder id mentioned.

6. Zip your folder with the dependency files and the Lambda function using the following command.

`zip -r lambda-deployment-package.zip . -x "*.git*" "README.md"`

7. On the AWS Management console, Go to Lambda functions, create a new function.

   ![Lambda function creation1](./static/images/google-lambda-function-creation1.png)

8. On the Function overview page, click on Upload form button and click on .zip file and choose the zip folder you just created. 

   ![Lambda function creation2](./static/images/google-lambda-function-creation2.png)

### Configure Environment variables for the function:

1. Create Environment variables as mentioned below:

Please make sure to fill in the below placeholders with the following details in the Lambda function.

   Key - COGNITO_USER_POOL_ID 
   Value - `<your-cognito-userpool-id>` - user pool id from Cognito


   Key - REGION_NAME 
   Value - `<your-region>` - your AWS region like ‘us-east-1’ 


   Key - SECRET_NAME
   Value-  `<your-serviceaccount-credentials-secret arn>` - ARN of the secret for google service account credentials stored in Secrets Manager

   ![Lambda function Environment variables](./static/images/google-lambda-env-var.png)


### Provide necessary permissions to lambda function to access Secrets Manager and Cognito:

1. From the Permissions tab, click on the Lambda execution role and Add permissions for the lambda function to read Cognito user details and read  secrets from the secrets manager.

2. Click on the customer managed policy that starts as AWSLambdaBasicExecutionRole.
   ![Lambda function execution role](./static/images/google-lambda-executionroleupdate1.png)

3. Click on Edit and Choose JSON option for editing the policy.

   ![Lambda function execution role update](./static/images/google-lambda-executionroleupdate2.png)

4. Add the below two statements to the policy. 

```
{
   "Effect": "Allow",
   "Action": [
         "secretsmanager:GetSecretValue"
   ],
   "Resource": "<your-serviceaccount-credentials-secret arn>"
},
{
   "Effect": "Allow",
   "Action": [
         "cognito-idp:AdminGetUser"
   ],
   "Resource": "<your-cognito-userpool-arn>"
}

```
Make sure to fill in the below placeholders with the following details.

`<your-serviceaccount-credentials-secret arn>` - ARN of the secret for google service account credentials stored in Secrets Manager
`<your-cognito-userpool-arn>` - ARN of Cognito user pool


5. Once you make these changes the entire policy should look something like this. Click on Next and Cick on Save changes.

```
{
	"Version": "2012-10-17",
	"Statement": [
		{
			"Effect": "Allow",
			"Action": "logs:CreateLogGroup",
			"Resource": "arn:aws:logs:<your-region>:<your-aws-account-id>:*"
		},
		{
			"Effect": "Allow",
			"Action": [
				"logs:CreateLogStream",
				"logs:PutLogEvents"
			],
			"Resource": [
				"arn:aws:logs:<your-region>:<your-aws-account-id>:log-group:/aws/lambda/<your-lambda-function-name>:*"
			]
		},
		{
         "Effect": "Allow",
         "Action": [
            "secretsmanager:GetSecretValue"
         ],
         "Resource": "<your-serviceaccount-credentials-secret arn>"
      },
      {
         "Effect": "Allow",
         "Action": [
            "cognito-idp:AdminGetUser"
         ],
         "Resource": "<your-cognito-userpool-arn>"
      }
	]
}
```
6. On the Lambda function, go back to the Code tab and Click on Deploy.

7. Capture the Lambda function ARN from the Function Overview, we are going to use this in configuring the API Gateway in the next steps.

![Lambda function arn](./static/images/google-lambda-arn.png)

### Configure API Gateway:

This step will involve defining the API resource, configuring the appropriate request and response models, and integrating the Lambda function as the backend logic.

1. Go to API Gateway console. Click "Create API" and choose "REST API" and Choose "Import from OpenAPI" . Paste the OpenAPI schema for the API that can be referred from `api-gateway-spec.yaml`

(replace `{region}` and `{your-lambda-arn}` with your values) 

Click "Import".

2.  After importing: Go to the /upload POST method, Verify the Lambda function integration as shown in the screenshot below.

![Lambda function integration with API Gateway](./static/images/google-apigateway-lambda-integration.png)

3. The next step is to deploy the API Click "Actions" > "Deploy API"

4. Create a new stage (e.g., "Prod").

5. Let us now add Cognito Authorizer, Go to Authorizers from the left side menu and click on Create authorizer. Provide Authorizer name, choose Authorizer type as Cognito, search for the Cognito user pool and mention Authorization in Token source.

   ![Cognito authorizer](./static/images/google-cognito-authorizer.png)

6. Go back to your API, click on the POST method execution and click on Edit button under Method request.

   ![Edit method request](./static/images/google-authorizer-edit-method-request1.png)

7. Under Authorization, choose Cognito Authorizer you created and define the Authorization scopes as openid, email, profile, aws.cognito.signin.user.admin and save.

   ![authorization scopes](./static/images/google-authorizer-edit-method-request2.png)

### Provide necessary permissions to API Gateway to invoke Lambda function:

8. To allow API Gateway to invoke lambda function, we will have to create a resource based policy. Go back to the lambda function. From Permissions tab under configuration, go to Resource-based policy statements and add a policy to allow API gateway to invoke this lambda function. Provide the API Gateway Source ARN for the POST resource as shown below.

   ![Permissions to invoke Lambda](./static/images/google-lambda-resource-based-policy.png)

9. Now, go back to the Code tab and Click on Deploy.

## 8. Create OpenAPI Custom connector action in Amazon Quick Suite:

The next step is to configure the action using custom connector in Amazon Quick Suite. This custom connector will serve as the bridge between the end-user's conversational inputs and the underlying AWS and Google Drive services configured throughout this process.

1. Search for Quick Suite in the AWS management console.

2. On the Quick Suite landing page, you will see a banner on the top, Click the button "Quick Suite Sign in"

  ![Quick Suite Sign in](./static/images/google-quicksuite-sign-in.png)  

2. On the authentication page, login as test user1

   ![Quick suite acc testuser1 login](./static/images/google-qs-acc-login.png)   

3. Once logged in, Click on Integration from the left navigation menu.

  ![Quick suite acc integration](./static/images/google-qs-acc-integrations.png)   

4. Click on Actions tab and choose OpenAPI Specification.

   ![Quick suite OpenAPI action](./static/images/google-qs-openapi-action.png) 

5. Click on Import schema button and upload the `openapischema.json` file. Make sure to replace the placeholders with exact values in the file before uploading.

   ![Quick suite OpenAPI schema json](./static/images/google-qs-openapi-schema.png) 

6. Click on Next button.

7. Provide the integration name and description for the connector.

   ![Quick suite integration 1](./static/images/google-qs-integration1.png) 

8. Leave Connection type as Public network and Authentication method as "User authentication".

9. Provide the Base URL as API Gateway Endpoint. Make sure to include the stage name as well at the end.

10. Client ID as Cognito App client Client ID and Client secret as Cognito App client Client Secret.

11. Token URL as `<your-cognito-domain>/oauth2/token`

12. Authorization URL `<your-cognito-domain>/oauth2/authorize`

13. Redirect URL as `https://<your-region>.quicksight.aws.amazon.com/sn/oauthcallback`

   ![Quick suite integration 2](./static/images/google-qs-integration2.png) 

14. Click on Next and Click on Create and continue.

   ![Quick suite integration 3](./static/images/google-qs-integration3.png) 

15. Under Share integration, search and select the group you created earlier in IAM Identity center which has the two test users and Click on Share and Click on Next button.

   ![Quick suite integration 4](./static/images/google-qs-integration4.png) 

## 9. Create a chat agent:

To test the functionality we can choose My Assisant, the default chat agent and add the action integration created as part of the previous steps. 

   ![My assistant 1](./static/images/google-myassistant1.png) 

   ![My assistant 2](./static/images/google-myassistant2.png) 

   ![My assistant 3](./static/images/google-myassistant3.png) 

   ![My assistant 4](./static/images/google-myassistant4.png) 

However, Amazon Quick Suite also provides the capability to create custom agents and share with the agent with a user or group. 

1.  Click on Chat agents from the left navigation menu and click on create chat agent

   ![Quick suite chat agent](./static/images/google-qs-chatagent1.png) 

2. Provide name, agent identity and Persona Instructions for the chat agent.

   ![Quick suite chat agent details](./static/images/google-qs-chatagent2.png) 

3. Under actions, click on Link actions.

   ![Quick suite chat agent details](./static/images/google-qs-chatagent3.png) 

4. Choose the action connector created as part of the previous step.

   ![Quick suite chat agent details](./static/images/google-qs-chatagent4.png) 

5. Click on Launch chat agent.

  ![Quick suite chat agent details](./static/images/google-qs-chatagent5.png) 

6. Once, the chat agent is launched successfully, the next step is to share the chat agent with test user2

  ![Quick suite chat agent details](./static/images/google-qs-chatagent6.png) 

7. Share the chat agent with test user2 with Viewer permissions.

  ![Quick suite chat agent details](./static/images/google-qs-chatagent7.png) 

## Clean up:

If you decide that you no longer require the resources deployed as part of this solution, and you wish to avoid incurring ongoing costs associated with those resources, you can follow the steps outlined below to thoroughly clean up and delete the relevant components. 
1. Downgrade your IAM Identity Center user subscription. 
2. Delete any Amazon Quick Suite related resources, including your Amazon Quick Suite account.
3. Delete the secrets created for this application from AWS Secrets Manager 
4. Delete the AWS Lambda function. 
5. Delete the API deployed in Amazon API Gateway.
6. Delete the user pool in Amazon Cognito and any other configuration made.


