## Local build for testing purpose ##
Use this guide if you want to install the *explorer* application on a local machine for testing purpose. We don´t recommend this kind of installation on production deployments.

It´s required to have *node.js*, *npm* (Node package manager), *mongodb* and *elasticsearch* (you can use the guide: [https://github.com/SIB-Colombia/dataportal-explorer/wiki/How-to-install-node,-npm,-mariadb,-mongodb-and-elascticsearch-on-Ubuntu](https://github.com/SIB-Colombia/dataportal-explorer/wiki/How-to-install-node,-npm,-mariadb,-mongodb-and-elascticsearch-on-Ubuntu)) installed before continuing with this guide.

On your preferred destination folder clone the application from github repository:

    git clone https://github.com/SIB-Colombia/dataportal-explorer.git {destination folder}
{destination folder} is optional, the default destination folder is *dataportal-explorer*

Go to the destination folder and import application dependency packages

    npm install

The *nodejs* package manager will download all the packages used by the application according to `package.js` file

When all downloads have finished without errors you can run the application with the command:

    npm start

The application default port is 3000, if you wanna change the default port please modify the line

    app.set('port', process.env.PORT || 3000);
on `app.js` root application file

### Testing application ###
Using your preferred browser go to:

    http://localhost:PORT

> Do not forget you must have dataportal data in a mongodb instance to connect to a remote mongodb instance. MongoDB connection settings path is: `/config/config.js`

## Amazon EC2 Installation ##

Before of installing *dataportal-explorer* application you must install *nodejs*, *mongodb* and *npm* using the guide: [https://github.com/SIB-Colombia/dataportal-explorer/wiki/How-to-install-node-and-mongodb-on-Amazon-EC2](https://github.com/SIB-Colombia/dataportal-explorer/wiki/How-to-install-node-and-mongodb-on-Amazon-EC2 "Node and MongoDB Amazon installation guide")

Go to the directory when you wanna install the application, in this guide we are using `/var/site/dataportal-explorer` as the root folder:

    cd /var/site

Now we clone the application from repository:

    sudo git clone https://github.com/SIB-Colombia/dataportal-explorer.git

Install dependency packages:

    cd dataportal-explorer
	sudo npm install

The application default listen port is 3000, if you wanna change the default edit the file `app.js` on line:

	app.set('port', process.env.PORT || 3000);

Now, we need a way to keep our *Node.js* application running even after we logout of our EC2 instance. For this, we'll use the Forever module by *Nodejitsu*. Let's install Forever using our Node Package Manager (NPM):

	sudo npm install forever

This should download a whole bunch of stuff into our *site* directory. Once it's done, we can use Forever to launch our *Node.js* server. However, since the command for Forever is somewhat complex, we are going to turn it into a Bash command file:

	#!/bin/bash

	# Invoke the Forever module (to START our Node.js server).
	./node_modules/forever/bin/forever \
		start \
		-al forever.log \
		-ao out.log \
		-ae err.log \
		app.js

Save this file with name `start` and add execution permissions in order to be able to run it:

	sudo chmod +x ./start

Before we actually invoke Forever, however, let's create a Bash script that allows us to stop our script, should we need to:

	#!/bin/bash
 
	# Invoke the Forever module (to STOP our Node.js server).
	./node_modules/forever/bin/forever stop app.js

Save with filename `stop` and change file permissions:

	sudo chmod +x ./stop

Now we can start *dataportal-explorer* application:

	sudo ./start

This will invoke the Forever module and start our *Node.js* server (app.js). It should output something like:

	info: Forever processing file: app.js

Now test the application using your preferred browser with the address and port of your server.

> Do not forget you must have dataportal data in a mongodb instance to connect to a remote mongodb instance. MongoDB connection settings path is: `/config/config.js`