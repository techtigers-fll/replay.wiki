These steps work when using a MacBook, but have not been tried on a windows machine though it should work on Windows as well.
***
> 1. Pair the brick with the computer:
 - First make sure that your computer is discoverable via bluetooth.

[**EV3 Brick**]

 - Go to the the "Wireless and Networks" screen on the brick, and select "Bluetooth"
 - Make sure that Bluetooth is powered on, and visible, and then select "Start Scan".
 - You should see the computer show up on the list of devices
 - Select the device, and then select "Pair"
 - Use the default pin (or change it if you want)

[**Computer**]

 - Enter the pin from the previous step when prompted on your computer
 - You should see the device appear on your computer

[**EV3 Brick**]

 - Now, if you go back to "Wireless and Networks -> Bluetooth" and scroll down to the "Devices" section, you should see the computer name listed there

> 2. Connect to the brick from VS code

[**Computer**]

 - Launch VS code, and open up an EV3 project, and try to connect to the device

[**EV3 Brick**]

 - On the brick, go to "Wireless and Networks -> Bluetooth", and scroll down to the "Devices" section
 - Find your computer on the list, and select it
 - On the next page on the brick, select "Network Connection", and then select "Connect".

[**Computer**]

 - The device should appear in VS code. If you don't see it, click on "I don't see my device ...", and it should appear
 - Click on the device name within visual studio, and you should be able to connect to the brick

> Troubleshooting:
 - Sometimes - this is relatively infrequent - the device fails to connect over bluetooth. This usually happens when the team is trying to connect to the brick a few days after their previous work on the brick. What usually works for us is to turn off the brick (not reboot), and then start it up again. We have tried just rebooting the brick, but it has not worked. Powering off and then starting up again seems to do the trick.
***
