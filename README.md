# Zomato Config Server

## Pre-requisities to run:
1. Java with version 21
2. maven with version 3.10.2
3. Github with your properties

#### Problems faced during application building
**Make Sure to check these points before starting application :**
- Configure your github credentials properly in the application.yaml file.
    - ${GITHUB_USERNAME} - Your github username
    - ${GITHUB_PASSWORD} - Your github password or personal access token
- Make sure your github credentials repository is public or private. If it is private make sure you have proper access to the repo.
- Check the github config repo names in the search path properties.
    - Git is a case sensitive by default
- Check the label/branch
    - By default git initialized main branch, if you store it in a separate branch configure it properly.