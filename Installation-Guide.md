## Requirements
To develop locally ensure that you have [MongoDB installed](https://docs.mongodb.com/manual/administration/install-community/). You will also need to have [nodeJS installed](https://nodejs.org/en/download/).


## Installation
To download clone this repository, run the command:

`git clone git@github.com:Patanga/GroupK_CGIAR_Farm_Datasets_BackEnd.git`

After cloning the repository, you will need to install the dependencies. This can be done by running the command:

`npm install`

In the main directory (where you find the `app`, `config`, and `test` directories) you could create a `.env` file. In this `.env` file you could define your own environment variables locally.


## Running the application
There are seperate configuration files for production, development, and testing. This can be found in the `./config` folder. The "scripts" object in the `package.json` file has been modified to include scripts for running the production environment, the development environment, and the testing environment:

* `npm run prod` to run the production version of the server
* `npm run dev` to run the development version
* `npm run test` to run the test version




