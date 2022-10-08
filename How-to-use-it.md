## dash.setup_credentials(dId,webhook_pass)

**Info**: With this you need to set up the credentials from the dashboard. 

* Use the **dId (String)** parameter to set the device id that the dashboard gave you.
* Use the **webhook_pass (String)** parameter to set the device password that the dashboard gave you.

for example:
```
dash.setup_credentials(12345, bEEXLfUvpX);
```
***
## dash.clear();

**Info**: This function causes the serial monitor to be cleaned. 

***
## dash.setup_ntp();

**Info**: This function is for setting the hourly usage. 

***
## dash.check_mqtt_connection();

**Info**: This function is for check constantly the mqtt protocol connection.

**NOTE**: It is important that it is in the **void loop**.
***
## dash.send_data_to_broker();

**Info**: This is a inner function of the library, is for send the data to the broker.

**NOTE**: It is important that it is in the **void loop**.

***
## dash.send_data(position, save, value)

**Info**: This function allows data to be sent to the platform. 

* Use the **position (int)** parameter to specify the widget position
* Use the **save (bool)** parameter if you need to save the data in the database
* Use the **value (String)** parameter to set the variable that you need to send.

for example:
```
dash.send_data(0, true, String(12.2));
```
***
## dash.map_data(position, save, lat, lng)

**Info**: This function allows geolocation data to be sent to the platform (only for the map widget). 

* Use the **position (int)** parameter to specify the widget position
* Use the **save (bool)** parameter if you need to save the data in the database
* Use the **lat (String)** parameter to set the latitude variable that you need to send.
* Use the **lng (String)** parameter to set the longitude variable that you need to send.

**NOTE**: The second parameter of the String is for the decimals that you need, remember that geolocation accuracy is important.

for example:
```
dash.map_data(2, true, String(latitude, 7), String(longitude, 7));
```
***
## dash.receive_data(position)

**Info**: This function is to receive data from the dashboard (with this you can make control: turn on a LED, motor, etc)

* Use the **position (int)** parameter to specify the widget position

for example:
```
 if (dash.receive_data(0) == "restart")
    {
        Serial.println("Restarting...");
        delay(2000);
        ESP.restart();
    }
```