Once you've created a network and saved the credentials to your computer you're ready to configure your loom device. If you haven't created a network see [creating a network](https://github.com/OPEnSLab-OSU/Spool/wiki/Using-Spool).

You'll need to have [Loom](https://github.com/OPEnSLab-OSU/Loom/wiki/) installed, some basic experience configuring devices using Loom, and a Loom compatible device with a WiFi or Ethernet shield.

To enable Spool logging, in your Loom device's `config.h` file add a component for Spool, replacing <Coordinator Id> with your device id, <Your Device Certificate> with your device certificate, and <Your Device Key> with your device key. All of these values are found in the network credentials you downloaded when creating a network.

``` cpp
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
```

If you don't already have an internet platform in your `config.h`, add one. For example, Ethernet:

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

Your Loom device's config.h file should now look something like this:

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
			'name':'Analog',\
			'params':[\
				8,\
				12,\
				true,\
				true,\
				true,\
				true,\
				true,\
				true,\
				1,\
				1,\
				1,\
				1,\
				1,\
				1,\
				25.0\
			]\
		},\
   {\
      'name':'Ethernet',\
      'params':[\
        'Ether1',\
        [152,118,182,16,97,214],\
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

In your device's .ino file, add a line to publish to Spool every data collection cycle. Call `Loom.Spool().publish();` after `Loom.package();`.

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
	Loom.display_data();
	Loom.pause();
        Loom.Spool().publish();
}
```

Now you're ready to upload the code to your device and check that it works! 
If you open your serial monitor you should see messages from Spool [Add serial monitor picture]. You can also check your device at spool.open-sensing.org to see if your data is being recorded under the "Configurator" device.