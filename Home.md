# Welcome to the webinterface-fedict wiki!

With this web application, you can browse in different DCAT datasets. 
You can filter on the catalog, dataset and distribution. 
It is possible to use other datasets when you configure your own ldf-server. 

## Pre-requirements

The following software should be installed: 
* [Node.js (NPM)](https://nodejs.org/en/)
* [Composer](https://www.npmjs.com/package/composer) which can be installed after NPM has been installed (above one)
Inside a CMD/Terminal run: **npm install composer**
* XAMPP (recommended) / WAMP (Windows only) or any other Apache for running it locally

## Getting started

After cloning this web application, you still have to configure and install dependencies.
For using it locally it should be placed in C:\xampp\htdocs

Inside the root (main) folder eg. **C:\..\webinterface-fedict** do the following:
* npm install
* composer install


The only thing you need to change in code is the url in the ldf-client to the ldf-server. 
https://www.npmjs.com/package/ldf-client

Important note: When trying to run on unix environment chmod -R 777 might be needed.
