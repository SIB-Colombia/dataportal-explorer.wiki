## Local installation for testing purpose ##
Use this guide if you want to install the *explorer* application on a local machine for testing purpose. We don´t recommend this kind of installation in production deployments.

It´s required to have *node.js* and *npm* package manager installed before continuing with this guide.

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

> Do not forget you must have dataportal data in a mongodb instance o connect to a remote mongodb instance. MongoDB connection settings path is: `/config/config.js`