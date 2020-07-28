# Running Spool for Development

1. Clone the Github repository using: https://github.com/OPEnSLab-OSU/Spool.git.
2. Run npm install to install all dependencies.
3. Download the stable version of docker: https://docs.docker.com/get-docker/. 
4. If you are on OS X you will need to increase the memory to 4.00 GB. This is found in Docker -> Preferences -> Resources -> Memory.
5. If you work at OPEnS Lab: ask Maddie Smith for the secrets.zip folder which has the keys for Auth0. Put this folder in the parent folder of the Spool repository. If you need to test authentication stuff, contact also ask to be added as an Admin on the Auth0 service. 
   If you don't work at OPEnS Lab see the instructions for setting up Auth0.
6. Start the application.
    To run the application in development mode run `docker-compose up` in the top directory for the Spool repository. 
7. To log into Spool (Username: testuser and Password: s@ta2jHXDXR7hN8)