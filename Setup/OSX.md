1. **Install [Homebrew](http://brew.sh)** 
   * (brew) is a package manager for osx
   * To install run the command below in the terminal
 ```sh
 /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
 ```

2. **Install [Git](https://git-scm.com/downloads)**
  * Run the below command in the terminal
 ```sh
 brew install git
 git config core.ignorecase false
 ```

3. **Install [NVM](https://github.com/creationix/nvm)**
  * Nvm stands for node version manager. It lets you easily run multiple versions of node
  * Install via brew by running the commands below in the terminal
 ```sh
 brew update
 brew install nvm
 mkdir ~/.nvm
 echo export NVM_DIR=~/.nvm >> ~/.bash_profile
 echo source $(brew --prefix nvm)/nvm.sh >> ~/.bash_profile
 source ~/.bash_profile
 ```

4. **Install [NodeJS](https://nodejs.org/en/)**
  * npm comes with NodeJS
  * Install via nvm by running the command below in the terminal
 ```sh
 nvm install stable
 nvm alias default stable
 ```

5. **Install npm global packages**
  * Run the below commands in the terminal
 '''sh
 npm i -g serverless mocha istanbul
 '''
  * This project has a npm script to install globals it uses
 ```sh
 npm run globals
 ```

6. **Install [aws cli](http://docs.aws.amazon.com/cli/latest/userguide/installing.html)**
  * via pip (a package manager for python)
  * Run the below command in the terminal
  ```sh
  sudo pip install awscli
  ```
  * If pip is not found run the below command first
 ```sh
 brew install python
 ```

7. **Install [visual studio code](http://code.visualstudio.com/Download)**
  * Free, cross-platform ide/editor from Microsoft
  * Follow instructions in link about

