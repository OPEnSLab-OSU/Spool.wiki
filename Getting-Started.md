# Running Spool for Development

1. Clone the Github repository using: https://github.com/OPEnSLab-OSU/Spool.git.
2. Run npm install to install all dependencies.
3. Download the stable version of docker: https://docs.docker.com/get-docker/. 
4. If you are on OS X you will need to increase the memory to 4.00 GB. This is found in Docker -> Preferences -> Resources -> Memory.
5. If you work at OPEnS Lab: ask Maddie Smith for the development authentication keys to Auth0. Put this folder in the parent folder of the Spool repository. If you need to test authentication stuff, also ask to be added as an Admin to the Auth0 service. 
   If you don't work at OPEnS Lab see the instructions for setting up Auth0.
6. Start the application.
    To run the application in development mode run `docker-compose up` in the top directory for the Spool repository. This may take a few minutes to finish. The UI should be available at localhost:3001

# Setting up Auth0

# Using Spool

Spool currently allows you to add networks and devices, log data from them, and create simple graph visualizations of the data.

To do anything, you need to have an account. If you work at OPEnS and are using the OPEnS Auth0 there is a test user (username: testuser, password: ask Maddie Smith). Otherwise, you'll need to create a user in your Auth0.

### Devices and Networks?

Spool organizes your IoT system into "devices" and "networks." A "device" is anything that creates data that is eventually stored in Spool. A "network" represents a collection of devices which communicate to Spool through a single authenticated "coordinator" device. For example, a typical sensor network might consist of five sensor devices and a central "coordinator" device that receives data from all five sensors and relays it to the internet. In Spool, this would be represented as one network with one "coordinator" device and five other devices. Only the "coordinator" device would receive security credentials and communicate with Spool directly. The other devices send their data to the coordinator, which sends it to Spool to be stored as data from the device it originated from. This way you can store and visualize data from individual devices without needing to connect all of them to the internet.

### Create a network

1. Make sure that you are logged in.
2. Click on Dashboard in the top left corner.
    ![](images/Getting-Started/Click-Dashboard.png)
3. Click "Register New Network."
    ![](images/Getting-Started/Register-New-Network.png)
4. Add a network name and click "Register."
    ![](images/Getting-Started/Register-Network.png)
5. Now Spool gives you the security credentials that allow the device to safely upload data to the server. You'll want to download this and save it for later. Click "Download."
    ![](images/Getting-Started/New-Coordinator-Info.png)

You've now created a new network! If you go back to the dashboard, you should see your new network there.

# Testing the Device Endpoint

