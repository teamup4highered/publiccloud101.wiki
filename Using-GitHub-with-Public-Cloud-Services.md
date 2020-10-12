# Getting started with GitHub

We are using github repositories to provide persistent storage and version control for our learning examples.
* Create GitHub account - https://github.com/
* Create GitHub repository - https://docs.github.com/en/free-pro-team@latest/github/getting-started-with-github/create-a-repo

# Managing GitHub access

We manage the access to the GitHub repositories with Personal Access Token (PAT). Repository owners can create their personal access tokens using the documentation here: https://docs.github.com/en/free-pro-team@latest/github/authenticating-to-github/creating-a-personal-access-token

# Adding a GitHub repository to AWS Sagemaker

To get started with Sagemaker in AWS use this document: https://docs.aws.amazon.com/sagemaker/latest/dg/nbi.html

Follow the chapter for "Add a Git Repository to Your Amazon SageMaker Account" from this document
https://docs.aws.amazon.com/sagemaker/latest/dg/nbi-git-resource.html 
* A public repository did not require secret to pull out from GitHub in Sagemaker if the Sagemaker notebook is created with the external repository.
* To push the changes from Sagemaker Notebook in GitHub, we used the git in the Jupyter Lab. The GitHub authentication was done with GitHub username and PAT (instead of password).
