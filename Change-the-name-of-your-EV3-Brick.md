Here are the steps to change the name of your EV3 brick. This is really useful when working with more than one robot, or if there are several robots within Bluetooth range of your computer (like at a competition).

1. Make sure that you have connected to the brick (via Bluetooth or USB cable) from inside Visual Studio Code
2. Right click on the device in Visual Studio, and select "Open SSH Terminal"
3. Open up the /etc/hostname file using your favorite editor (vi/nano). For example:
````sudo vi /etc/hostname````
4. When prompted for a password, type "maker"
5. The file should have a single line with the name of the brick (ev3dev). Change this to whatever you like
6. Save and exit the editor
7. Restart your brick
8. Now, when you connect via bluetooth, you will see the device advertise itself under the new name that you gave it



