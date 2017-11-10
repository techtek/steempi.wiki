<h2>SteemPi Installation instructions for Orangi Pi 
(H3 boards, Orange pi pc plus, orange pi pc, orange pi one, orange pi zero plus 2, and possibly other H3 Soc boards)</h2>
<br>


<h3>Step 1: Operating system</h3>

Install the latest version of Armbian on your SD card with `Win32diskimager`

<code>https://www.armbian.com/download/</code>

<code>https://sourceforge.net/projects/win32diskimager/<code>

- Connect a keyboard and mouse to your board.
- Boot the system, follow the easy steps on the screen and the system will boot to the dektop
- Connect to your home network and the internet (Wifi or cable)
<br>
<br>


<h3>Step 2: SteemPi Installation</h3>

- Install Apache and PHP7, open a terminal and copy and paste the following commands: <code>sudo apt-get update</code> and install with the command <code>sudo apt-get install apache2 php7.0 libapache2-mod-php7.0</code> 
- Test the Apache websserver by opening a browser and type in the IP of your board, it should show a "it works" page. 
- #If the test went ok you can delete the index file from /var/www/html/ open the directory by using the command <code>cd /var/www/html/</code> and to remove, <code>sudo rm index.html</code> 

- Clone the SteemPi project files to your Pi <code>cd /var/www/</code> and to clone it into the root html folder use the command, <code>sudo git clone https://github.com/techtek/steempi.git html</code>

The Webinterface is done!, Open the IP address of your board in a browser and you should see the SteemPi webinterface.
<br>
<br>


<h3>Step 3: Steemit LED light notifications</h3>

- Install wiringpi library to be able to control the GPIO pins with the following commands <code>cd</code> and the command <code>git clone https://github.com/zhaolei/WiringOP.git -b h3</code> to install

`cd WiringOP`
`chmod +x ./build`
`sudo ./build`


- Connect a LED (+) to physical Pin 12 on the header of your Orange Pi board and the other end to ground pin (pin39) 
<code>gpio readall</code> to double check the pin out diagram.

(and you should solder the correct resistor to the LED. it works without one, no problems so far but you may damage the board if you dont use one.)
- Make ledscript-orangepi-h3soc.sh executable, <code>cd /var/www/html/ledscript/</code> and use the command <code>sudo chmod u+x ledscript-orangepi-h3soc.sh</code> 
- To run the script manualy: <code>cd /var/www/html/ledscript/</code> and to run it, <code>sudo ./ledscript-orangepi-h3soc.sh</code> The LED should blink one time because it detected change.

You can test if it is working by making a reply on my Steemit account <code>http://steemit.com/@techtek</code> 
This way you can test if your LED lights up, and it's a way to let me know you installed SteemPi.   

If the LED lights up, change <code>@techtek</code> in the script, to watch your account for updates to do this, use the commands:
<code>cd /var/www/html/ledscript/</code> and to edit use the command <code>sudo nano ledscript-orangepi-h3soc.sh</code> edit the username <code>@techtek</code> to your username in the URL and exit and save with, ctrl+x

To make ledscript-orangepi-h3soc.sh boot on startup, <code>sudo nano /etc/rc.local</code> add in this file before exit 0 this line <code>/var/www/html/ledscript/./ledscript-orangepi-h3soc.sh</code>
and exit and save with, ctrl+x

<br>

Additionally you could add this to rc.local to start SteemPi on each boot <code>DISPLAY=:0 chromium-browser --incognito --kiosk http://localhost/ </code>

<code>sudo nano /etc/rc.local</code>


Also add to rc.local 

<code>gpio mode 0 out</code>
<code>gpio mode 1 out</code>
<code>gpio mode 2 out</code>

To make the GPIO(led) ports output ports


<br>
<br>



<h1>Everything is now ready to use!</h1>

(When loading the interface local on the Pi it can be slow because of the auto-play of the 2 video feeds, you can fix this by disabling the <code>autoplay</code> function in <code>index.php</code>)
<br>
<br>
<br>

If you make changes to the SteemPi project, please do share them back to the SteemPi project so others can use those functionalities as well.

https://github.com/techtek/steempi

https://steemit.com/@techtek

https://steemit.com/@dehenne   

Please support the makers of the services that are integrated into SteemPi.

If you have a service or functionality you want to integrate, you could help by writing a custom code for your service that can be implemented in the SteemPi web interface.


