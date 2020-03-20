To Access the Dev Server:

1. ssh to the server using the following command, replacing the username with your own.

`ssh -D 12345 USERNAME@73.198.70.162`

2. Upon entering your password and successfully signing in load your web browser of choice and adjust the settings to reflect those I state below. I will demonstrate how to create the proxy using Firefox.

* Navigate to Firefox > Preferences > Network Settings > Settings
* Select "Manual proxy configuration"
* replace "SOCKS Host" with 127.0.0.1 and "Port" with 12345
* Ensure SOCKS v5 is selected
* In the "No proxy for" section insert "localhost, 127.0.0.1"

3. Navigate to http://73.198.70.162/ in the URL and you should see a landing page.