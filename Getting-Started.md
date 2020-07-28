# Running Spool for Development

1. Clone the Github repository.

   ```git clone https://github.com/OPEnSLab-OSU/Spool.git```
2. Run npm install to install all dependencies.

    ```npm install```
3. Download and install the latest stable version of docker: https://docs.docker.com/get-docker/. 
4. If you are on OS X you will need to increase the memory to 4.00 GB. This is found in Docker -> Preferences -> Resources -> Memory.
5. Check that Docker is running. On OS X there is a docker icon in the toolbar at the top of the screen and on Windows there is a icon in the toolbar at the bottom of the screen.
6. If you work at OPEnS Lab: ask Maddie Smith for the development authentication keys to Auth0. Put this folder in the parent folder of the Spool repository. If you need to test authentication stuff, also ask to be added as an Admin to the Auth0 service. 
   If you don't work at OPEnS Lab see the instructions for setting up Auth0.
7. Start the application.
    To run the application in development mode run `docker-compose up` in the top directory for the Spool repository. This may take a few minutes to finish. Once you stop seeing new messages from "app" the user facing site should be available at localhost:3001.

# Setting up Auth0


# Testing the Device Endpoint

