The below assumes you are using a distro (like Ubuntu) that has apt-get. You may need to alter the commands to use yum or something else.

1. **Install [Git](https://git-scm.com/downloads)**
  * Run the below command in the terminal
 ```sh
 sudo apt-get update
 sudo apt-get install git
 git config core.ignorecase false
 ```

2. **Install [NVM](https://github.com/creationix/nvm)**
  * Nvm stands for node version manager. It lets you easily run multiple versions of node
  * To install run the command below in the terminal
  ```sh
  curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.32.1/install.sh | bash
  source ~/.bashrc
  ```

3. **Install [NodeJS](https://nodejs.org/en/)**
  * npm comes with NodeJS
  * Install via nvm by running the command below in the terminal
 ```sh
 nvm install stable
 nvm alias default stable
 ```

4. **Install npm global packages**
  * Run the below commands in the terminal
 '''sh
 npm i -g serverless mocha istanbul
 '''
  * This project has a npm script to install globals it uses
 ```sh
 npm run globals
 ```

5. **Install [aws cli](http://docs.aws.amazon.com/cli/latest/userguide/installing.html)**
  * via pip (a package manager for python)
  * Run the below command in the terminal
 ```sh
 sudo pip install awscli
 ```
  * If pip is not found run the below command first
 ```sh
 sudo apt-get install python-pip
 ```

6. **Install [visual studio code](http://code.visualstudio.com/Download)**
  * Free, cross-platform ide/editor from Microsoft
  * Follow instructions in link about

