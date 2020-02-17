# Run Gateway on Synology Nas using Docker Gui
Normally, if you want to give a docker container access to a serial/usb device on a Synology Nas, you need to use SSH and run the container from the command line. The Synology Docker Gui does not include support for such access.

The following method uses a workaround to overcome this restriction.
## Install drivers
Open Control Panel and click on Info Center. Note the Model name.
Go to [http://www.jadahl.com/drivers_6.2/](http://www.jadahl.com/drivers_6.2/) and download the drivers for your model and unzip.
Go to Synology Package Center and click on Manual Install and select the UsbSerialDrivers***.spk file.
## Install docker
Find Docker in the Package Center and install it.
If you can't see Docker in the Package Center, does your Nas model have the word "play" at the end of it (e.g. DS416Play)?
If yes, go to the Synology Download Center: https://www.synology.com/en-us/support/download. From the device type, select 4-bay and for the model, select one which is similar to yours (for DS416Play this would be DS415+). Find Docker in the package list and download the spk file. Now go to the Package Center on your DS416Play and click the Manual Install button.
## Download Gateway docker image
## Launch container without usb access (and without restart=true)
## Export settings
## Delete container
## Edit usb access (and restart=true) into settings
## Launch container using imported settings


