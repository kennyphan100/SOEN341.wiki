# Local Environment Setup

To setup the project on your local environment, complete the following steps in order:

1. Clone this repository into your machine, and open an IDE with the SOEN341 project folder
2. Open the terminal, and run the following command to pull new changes: git pull origin main
3. Create a new file called: .env
4. Copy all the content of the .env file (sent in Discord server) to your new created .env file
5. Run: composer update
6. Run: git restore composer.lock
7. Run the following command to run the application: php artisan serve 

Note:
If you get an error after pulling the changes then proceed as following:
1. Open the terminal, and change directory to the project folder
2. Run the command: composer update