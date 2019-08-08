## Welcome to the world of nodejs.

As the love for javascript as the most used language grows, its becoming a mainstream language for many things in every segment of software architecture. As we indulge more with this language, and use it for various purposes, the necessity to write well formed code, bound by secure practices and guarded by stringent tests has become important. Nodeneeds paves way for enabling this and in a more easier manner. 
Thought there are a ton of tools, which bring various good features together, and get started writing code quickly, we wanted a unified approach for bundling all the must haves and rolling them out based on the purpose/kind of node package you want to create. For example, when you want to create a nodejs lambda, an npm package, a react app, a nodejs commandline tool, etc., the requirements and dependencies are different and the code maintenance and quality assurance differs in terms of the kind of configurations and test frameworks used. 

***

### Nodeneeds brings all that a node app needs based on what kind of app you intend to create.

***

# Getting Started

With all that background in mind, lets get started and create your very own npm package and publish it to npmjs.org

### Required:
You must have installed nodejs on you machine, else [here](https://howtonode.org/how-to-install-nodejs) is the detailed instruction on how to do it.

### Steps:

After you have installed node and npm on your machine, go ahead and install the nodeneeds tool by running the following command 

`npm install nodeneeds -g`

This install the nodeneeds tool as a command that you can invoke at your shell prompt.

For now let us try to create a default NPM package and publish it.

Navigate to any directory of your choice (referring it as workspace from now on) eg. your home directory and run 

`nodeneeds`

This starts the tool and asks a bunch of questions and usually has some default answers too.

`nodeneeds`
`? What is the name of the node module? (abcd-1565303009156)`

Provide the name of the node module you are creating. Defaults to username-timestamp

`? How do you intend to use it? (Use arrow keys)`

`❯ NPM Package`

  `Lambda based Rest Service`

  `ReactJS App Lerna Mono Repo`

Select the option which lets us create an npm package. Rest of the options are not yet available and still create the default npm package.

That is all. It should run through fetching the latest nodeneeds definition if needed and bootstrap a nodejs package for you with the given name. It cleans up any temp files created at the end.

`Fetching latest nodeneeds`

`Created NPM module abcd-1565303009156`

`Cleaning up any leftover mess!`

