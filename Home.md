# Run Gateway on Synology Nas using Docker Gui
Normally, if you want to give a docker container access to a serial/usb device on a Synology Nas, you need to use SSH and run the container from the command line. The Synology Docker Gui does not include support for such access.

The following method uses a workaround to overcome this restriction.
## Install drivers
Open Control Panel and click on Info Center. Note the Model name.
Go to [http://www.jadahl.com/drivers_6.2/](http://www.jadahl.com/drivers_6.2/) and download the drivers for your model and unzip.
Go to Synology Package Center and click on Manual Install and select the UsbSerialDrivers***.spk file.
## Install docker
Find Docker in the Package Center and install it.
If you can't see Docker in the Package Center
## Download Gateway docker image
## Launch container without usb access (and without restart=true)
## Export settings
## Delete container
## Edit usb access (and restart=true) into settings
## Launch container using imported settings


