# Configure Wireless Security
## Configure a wireless router for a home network.

The default setting of a wireless router can easily be found by searching on the internet so the settings should be changed to prevent unauthorised access to your network.

The configuration of the wireless router in Packet Tracer can provide an example of the interface. The interface varies greatly depending on the model and manufacturer of a wireless router.

## Basic Security Settings
## Step 1

- From the PC, open a web browser from the Desktop and navigate to 192.168.0.1 to access the Home Net wireless router.
- Log in to the router using admin as the username and password.
- After logging in successfully, click Administration > Management.
- Modify the router password to a stronger one. Change the password to aC0mpAny3. Note that the new password has 8 characters with upper and lower-case digits and some of the vowels have been changed to numbers. Click Save Settings at the bottom of that screen.
- Log into the router with the new password. Click OK. Click Continue to access the configuration page again.

## Step 2

For security reasons, remote management, for example access from outside the local network, should be disabled.

- Check the current status of remote management on the wireless router. Select Administration> Remote Access. At this time, remote management is enabled.
- Select the Hacker PC and navigate to 192.31.7.100 from the web browser. You should be presented with the request for a user name and a password. Enter the credentials of admin and the password aC0mpAny3 and you should be able to access the wireless router configuration page. Close the web browser when done.
- Return to the PC and log into the configuration page of the Home Net wireless router as needed to disable Remote Management. (Administration > Management) Select Disabled and click Save Settings. Click Continue.
- Return to the Hacker PC and navigate to 192.31.7.100. You should no longer be able to the Home Net wireless router remotely.

## Configure wireless security on the wireless router
## Step 1

- While log into the Home Net wireless router from the PC, click Wireless and modify the SSID name to aCompany.
- For SSID Broadcast and click Disabled. Click Save Settings to continue.

## Step 2
Configure WPA2 security on the wireless router
- Return to the PC and log into the configuration page of the Home Net wireless router as needed.
- Select Wireless > Wireless Security.
- Change Security Mode to WPA2 Personal. AES is currently the strongest encryption protocol available. Leave it selected.
- Configure the passphrase as aCompWiFi. Click Save Settings.

## Step 3
Configure Laptop as a wireless client.

## Step 4
Configure the Wireless Router to support MAC filtering.
- From the Desktop, click Command Prompt.
- At the prompt, enter ipconfig /all and take note of the IPv4 address and Physical (MAC) addresses for the Wireless0 Connection.
- Return to the PC and log into the configuration page of the Home Net wireless router as needed.
- Navigate to Wireless > Wireless MAC Filter.
- Under the Access Resolution heading, select Enabled and Permit PCs listed below to access wireless network.
- Enter the MAC address for the Wireless0 connection on Laptop in the MAC 01: field. Notice the MAC address must be in the XX:XX:XX:XX:XX:XX format. Click Save Settings and click Continue to return to the configuration page.
- Reconnect Laptop to the wireless network. (Laptop > click PC Wireless > Profile > select aCompany > click Connect if necessary.)

## Step 5
Test the MAC filtering of the Wireless Router




