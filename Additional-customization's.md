**Set python script to start on boot**

Download runner script

    cd /home/pi
    wget https://raw.githubusercontent.com/MattMakesStuff/Pick-a-color/master/color_server_runner.sh

Edit /etc/rc.local

    sudo nano /etc/rc.local

And add the following line:

    /bin/bash /home/pi/color_server_runner.sh &> /home/pi/color_server.log &

Then Exit with Ctrl+X (hit y to save changes, then enter)

**Copy the files in the website directory to another computer (or even website if you have one)**

You can download the zip Here: [https://github.com/MattMakesStuff/Pick-a-color/archive/master.zip](https://github.com/MattMakesStuff/Pick-a-color/archive/master.zip)

Unzip by rightclicking the zip file (should be named Pick-a-color-master.zip and be in your downloads folder), then selecting "Extract all"

Then open index.html in a browser (I used chrome)

**Change which raspberrypi is being targeted from the website**

You can update the ip or hostname of your raspberrypi in the webpage by either changing the source code on line 10

    // Change from
    var rpi = 'raspberrypi';
    // To
    var rpi = '192.168.1.104';

Or, you can just add #hostname or #ipaddress to the end of your url. For example:

When I doubleclick index.html on my computer, the url that comes up in chrome is:

    file:///C:/Users/username/Downloads/Pick-a-color-master/website/index.html

I can change the hostname, or ip address the webpage is sending the color data to, by adding "#192.168.1.104" to the url, and hitting "enter". Example:

    file:///C:/Users/username/Downloads/Pick-a-color-master/website/index.html#192.168.1.104