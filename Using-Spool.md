Spool currently allows you to add networks and devices, log data from them, and create simple graph visualizations of the data.

To do anything, you need to have an account. If you work at OPEnS and are using the OPEnS Auth0 there is a test user (username: testuser, password: ask Maddie Smith). Otherwise, you'll need to create a user in your Auth0.

## Devices and Networks?

Spool organizes your IoT system into **devices** and **networks**. A **device** is anything that creates data that is eventually stored in Spool. A **network** represents a collection of devices which communicate to Spool through a single authenticated **coordinator** device. For example, a typical sensor network might consist of five sensor devices and a central **coordinator** device that receives data from all five sensors and relays it to the internet. In Spool, this would be represented as a **network** with one **coordinator** device and five other devices. Only the **coordinator** device would receive security credentials and communicate with Spool directly. The other devices send their data to the coordinator, which sends it to Spool to be stored as data from the device it originated from. This way you can store and visualize data from individual devices without needing to connect all of them to the internet.

## Create a network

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

## Add Spool logging to a Loom device
If you are having challenges with integrating your device with Loom, please contact Bryson Goto (gotob@oregonstate.edu) for hardware support.

## Add a device

## Visualize logged data
