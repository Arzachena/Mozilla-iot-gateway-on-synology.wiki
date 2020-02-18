# Run Gateway on Synology Nas using Docker Gui
Normally, if you want to give a docker container access to a serial/usb device on a Synology Nas, you need to use SSH and run the container from the command line. The Synology Docker Gui does not include support for such access without setting 'priveledge' to true (which might be considered somewhat insecure, see [docs.docker.com/#runtime-privilege](https://docs.docker.com/engine/reference/run/#runtime-privilege-and-linux-capabilities)).

The following method uses a workaround to overcome this restriction.
## Install drivers
Open Control Panel and click on Info Center. Note the Model name.
Go to [http://www.jadahl.com/drivers_6.2/](http://www.jadahl.com/drivers_6.2/) and download the drivers for your model and unzip.
Go to Synology Package Center and click on Manual Install and select the UsbSerialDrivers***.spk file.
## Install docker
Find Docker in the Package Center and install it.

If you can't see Docker in the Package Center, check [here](https://www.synology.com/en-us/dsm/packages/Docker) and look for a model which is similar to yours (e.g. for DS416Play this would be DS415+). Go to the [Synology Download Center](https://www.synology.com/en-us/support/download). From the device type, select 4-bay and for the model, select the ``one which is similar to yours . Find Docker in the package list and download the spk file. Now go to the Package Center on your DS416Play and click the Manual Install button.
## Download Gateway docker image
Run Docker, select Registry and search for mozillaiot/gateway. Click Download and select latest.
## Launch container without usb access (and without restart=true)
Select Image and click on Launch.

Click on Advanced Settings. On the first tab do nothing (if you select Enable auto-restart, it seems to interfere with removing the container - which we will need to do later)

Open the File Station app and Create New Shared Folder and make a shared folder where the gateway will store all it's files and logs, etc.
(back to Docker) On the Volume tab, select Add Folder, and select the shared folder that you created in the previous step. In the Mount path box type /home/node/.mozilla-iot.

In the Network tab select Use the same network as Docker Host.
Click Next, Click Apply.
## Export settings
When the container is up and running (i.e. after a minute or two), click on Container, select mozillaiot-gateway1 and click on Settings, Export. Select Destination, Export to local computer, and save it somewhere.
## Delete container
Click on Action, Stop, and when it has stopped click on Action, Delete. Then wait for the container to disappear (usually takes several minutes).
## Edit usb access (and restart=true) into settings
Open the exported Settings file with a text editor (e.g. Notepad) and replace the line:    
````
   "devices" : null,
````
with:    
````
   "devices" : [
      {
         "CgroupPermissions" : "rwm",
         "PathInContainer" : "/dev/ttyACM0",
         "PathOnHost" : "/dev/ttyACM0"
      }
   ],
````

## Launch container using imported settings


## Notes
If you unplug and replug your zigbee dongle, you may need to restart the container in order for it to see the device.
See [Accessing-USB-Devices-In-Docker-without-using-privileged.html](http://marc.merlins.org/perso/linux/post_2018-12-20_Accessing-USB-Devices-In-Docker-_ttyUSB0_-dev-bus-usb-_-for-fastboot_-adb_-without-using-privileged.html)
