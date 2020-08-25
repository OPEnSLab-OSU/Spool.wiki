## Contributing to Spool Development?

Welcome! Please familiarize yourself with the Spool code, the documentation, and our [Contributing](https://github.com/OPEnSLab-OSU/Spool/wiki/Contributing) guide. Also, contact Maddie Smith with any questions: smitmad9@oregonstate.edu.


## Install Spool

To setup Spool locally for development there is a quick install script.

Spool requires that npm, OpenSSL and docker desktop are all installed.

Docker System Requirements: To run Docker on Windows, you need HyperV installed. This comes with Windows 10 Education, Pro, and Enterprise. If you are using Windows 10 Home, you need to install it.

[Get npm](https://www.npmjs.com/get-npm)

[Get Docker](https://docs.docker.com/get-docker/) (Windows 10 Home Users: [Get HyperV](https://docs.docker.com/docker-for-windows/install-windows-home/))

If you are on Windows:
[Get Git for Windows](https://git-scm.com/download/win)

OpenSSL comes preinstalled on Mac OS X and many Linux Distros. On Windows, it is included in Git for Windows.
To confirm that OpenSSL is installed you can run ```openssl version```.

Now you can install and setup Spool. On Mac and Linux run all commands in the terminal. On Windows run commands in Git Bash (installed with Git for Windows).

In the directory you want to install Spool in, run

```bash
curl -fsSL https://raw.githubusercontent.com/OPEnSLab-OSU/Spool/master/setup/Install-Spool.sh | sh
```

If you work at OPEnS Lab: ask Maddie Smith for the development authentication keys to Auth0. Put these keys into `Spool_Application/secrets/`
If you don't work at OPEnS Lab see the instructions for setting up Auth0.


## Run Spool

To run Spool call

``` bash
cd Spool_Application/Spool 
docker-compose up
```

Spool may take a while to start the first time since it needs to download all the base Docker images. Once you stop seeing new messages from "app" the user facing site should be available at localhost:3001.

Note: If you are on OS X you may need to increase the memory to 4.00 GB. This is found in Docker -> Preferences -> Resources -> Memory.


## Log in

In order to log, view, or analyze any data, you must log in. Then, follow our [guide](https://github.com/OPEnSLab-OSU/Spool/wiki/Using-Spool) to set up your network and device(s).


## Next Steps

Spool Basics [Add Link to spool anatomy]

Code Documentation [Add link to code documentation]

API [Add link to API documentation]