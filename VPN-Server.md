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
