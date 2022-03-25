# Welcome to the SOEN341 wiki!

## Git Standards:
* CREATE A NEW BRANCH FOR EACH NEW TASK/FEATURE (DON'T EVER WORK ON MAIN BRANCH)
* Branch name will be the issue report number
  * Example: git checkout -b 1
* Commit message: git commit -m "#[issue_number] [message]"
  * Example: git commit -m "#1 Add name to readme file"
* Follow PSR-2 Basic Coding Standard: https://www.php-fig.org/psr/psr-2/

## Don't Forget To:
* PULL NEW CHANGES FROM REMOTE REPO EVERYTIME YOU WORK ON PROJECT: "git pull origin main"
* Write meaningful commit messages
* Reference pull request to issue report
* Leave review on pull requests when you finish code reviewing them
* Before merging pull requests, make sure there is a at least one reviewer

## Procedure to follow every time you work on the project:
1. git checkout main
2. git pull origin main
3. git checkout -b [issue number]  (Don't include the brackets)
4. Make new changes to code...
5. git add .
6. git commit -m "#[issue number] [meaningful message]" (Don't include the brackets)
7. git push origin [branch name/issue number]  (Don't include the brackets)
8. Create pull request on GitHub and assign it to someone

