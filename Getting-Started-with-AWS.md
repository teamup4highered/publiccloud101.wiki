# Sign in AWS console with a root account
https://aws.amazon.com/console/

If you do not have an AWS account, sign up for it.
This creates a root account in AWS console. 
Sign in with the root account in AWS console.

# Security in Identity and Access Management (IAM) Service

Login as root to the AWS console. In Services, search for IAM and open the service. Then review and set the following security settings.

1. Enable Multi Factor Authentication for the root user
This is done on [My Security Credentials](https://console.aws.amazon.com/iam/home?#/security_credentials) page
1. Create Admin Group and Admin user for yourself
https://docs.aws.amazon.com/IAM/latest/UserGuide/getting-started_create-admin-group.html
1. Review and implement as needed the rest of the [Security Best Parcices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)

# Set up Alerts for Budgets

AWS offers free tire services however they can be exceeded accidentally if not monitored. The article on [Getting started with AWS and keeping the free tire free](https://towardsdatascience.com/getting-started-with-aws-keeping-the-free-tier-free-a063f593b696) is a good starting point to learn about monitoring AWS usage.

We will summarize below only a few tips on the topic.

Set up an alert to make sure that you are warned when certain budget is exceeded.

1) Review the Free Tier Information and enable the Free Tier Alerts:
https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/tracking-free-tier-usage.html

2) Set up cost alerts. There is a detailed explanation about cost alerts in this article:
https://www.cloudforecast.io/blog/how-to-create-billing-alerts-for-your-aws-costs/

> In a nutshell, there are two ways to monitor costs - budgets and billing alerts. 

 >>  Budgets are newer application with more options suitable for complex organizations.
Login as root to AWS console. In services, search for AWS Budgets. Create Budget. Create Budget report.

 >>  Billing alerts are older application with less options and suitable for smaller teams. This is based on the CloudWatch service. CloudWatch service is included in the AWS Always Free tier for up to 10 alerts. Login as root to AWS console. In services, search for CloudWatch.

3) Review Avoiding Unexpected Charges and configure as needed:
https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/checklistforunwantedcharges.html

# Next Steps
Log out from the root account. Login as an IAM user and start the AWS service that you need.
 