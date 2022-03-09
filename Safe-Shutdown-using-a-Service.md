# What is a service?
A service is a program that runs in the background, without the expectation of user interaction. It may start at boot, or at some other point, and there are many running on your Raspberry Pi already without you even knowing. This guide will outline how to migrate from using rc.local to execute the python script, to using a service. This adds another layer of reliability, as well as allowing for more options as to when the scipt runs. Thanks to BlueWave Forum user sjp770 for the below instructions:

# How do I create a service?
Firstly, create your CarPiHat.py script as outlined in the quick start guide here:

[Quick Start Guide](https://github.com/gecko242/CarPiHat/wiki/Quick-Start-Guide)

Then, make the script executable by issuing the following command:

`chmod +x /home/pi/carPiHat.py`

Now, create our service file:

`sudo nano /etc/systemd/system/carpihat.service`

And add the following lines:
```
[Unit]
Description=CarPiHat initialisation

[Service]
Type=simple

ExecStart=/usr/bin/python3 /home/pi/carPiHat.py

[Install]
WantedBy=multi-user.target
```
This creates the service, assigns a description, and tells it which file to point to, and how to execute it.

Now, we need to issue the following commands to enable our service. This will start our new service, and print the status of it once running:
```
sudo systemctl deamon-reload
sudo systemctl enable carpihat.service
sudo systemctl start carpihat.service
sudo systemctl status carpihat.service
```
And that's it! You can test the script by removing power to the switched 12V pin (IGN) whilst the service is running, and check that the Pi shuts down as expected. 