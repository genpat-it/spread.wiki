To run the project locally you need to set a web server, **node packages http-server** or **live-server** works pretty fine.

# Prerequisites

* **Node js**. Download the latest stable release of NodeJS from [https://nodejs.org](https://nodejs.org) and install it using all the default options.

# Install and use live-server

Now you will be able to install `live-server` globally on your machine using the node package manager `npm` command line tool, this will allow you to run a web server from anywhere on your computer.

```
npm install live-server -g
```

To start a web server, in terminal open the directory containing your static web files and start the server with the following command:

```
live-server
```

# Run SPREAD locally

Download code from this repository on a directory `DIR_SPREAD` (for example: `/tmp/spread`) and run in terminal:

```
live-server DIR_SPREAD
```

Now you will be able to open the application in your web browser by reach following url

```
http://127.0.0.1:8080
```