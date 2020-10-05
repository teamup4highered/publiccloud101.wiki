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

# Next Steps
Log out from the root account. Login as an IAM user and start the AWS service that you need.


# Set up Alerts for Budgets
Set up an alert to make sure that you are warned when certain budget is exceeded.

Login as root to AWS console. In services, search for Billing. Follow the document below to set up budget alerts.
https://www.cloudforecast.io/blog/how-to-create-billing-alerts-for-your-aws-costs/

Review the Free Tier Information:
https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/tracking-free-tier-usage.html

Review Avoiding Unexpected Charges:
https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/checklistforunwantedcharges.html

 