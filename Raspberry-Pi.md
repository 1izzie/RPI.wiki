**TO USE WIFI TETHERING:**

**On host machine:**
System->Network->Wired->Options->IPv4->Shared to other computers->Save  

**In terminal:**
ifconfig - note the host machine's IP address for eth(x)   
To get a list of the IP addresses:
nmap -sP 10.42.0.1/24 (ex.)
Ping the IP address that is not the host machine's to ensure it is connected
ssh into the pi:
ssh username@10.42.0.28 (ex.)

**On Raspberry Pi:**
open terminal
type:
vncserver
Once the server starts, connect to it from the hostmachine  

***NEED TO DO***
MAKE VNCSERVER AUTOSTART ON PI STARTUP


