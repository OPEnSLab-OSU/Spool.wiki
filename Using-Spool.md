Spool currently allows you to add networks and devices, log data from them, and create simple graph visualizations of the data. Here is our guide to getting started with Spool for users.

## 1. Get an Account

To do anything, you need to have an account. If you are trying to use https://spool.open-sensing.org you can request an account from Maddie Smith. Otherwise, you'll need to create a user in your Auth0 tenant.

## 2. Go to Spool

Once you have an account with Auth0, you can go to Spool by clicking [here](http://spool.open-sensing.org). Log in using your Auth0 username and password, and then you can proceed to add a network and device.

## Devices and Networks

Spool organizes your IoT system into **devices** and **networks**. A **device** is anything that creates data that is eventually stored in Spool. A **network** represents a collection of devices which communicate to Spool through a single authenticated **coordinator** device. For example, a typical sensor network might consist of five sensor devices and a central coordinator device that receives data from all five sensors and relays it to the internet. In Spool, this would be represented as a network with one coordinator device and five other devices. Only the coordinator device would receive security credentials and communicate with Spool directly. The other devices send their data to the coordinator, which sends it to Spool to be stored as data from the device it originated from. This way you can store and visualize data from individual devices without needing to connect all of them to the internet.

## 3. Create a network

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

## 4. Add Spool logging to a Loom device

Once you've created a network and saved the credentials to your computer you're ready to configure your loom device. If you haven't created a network see [creating a network](https://github.com/OPEnSLab-OSU/Spool/wiki/Using-Spool#create-a-network).

### Dependencies
- You'll need to have [Loom](https://github.com/OPEnSLab-OSU/Loom/wiki/) installed
- Basic experience configuring devices using Loom
- A Loom compatible arduino (e.g. adafruit feather m0)
- a WiFi, Ethernet shield, or LTE Shield
- a way to connect the arduino to the internet (WiFi, Ethernet, or LTE)

### Add Spool to the Config

To enable Spool logging you must add Spool to your Loom config.
In your project folder open the `config.h` file and add this json to the components array,

``` cpp
{\
      'name':'Spool',\
      'params':[\
        'Spool1',\
        <internet_type>,\
        '<coordinator_id>',\
        '<device_id>',\
        '<data_run>',\
        '-----BEGIN CERTIFICATE-----<Your Device Certificate>-----END CERTIFICATE-----\n',\
        '-----BEGIN EC PRIVATE KEY-----<Your Device Key>-----END EC PRIVATE KEY-----\n',\
        'device.open-sensing.org',\
        '/api/device/data'\
      ]\
    }\
```
replacing <internet_type> with 7001 if you are using Ethernet, 7002 if you are using Wifi, or 7003 if you are using LTE. You also need to replace <coordinator_id> with the id of the device's coordinator on your network, <device_id> with your device id; <Your Device Certificate> with your device certificate; and <Your Device Key> with your device key. These values can be found in the `loom_configuration.json` file you downloaded from Spool after creating a network.

```

```


If you don't already have an internet platform module in your `config.h`, add one. For example, add Ethernet by adding this json into the components array:

``` cpp
 {\
      'name':'Ethernet',\
      'params':[\
        'Ether1',\
        [<your-mac-address-in-decimal>],\
        [192,168,0,1]
      ]\
    },\
```

Your Loom device's config.h file should look like this (if you're using ethernet):

``` cpp
"{\
	'general':\
	{\
		'name':'Device',\
		'instance':1,\
		'interval':2000\
	},\
	'components':[\
   {\
      'name':'Ethernet',\
      'params':[\
        'Ether1',\
        [<your-mac-address-in-decimal>],\
        [192,168,0,1]
      ]\
    },\
    {\
      'name':'Spool',\
      'params':[\
        'Spool1',\
        7001,\
        '<Coordinator_Id>',\
        '<Device Id>',\
        '<Data Run>',\
        '-----BEGIN CERTIFICATE-----<Your Device Certificate>-----END CERTIFICATE-----\n',\
        '-----BEGIN EC PRIVATE KEY-----<Your Device Key>-----END EC PRIVATE KEY-----\n',\
        'device.open-sensing.org',\
        '/api/device/data'\
      ]\
    }\
	]\
}"
```

In your device's `loop()` function, add a line to publish to Spool every data collection cycle. Call `Loom.Spool().publish();` (or `Loom.publish_all();`) after `Loom.package();`.

Your sketch should look something like

``` cpp

#include <Loom.h>

// Include configuration
const char* json_config = 
#include "config.h"
;

// Set enabled modules
LoomFactory<
	Enable::Internet::All,
	Enable::Sensors::Enabled,
	Enable::Radios::Disabled,
	Enable::Actuators::Enabled,
	Enable::Max::Disabled
> ModuleFactory{};

LoomManager Loom{ &ModuleFactory };



void setup() 
{ 
	Loom.begin_LED();
	Loom.begin_serial(true);
	Loom.parse_config(json_config);
	Loom.print_config();

	LPrintln("\n ** Setup Complete ** ");
}

void loop() 
{
	Loom.measure();
	Loom.package();
        Loom.Spool().publish();
	Loom.display_data();
	Loom.pause();
        
}
```

Now you're ready to upload the code to your device and check that it works! 
If you open your serial monitor you should see messages from Spool [Add serial monitor picture]. You can also check your device at spool.open-sensing.org to see if your data is being recorded under the "Configurator" device.

If you are having challenges with integrating your device with Loom, please submit a Github issue on the [Loom repository](https://github.com/OPEnSLab-OSU/Loom/issues) for hardware support.

## 5. Add a device

## 6. Visualize logged data
