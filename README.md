# GitHub Actions to AWS EC2 – Automated CI/CD Deployment Using OIDC and SSM

## 1. Project Overview

### Project Name
**Automated Hello World Website Deployment Using GitHub Actions, AWS OIDC, Systems Manager, EC2, and Nginx**

### Project Objective

The objective of this project is to automate the deployment of a static HTML website from a GitHub repository to an AWS EC2 instance.

Whenever a developer changes the application code and pushes it to the `main` branch:

1. GitHub receives the updated code.
2. GitHub Actions automatically starts the CI/CD workflow.
3. GitHub authenticates with AWS using OpenID Connect (OIDC).
4. AWS verifies the identity and allows GitHub to assume an IAM role.
5. The IAM role authorizes the required Systems Manager operations.
6. GitHub Actions sends a deployment command through AWS Systems Manager.
7. The EC2 instance downloads the latest HTML file.
8. Nginx serves the updated website.
9. The developer can access the updated website through the EC2 public IP address.

**Main goal:** No need to manually connect to EC2 and update the website every time the application code changes.

---

## 2. Project Architecture – Flowchart

```mermaid
flowchart TD
    A["Developer"] --> B["Update index.html"]
    B --> C["Push Code to GitHub"]
    C --> D["GitHub Repository"]
    D --> E["GitHub Actions Workflow"]
    E --> F["Request OIDC Token"]
    F --> G["AWS IAM OIDC Provider"]
    G --> H["Verify Trust Policy"]
    H --> I["Assume GitHubActionsDeployRole"]
    I --> J["Temporary AWS Credentials"]
    J --> K["Send SSM Deployment Command"]
    K --> L["AWS Systems Manager"]
    L --> M["EC2 Instance"]
    M --> N["Download Latest index.html"]
    N --> O["Copy File to Nginx Web Directory"]
    O --> P["Restart Nginx"]
    P --> Q["Website Updated"]
    Q --> R["Access Through Browser"]
```

### Simple explanation of the flow

| Component | Responsibility |
|---|---|
| Developer | Updates application code |
| GitHub | Stores application source code |
| GitHub Actions | Automatically runs the deployment workflow |
| OIDC | Provides identity-based authentication |
| IAM OIDC Provider | Establishes trust with GitHub's identity provider |
| IAM Role | Provides temporary AWS permissions |
| SSM | Sends commands to the EC2 instance |
| EC2 | Hosts the application |
| Nginx | Serves the website |
| Browser | Displays the deployed application |

---

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Git | Version control |
| GitHub | Source code repository |
| GitHub Actions | CI/CD automation |
| AWS IAM | Identity and access management |
| OpenID Connect | Secure identity federation |
| AWS Systems Manager | Remote command execution |
| AWS EC2 | Virtual server |
| Amazon Linux | Server operating system |
| Nginx | Web server |
| HTML | Application content |
| AWS CLI | Interacting with AWS services from commands |

---

## 4. Understanding the Three Authentication Approaches

Before starting the practical configuration, understand the authentication methods.

### Method 1: AWS Access Keys

AWS IAM users can have an Access Key ID and Secret Access Key.

GitHub Actions can use these credentials to authenticate with AWS.

**Disadvantages:**
- Long-term credentials need secure storage.
- Keys may be exposed accidentally.
- Keys need rotation.
- More credential-management responsibility.

### Method 2: GitHub OIDC Authentication

OIDC stands for OpenID Connect.

It allows GitHub Actions to prove its identity to AWS without storing permanent AWS access keys in GitHub.

How it works:

1. GitHub Actions requests an OIDC token.
2. AWS receives the token.
3. AWS validates the identity and token claims.
4. AWS checks the IAM role trust policy.
5. If the conditions match, AWS provides temporary credentials.

**Advantages:**
- No permanent AWS access keys in GitHub.
- Temporary credentials.
- Identity-based access.
- Trust can be restricted to a particular repository and branch.

### Method 3: IAM User-Based Authentication

An IAM user can have access keys and permissions to access AWS resources.

This is another possible approach, but it involves managing long-term credentials.

### Authentication Used in This Project

**We use GitHub OIDC authentication.**

GitHub Actions obtains temporary AWS credentials by assuming the `GitHubActionsDeployRole`.

---

## 5. Step-by-Step Practical Configuration

## Step 1: Create the GitHub Repository

### Why do we need GitHub?

GitHub stores the application source code and tracks changes made by developers.

Whenever the developer pushes code to the repository, GitHub Actions can automatically trigger the deployment workflow.

### Repository structure

```text
hello-world-cicd/
│
├── index.html
│
└── .github/
    └── workflows/
        └── deploy.yml
```

### File explanation

**index.html**

This file contains the website's HTML code.

Example:

```html
<!DOCTYPE html>
<html>
<head>
    <title>My CI/CD Project</title>
</head>
<body>
    <h1>Hello World!</h1>
    <h2>Welcome to my website</h2>
    <p>Successfully deployed using CI/CD.</p>
</body>
</html>
```

**deploy.yml**

This file contains the GitHub Actions workflow instructions.

It defines:
- When the pipeline should run.
- How GitHub authenticates with AWS.
- Which AWS role to assume.
- How to send deployment commands.
- How to verify deployment success.

---

## Step 2: Create the AWS EC2 Instance

### What is EC2?

EC2 stands for Elastic Compute Cloud.

It is an AWS service that provides virtual servers in the cloud.

We use EC2 to host our Hello World website.

### Configuration

The project uses an Amazon Linux EC2 instance.

Important settings:

| Configuration | Purpose |
|---|---|
| AMI | Operating system image |
| Instance type | Defines compute capacity |
| Key pair | Allows SSH-based access |
| VPC | Provides network connectivity |
| Security group | Controls inbound and outbound traffic |
| Storage | Provides disk space |
| IAM instance profile | Gives the EC2 instance AWS permissions |

### Security group configuration

We need HTTP access so users can open the website in their browsers.

| Type | Port | Purpose |
|---|---:|---|
| SSH | 22 | Remote server administration |
| HTTP | 80 | Website access |

For SSH, restrict access to trusted source IP addresses rather than opening it to everyone.

For HTTP, public access may be allowed when the website is intended to be publicly accessible.

### Why do we need EC2?

EC2 provides the server where:
- The application file is stored.
- Nginx is installed.
- Nginx serves the HTML website.
- The deployed application runs.

---

## Step 3: Install and Configure Nginx

### What is Nginx?

Nginx is a web server.

It receives HTTP requests from browsers and returns website content.

### Why do we need Nginx?

Our EC2 instance stores the HTML file, but we need a web server to deliver that file to visitors.

Nginx performs that function.

### Install Nginx

Connect to the EC2 instance and execute:

```bash
sudo dnf install nginx -y
```

### Start Nginx

```bash
sudo systemctl start nginx
```

### Enable Nginx at boot

```bash
sudo systemctl enable nginx
```

### Check Nginx status

```bash
sudo systemctl status nginx
```

Expected status:

```text
active (running)
```

### Test locally

```bash
curl http://localhost/
```

### Nginx document root

For this project, the website directory is:

```text
/usr/share/nginx/html/
```

The main application file is:

```text
/usr/share/nginx/html/index.html
```

When someone accesses the EC2 public IP through a browser, Nginx serves this file.

---

## Step 4: Configure the EC2 IAM Role

### What is an IAM role?

An IAM role is an AWS identity that provides permissions to perform specific AWS operations.

In this project, we need an IAM role attached to EC2 so that the EC2 instance can communicate with AWS Systems Manager.

### Role name

```text
EC2-SSM-Role
```

### Why do we create this role?

AWS Systems Manager needs a secure way to communicate with the EC2 instance.

The EC2 instance needs the required IAM permissions to register with Systems Manager and receive commands.

Instead of storing AWS access keys on the EC2 instance, we attach an IAM role.

### Required policy

```text
AmazonSSMManagedInstanceCore
```

This is an AWS-managed policy.

It provides the core permissions required for Systems Manager functionality on the instance.

### Configuration

1. Open AWS IAM.
2. Select Roles.
3. Create a new role.
4. Select AWS service as the trusted entity.
5. Select EC2 as the use case.
6. Attach `AmazonSSMManagedInstanceCore`.
7. Give the role the name `EC2-SSM-Role`.
8. Create the role.
9. Open the EC2 instance.
10. Select Actions → Security → Modify IAM role.
11. Attach `EC2-SSM-Role`.

### Verify the connection

Open:

```text
AWS Systems Manager
    → Fleet Manager
    → Managed nodes
```

The EC2 instance should show:

```text
Online
```

### Important distinction

The EC2 IAM role and GitHub IAM role are two different roles.

- EC2 IAM role: Allows EC2 to communicate with Systems Manager.
- GitHub IAM role: Allows GitHub Actions to send deployment commands to AWS.

---

## Step 5: Configure the GitHub OIDC Identity Provider

### What is OIDC?

OIDC stands for OpenID Connect.

It is an identity authentication protocol built on OAuth 2.0.

It allows GitHub Actions to prove its identity to AWS without storing permanent AWS credentials.

### Why do we need an OIDC provider?

AWS needs to trust GitHub as an external identity provider.

We configure the GitHub OIDC provider in AWS IAM.

### Provider configuration

| Setting | Value |
|---|---|
| Provider type | OpenID Connect |
| Provider URL | https://token.actions.githubusercontent.com |
| Audience | sts.amazonaws.com |

### Practical steps

1. Open AWS IAM.
2. Select Identity providers.
3. Click Add provider.
4. Select OpenID Connect.
5. Enter the GitHub provider URL.
6. Add the audience `sts.amazonaws.com`.
7. Create the provider.

### What happens after configuration?

AWS now has an identity provider entry that can be referenced by an IAM role trust policy.

This does not automatically give GitHub access to AWS. We still need to create a role and define its trust conditions.

---

## Step 6: Create the GitHub IAM Role

### Role name

```text
GitHubActionsDeployRole
```

### Why do we need this role?

GitHub Actions needs permission to interact with AWS.

We create a separate IAM role for GitHub Actions.

When GitHub Actions successfully authenticates through OIDC, it assumes this role and receives temporary AWS credentials.

### Create the role

1. Open AWS IAM.
2. Select Roles.
3. Click Create role.
4. Select Web identity as the trusted entity.
5. Select the GitHub OIDC provider.
6. Select the audience `sts.amazonaws.com`.
7. Continue through the role creation process.
8. Name the role `GitHubActionsDeployRole`.
9. Create the role.

### Important concepts

A role has two important configurations:

1. Trust policy.
2. Permission policy.

They serve different purposes.

---

## Step 7: Configure the Trust Policy

### What is a trust policy?

A trust policy defines:

**WHO is allowed to assume an IAM role?**

In our project, GitHub Actions is the trusted identity.

We restrict the role so that only the intended GitHub repository and branch can assume it.

### Trust policy example

Replace the placeholders with the actual values from your AWS account and GitHub OIDC configuration.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::<ACCOUNT_ID>:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "<EXACT_GITHUB_SUBJECT_CLAIM>"
        }
      }
    }
  ]
}
```

### Explanation

| Element | Meaning |
|---|---|
| Version | IAM policy language version |
| Principal | Trusted identity provider |
| Federated | Specifies the OIDC provider |
| Action | Allows role assumption using a web identity token |
| Condition | Defines the required token claims |
| aud | Token audience |
| sub | Repository and branch identity |

### Why is the subject condition important?

Without suitable conditions, the trust relationship could allow more GitHub identities than intended.

The subject condition restricts which repository and branch can assume the role.

**Important:** The exact subject claim must match the token format issued by your GitHub workflow. Do not blindly replace it with a standard example.

---

## Step 8: Configure the Permission Policy

### What is a permission policy?

A permission policy defines:

**WHAT ACTIONS can this IAM role perform?**

The trust policy determines who can assume the role.

The permission policy determines what the role can do after it is assumed.

### Policy name

```text
GitHubSSMDeployPolicy
```

### Why do we need this policy?

GitHub Actions needs to send a deployment command to the EC2 instance using Systems Manager.

It also needs to retrieve the result of that command.

Therefore, we grant the required SSM permissions.

### Example permission policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowSendSSMCommandToMyEC2",
      "Effect": "Allow",
      "Action": "ssm:SendCommand",
      "Resource": [
        "arn:aws:ssm:<REGION>::document/AWS-RunShellScript",
        "arn:aws:ec2:<REGION>:<ACCOUNT_ID>:instance/<INSTANCE_ID>"
      ]
    },
    {
      "Sid": "AllowReadSSMCommandResults",
      "Effect": "Allow",
      "Action": "ssm:GetCommandInvocation",
      "Resource": "*"
    }
  ]
}
```

### Explanation of permissions

**1. ssm:SendCommand**

Allows GitHub Actions to send commands through AWS Systems Manager.

Example:
- Install Nginx.
- Download HTML.
- Copy the HTML file.
- Restart Nginx.

**2. ssm:GetCommandInvocation**

Allows GitHub Actions to check the result of the SSM command.

It can retrieve:
- Command status.
- Standard output.
- Error output.

**3. AWS-RunShellScript**

This is an AWS Systems Manager document.

It allows commands to be executed on supported managed EC2 instances.

### Important security point

The example policy restricts command execution to a specific EC2 instance and the required SSM document.

Use the actual current instance ID and region. Keep permissions as narrow as practical.

---

## Step 9: Configure GitHub Repository Variables

### Why do we need repository variables?

The workflow needs to know which AWS role, region, and EC2 instance to use.

Instead of hardcoding these values throughout the workflow, we store them as GitHub repository variables.

### Navigate to

```text
GitHub Repository
    → Settings
    → Secrets and variables
    → Actions
    → Variables
```

### Required variables

| Variable | Example value |
|---|---|
| AWS_ROLE_ARN | arn:aws:iam::<ACCOUNT_ID>:role/GitHubActionsDeployRole |
| AWS_REGION | ap-south-1 |
| EC2_INSTANCE_ID | <CURRENT_EC2_INSTANCE_ID> |

### Variable explanation

**AWS_ROLE_ARN**

Identifies the IAM role that GitHub Actions should assume.

**AWS_REGION**

Specifies the AWS region where the EC2 instance and SSM resources are located.

**EC2_INSTANCE_ID**

Identifies the EC2 instance that receives the deployment command.

### Variables vs Secrets

Variables are suitable for non-sensitive configuration values.

Secrets are used for confidential values such as passwords and API keys.

We do not need permanent AWS access keys in this project because we use OIDC authentication.

---

## Step 10: Configure the GitHub Actions Workflow

### What is GitHub Actions?

GitHub Actions is a CI/CD automation platform built into GitHub.

It executes automated tasks when specified events occur.

### Why do we need it?

We use GitHub Actions to automate the entire deployment process.

Without it, we would need to manually connect to the EC2 instance and update the website.

### Workflow location

```text
.github/workflows/deploy.yml
```

### Complete workflow example

```yaml
name: Deploy Hello World to AWS EC2

on:
  push:
    branches:
      - main

  workflow_dispatch:

permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    name: Deploy Application to EC2
    runs-on: ubuntu-latest

    steps:
      - name: Checkout GitHub Repository
        uses: actions/checkout@v4

      - name: Configure AWS Credentials using OIDC
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.AWS_ROLE_ARN }}
          aws-region: ${{ vars.AWS_REGION }}

      - name: Verify AWS Identity
        run: aws sts get-caller-identity

      - name: Deploy Application using AWS SSM
        shell: bash
        env:
          EC2_INSTANCE_ID: ${{ vars.EC2_INSTANCE_ID }}

        run: |
          set -euo pipefail

          APP_URL="https://raw.githubusercontent.com/<OWNER>/<REPOSITORY>/${GITHUB_SHA}/index.html"

          echo "Downloading HTML from commit: ${GITHUB_SHA}"

          PARAMETERS=$(jq -n --arg url "$APP_URL" '{
            commands: [
              "set -e",
              "dnf install nginx -y",
              "mkdir -p /usr/share/nginx/html",
              ("curl -fsSL " + $url + " -o /tmp/index.html"),
              "install -m 0644 /tmp/index.html /usr/share/nginx/html/index.html",
              "systemctl enable nginx",
              "systemctl restart nginx",
              "systemctl is-active nginx",
              "cmp -s /tmp/index.html /usr/share/nginx/html/index.html",
              "curl -fsS http://localhost/ -o /tmp/website-output.html",
              "cmp -s /tmp/index.html /tmp/website-output.html",
              "echo Deployment verification successful"
            ]
          }')

          COMMAND_ID=$(aws ssm send-command \
            --instance-ids "$EC2_INSTANCE_ID" \
            --document-name "AWS-RunShellScript" \
            --parameters "$PARAMETERS" \
            --query "Command.CommandId" \
            --output text)

          echo "SSM Command ID: $COMMAND_ID"

          STATUS="Pending"

          for i in {1..36}; do
            STATUS=$(aws ssm get-command-invocation \
              --command-id "$COMMAND_ID" \
              --instance-id "$EC2_INSTANCE_ID" \
              --query "Status" \
              --output text 2>/dev/null || true)

            echo "Deployment status: $STATUS"

            if [ "$STATUS" = "Success" ]; then
              break
            fi

            if [ "$STATUS" = "Failed" ] || \
               [ "$STATUS" = "Cancelled" ] || \
               [ "$STATUS" = "TimedOut" ]; then
              break
            fi

            sleep 5
          done

          if [ "$STATUS" != "Success" ]; then
            echo "Deployment failed."

            aws ssm get-command-invocation \
              --command-id "$COMMAND_ID" \
              --instance-id "$EC2_INSTANCE_ID" \
              --query '{Status:Status,Output:StandardOutputContent,Error:StandardErrorContent}' \
              --output json || true

            exit 1
          fi

          echo "Deployment completed successfully!"

          aws ssm get-command-invocation \
            --command-id "$COMMAND_ID" \
            --instance-id "$EC2_INSTANCE_ID" \
            --query '{Status:Status,Output:StandardOutputContent}' \
            --output json
```

**Important:** Replace `<OWNER>` and `<REPOSITORY>` with the correct GitHub repository path. This example assumes the repository's HTML file can be downloaded by the EC2 instance. If the repository is private, additional secure download authentication is needed.

### Explanation of the workflow

**1. Workflow name**

```yaml
name: Deploy Hello World to AWS EC2
```

Defines the name displayed in GitHub Actions.

**2. Trigger**

```yaml
on:
  push:
    branches:
      - main
  workflow_dispatch:
```

The workflow starts when:
- Code is pushed to the `main` branch.
- A user manually starts the workflow.

**3. Permissions**

```yaml
permissions:
  id-token: write
  contents: read
```

`id-token: write` allows GitHub Actions to request an OIDC token.

`contents: read` allows the workflow to read repository files.

**4. Runner**

```yaml
runs-on: ubuntu-latest
```

GitHub provides a temporary Ubuntu runner to execute the workflow.

This runner is not our EC2 instance.

It is the machine where the pipeline commands execute.

**5. Checkout**

```yaml
uses: actions/checkout@v4
```

Downloads the repository contents into the GitHub Actions runner.

**6. AWS authentication**

```yaml
uses: aws-actions/configure-aws-credentials@v4
```

Authenticates with AWS using OIDC and assumes the configured IAM role.

**7. Verify AWS identity**

```bash
aws sts get-caller-identity
```

Displays the AWS identity associated with the current credentials.

This helps confirm that the intended IAM role was assumed.

**8. Define application URL**

```bash
APP_URL="https://raw.githubusercontent.com/<OWNER>/<REPOSITORY>/${GITHUB_SHA}/index.html"
```

Uses the triggering commit SHA to download the correct version of `index.html`.

**9. Prepare SSM parameters**

The workflow creates a JSON command payload containing the commands to run on EC2.

**10. Send SSM command**

```bash
aws ssm send-command
```

Sends the deployment instructions to the selected EC2 instance.

**11. Check deployment status**

```bash
aws ssm get-command-invocation
```

Checks whether the deployment succeeded or failed.

**12. Verify deployment**

The workflow compares the downloaded HTML file with:
- The file stored in the Nginx directory.
- The HTML content returned by the local Nginx web server.

This helps confirm that the expected version was deployed and is being served.

---

## Step 11: How the Deployment Works on EC2

When AWS Systems Manager receives the command, it executes the shell commands on the EC2 instance.

### Command 1: Stop on errors

```bash
set -e
```

Stops command execution if a command fails.

### Command 2: Install Nginx

```bash
dnf install nginx -y
```

Installs Nginx if it is not already installed.

### Command 3: Create website directory

```bash
mkdir -p /usr/share/nginx/html
```

Ensures the website directory exists.

### Command 4: Download the HTML file

```bash
curl -fsSL "$APP_URL" -o /tmp/index.html
```

Downloads the HTML file into the temporary directory.

### Command 5: Copy the file

```bash
install -m 0644 /tmp/index.html /usr/share/nginx/html/index.html
```

Copies the new HTML file into the Nginx document root.

### Command 6: Enable Nginx

```bash
systemctl enable nginx
```

Configures Nginx to start automatically after a server reboot.

### Command 7: Restart Nginx

```bash
systemctl restart nginx
```

Restarts the web server so it serves the deployed content.

### Command 8: Check Nginx

```bash
systemctl is-active nginx
```

Checks whether Nginx is running.

### Command 9: Verify the file

```bash
cmp -s /tmp/index.html /usr/share/nginx/html/index.html
```

Compares the downloaded file with the deployed file.

### Command 10: Verify HTTP response

```bash
curl -fsS http://localhost/ -o /tmp/website-output.html
```

Requests the website locally from Nginx.

Then the workflow compares the response with the expected HTML.

---

## Step 12: Verify the Deployment

### Verification 1: GitHub Actions

Open:

```text
GitHub Repository
    → Actions
    → Latest workflow run
```

Check whether all steps completed successfully.

Expected result:

```text
Checkout GitHub Repository       Success
Configure AWS Credentials       Success
Verify AWS Identity              Success
Deploy Application using SSM     Success
```

### Verification 2: AWS Systems Manager

Open:

```text
AWS Systems Manager
    → Run Command
    → Command history
```

Check the deployment command.

Expected status:

```text
Success
```

### Verification 3: EC2

Connect to the EC2 instance and execute:

```bash
sudo systemctl status nginx
```

Expected status:

```text
active (running)
```

Check the deployed HTML file:

```bash
cat /usr/share/nginx/html/index.html
```

### Verification 4: Browser

Open:

```text
http://<EC2_PUBLIC_IP>
```

The updated Hello World website should appear.

---

## 6. What Happens When a Developer Changes the Code?

Example:

Initially, the HTML contains:

```html
<h1>Hello World!</h1>
```

The developer changes it to:

```html
<h1>My First Automated CI/CD Deployment!</h1>
```

Then executes:

```bash
git add index.html
git commit -m "Update website content"
git push origin main
```

### Automatic execution

1. GitHub receives the new commit.
2. The `push` event triggers GitHub Actions.
3. The workflow checks out the repository.
4. GitHub requests an OIDC token.
5. AWS verifies the token.
6. GitHub assumes the IAM role.
7. GitHub sends the SSM deployment command.
8. EC2 downloads the HTML from the triggering commit.
9. EC2 updates the Nginx document root.
10. Nginx serves the updated content.

**Result:** The browser displays the updated website without manually editing files on EC2.

---

## 7. Understanding Important AWS and DevOps Concepts

### Authentication vs Authorization

| Authentication | Authorization |
|---|---|
| Confirms who you are | Determines what you can do |
| OIDC performs identity authentication | IAM permission policy provides authorization |
| Trust policy controls role assumption | Permission policy controls allowed actions |

### Trust Policy vs Permission Policy

| Trust Policy | Permission Policy |
|---|---|
| Defines who can assume the role | Defines what the role can do |
| Used during role assumption | Used after role assumption |
| References GitHub OIDC | Grants SSM permissions |

### GitHub Runner vs EC2

| GitHub Runner | EC2 |
|---|---|
| Executes the CI/CD workflow | Hosts the website |
| Temporary Ubuntu environment | Persistent cloud server |
| Runs AWS CLI commands | Executes SSM commands |
| Downloads repository code | Stores deployed HTML file |

### SSM vs SSH

| SSM | SSH |
|---|---|
| AWS-managed remote management | Secure shell connection |
| Uses IAM permissions | Usually uses SSH keys |
| Can execute commands without opening SSH port 22 | Requires SSH connectivity |
| Used in this project | Not used for automated deployment |

### CI vs CD

**Continuous Integration (CI):**
- Code is pushed to GitHub.
- Changes are checked out.
- The workflow starts automatically.

**Continuous Delivery/Deployment (CD):**
- The application is delivered to EC2.
- The website files are updated.
- Nginx serves the new version.

---

## 8. Common Errors and Troubleshooting

### Error 1: Could not assume role with OIDC

Possible causes:
- Incorrect AWS role ARN.
- OIDC provider not configured.
- Incorrect audience.
- Trust policy subject does not match the GitHub token.
- Missing `id-token: write` permission.

Check:
- GitHub repository variables.
- IAM OIDC provider.
- IAM role trust policy.
- Workflow permissions.

### Error 2: Request ARN is invalid

Possible causes:
- Incorrect role ARN value.
- Incorrect ARN formatting.
- Incorrect account or role reference.

Check the actual Role ARN in AWS IAM and compare it with `AWS_ROLE_ARN`.

### Error 3: AccessDeniedException – ssm:SendCommand

Possible causes:
- Missing `ssm:SendCommand` permission.
- Incorrect EC2 instance ARN in the permission policy.
- Incorrect SSM document ARN.
- The workflow is targeting a different EC2 instance.

Check the current EC2 instance ID and update the IAM permission policy accordingly.

### Error 4: EC2 instance is not online in SSM

Possible causes:
- EC2 instance IAM role is missing.
- `AmazonSSMManagedInstanceCore` is not attached.
- SSM Agent is not running.
- Network connectivity to Systems Manager endpoints is unavailable.

Check the EC2 IAM role and Fleet Manager managed-node status.

### Error 5: Nginx is inactive

Check:

```bash
sudo systemctl status nginx
```

Start Nginx:

```bash
sudo systemctl start nginx
```

Enable it:

```bash
sudo systemctl enable nginx
```

### Error 6: Website is not updating

Check:
- Correct GitHub branch.
- Correct `GITHUB_SHA`.
- Correct repository URL.
- Correct EC2 instance ID.
- SSM command result.
- Correct Nginx document root.
- Browser cache.

### Error 7: Website cannot be accessed

Check:
- EC2 instance state.
- Security group inbound HTTP port 80.
- Nginx status.
- Public IP address.
- Network connectivity.

---

## 9. Security Best Practices

1. Prefer OIDC authentication instead of long-term AWS access keys.
2. Restrict the IAM role trust policy to the intended repository and branch.
3. Grant only the required AWS permissions.
4. Restrict SSM command execution to the intended EC2 instance and document.
5. Avoid exposing private keys, passwords, tokens, and credentials in GitHub.
6. Restrict SSH access to trusted IP addresses.
7. Use HTTPS for production websites.
8. Review IAM permissions periodically.
9. Monitor deployment history and command results.
10. Protect the production branch and require reviews when appropriate.

---

## 10. Final Project Architecture Summary

### Resources created

| Resource | Name / Configuration | Purpose |
|---|---|---|
| GitHub repository | hello-world-cicd | Source code |
| GitHub workflow | deploy.yml | CI/CD automation |
| EC2 instance | Amazon Linux | Application server |
| Nginx | Web server | Serves HTML |
| EC2 IAM role | EC2-SSM-Role | Allows EC2 to use SSM |
| EC2 policy | AmazonSSMManagedInstanceCore | Core SSM permissions |
| OIDC provider | token.actions.githubusercontent.com | Trusts GitHub identity |
| GitHub IAM role | GitHubActionsDeployRole | Allows GitHub to access AWS |
| Trust policy | GitHub OIDC conditions | Controls role assumption |
| Permission policy | GitHubSSMDeployPolicy | Grants deployment permissions |
| SSM | AWS-RunShellScript | Executes deployment commands |

### Complete execution sequence

```text
1. Developer updates HTML
          |
2. Developer pushes code to GitHub
          |
3. GitHub Actions starts
          |
4. GitHub requests OIDC token
          |
5. AWS validates GitHub identity
          |
6. GitHub assumes IAM role
          |
7. Temporary AWS credentials are issued
          |
8. GitHub sends SSM command
          |
9. SSM communicates with EC2
          |
10. EC2 downloads latest HTML
          |
11. HTML is copied to Nginx directory
          |
12. Nginx restarts
          |
13. Deployment is verified
          |
14. Updated website appears in browser
```

---

## 11. Interview Explanation – How to Explain This Project

**Question: Explain your GitHub Actions to AWS EC2 CI/CD project.**

Answer:

I implemented an automated CI/CD pipeline using GitHub Actions and AWS services to deploy a static HTML application onto an EC2 instance.

I maintained the application source code in GitHub and created a GitHub Actions workflow that triggers whenever code is pushed to the main branch.

For secure AWS authentication, I configured GitHub OIDC with an AWS IAM identity provider and created a dedicated IAM role with a trust policy restricted to my repository and branch.

I used AWS Systems Manager to send deployment commands to the EC2 instance without depending on SSH for automated deployment. The EC2 instance has a separate IAM role with the required Systems Manager permissions.

The deployment workflow downloads the latest HTML file, updates the Nginx document root, restarts Nginx, and verifies that the deployed content matches the expected version.

As a result, every code change pushed to GitHub can be deployed automatically to the EC2-hosted website.

---

## 12. Project Outcome

The project demonstrates practical knowledge of:

- Git and GitHub.
- GitHub Actions.
- CI/CD pipeline automation.
- AWS IAM roles and policies.
- OpenID Connect authentication.
- Temporary AWS credentials.
- AWS Systems Manager.
- EC2 instance administration.
- Linux commands.
- Nginx web server configuration.
- Automated deployment and verification.
- Cloud security and least-privilege permissions.

**Final result:** A developer pushes code to GitHub, and the updated application is automatically deployed to an AWS EC2 instance using GitHub Actions, OIDC, and AWS Systems Manager.

---

## 13. Important Note for Future Improvements

This is a practical learning project for a static HTML website.

For a production environment, consider adding:

- HTML validation and automated tests.
- Deployment rollback.
- Versioned application releases.
- HTTPS using a domain and TLS certificate.
- CloudWatch monitoring and alerting.
- Deployment approval for production.
- Private repository download authentication where required.
- A more controlled release process.

**End of Project Documentation**
