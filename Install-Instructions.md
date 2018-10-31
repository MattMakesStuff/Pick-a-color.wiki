**Setup Raspbian**

Install Raspbian OS (Download [here](https://www.raspberrypi.org/downloads/raspbian/) ) onto sd card 
Installation instructions: [https://www.raspberrypi.org/documentation/installation/installing-images/README.md](https://www.raspberrypi.org/documentation/installation/installing-images/README.md)

**Install neopixel library**

    sudo apt-get update
    sudo apt-get -y install build-essential python-dev git scons swig python-pip
    
    git clone https://github.com/jgarff/rpi_ws281x.git
    cd rpi_ws281x
    scons
    
    cd python
    sudo python setup.py install

**Get script files**

    cd /home/pi/
    wget https://raw.githubusercontent.com/MattMakesStuff/Pick-a-color/master/python/color_server.py
    wget https://raw.githubusercontent.com/MattMakesStuff/Pick-a-color/master/color_server_runner.sh

**Start python script manually**

    sudo python /home/pi/color_server.py

**Set python script to start on boot**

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

**Public Demo**
I've also uploaded a copy of the website Here: [http://mattmakesstuff.x10host.com/](http://mattmakesstuff.x10host.com/) that you can use

You can change the ip or hostname of your raspberrypi the same way (If your raspberrypi's ip is 192.168.1.104) 

[http://mattmakesstuff.x10host.com/#192.168.1.104](http://mattmakesstuff.x10host.com/#192.168.1.104)

You can also use this link [http://mattmakesstuff.x10host.com/redir/](http://mattmakesstuff.x10host.com/redir/) to automatically change the rasbpyerrypi hostname/ip