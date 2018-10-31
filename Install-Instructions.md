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

**Public Demo**
I've also uploaded a copy of the website Here: [http://mattmakesstuff.x10host.com/](http://mattmakesstuff.x10host.com/) that you can use

You can change the ip or hostname of your raspberrypi the same way (If your raspberrypi's ip is 192.168.1.104) 

[http://mattmakesstuff.x10host.com/#192.168.1.104](http://mattmakesstuff.x10host.com/#192.168.1.104)

You can also use this link [http://mattmakesstuff.x10host.com/redir/](http://mattmakesstuff.x10host.com/redir/) to automatically change the rasbpyerrypi hostname/ip

[[Additional customization's|Additional-customization's]]