# L2TP/IPSec VPN

In this server, we'll setup a L2TP/IPSec VPN. You will need to install a new Windows Server 2019 machine and add it to the domain. Additionally, you will need to setup a separate Windows 10 Machine so you can test the VPN Connectivity.

###  Routing and Remote Access Role.

We will need to install the `Routing and Remote Access` role. Select `Remote Access` in the `server roles` and select `DirectAccess and VPN (RAS)` in the `Role Services` and add the features. Then you can install it.

### Configuring L2TP/IPSec VPN

Open the `post-deployment configuration` and select `Deploy VPN only` and now you should be in the Routing and Remote Access console.

![image](https://user-images.githubusercontent.com/28829981/216452553-843b6043-7518-4e3d-b16e-d2570c8e9f78.png)

The red icon should be in front of the server name, which would mean that the VPN is not configured yet. You need to right click the server name and click `Configure and Enable Routing and Remote Access`. 

Select `Custom Configuration` and check `VPN Access`, hit `finish` and start the service. Now, the green icon should be in front of the hostname. 
![image](https://user-images.githubusercontent.com/28829981/216453719-58045ffc-725d-411a-b33f-5d89d04b5c44.png)

Now right click on the server name and go to `properties` and go to `Security` tab. We need to now setup the Preshared Key that'll be used for whoever wants to connect to the VPN. You can use a tool to generate a random Preshared Key.

> Store this key somewhere secure and make sure not to lose it!

In the `IPv4` tab if you have a DHCP server in your network then you can leave it to DHCP if not, you will have to enter a static address pool for devices that are using the VPN. Apply and save the changes.

### Configuring User Access

Open your Domain Controller and open `Users and Computers`. Select the users in which you want to give access to connect to the VPN and right click on their user. Go to their properties and under the `Dial In` tab and set the `Network Access Permission` to `Allow`. We're allowing the accounts access manually since there isn't a NPS setup on the network at the moment. 

> Additionally, make sure that ports 1701 TCP, 500 UDP and 4500 UDP are open, as these are the needed ports for L2TP over IPSEC.

### Testing VPN Functionality

Open the VPN windows settings and click on `Add a VPN Connection`.

In `VPN provider` select `Windows (built-in)`--> give the VPN a Connection name --> add the VPN server's IP address --> Under `VPN Type` select `L2TP/IPsec with pre-shared key` --> then enter the pre-shared key that you setup in the VPN server and click on save.

Now you should be able to connect to the VPN you just created.



