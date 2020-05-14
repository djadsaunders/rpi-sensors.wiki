# RPI Sensors

This project collects data from sensors attached to a Raspberry Pi and sends to an MQTT broker where a Node.JS app is listening and exposing sensor values over HTTP.

In this example, we are collecting temperature and humidity values.

**Pre-requisites**

* Raspberry Pi Model B Rev. 2 (the board I have, other boards should work too)
* Basic temperature/humidity sensor attached to Raspberry Pi
* Python 3.8 installed on the Pi
* Node.JS version 11.15.0 installed on the server
* Mosquitto version 1.6.8 installed on the server

## Source Files

In the source you will find:

    /cabin-temp.py      // Script to run on the Pi to collect signals
    /mosquitto
        /main.js         // Node.JS script which connects to Mosquitto and exposes signals over HTTP
        /Dockerfile      // Dockerfile for a Mosquitto + Node.JS server

### On The RaspberryPi

To read sensor values, copy the script `cabin-temp.py` to the Raspberry Pi and run it, passing in the IP address of the server running the MQTT broker, e.g. `python cabin-temp.py server-ip`.

If the script is running correctly, you will see messages similar to the below:

    Sending signals to 192.168.1.101
    [press ctrl+c to end the script]
    Temp=17.6*C Humidity=38.6%
    Temp=17.2*C Humidity=42.9%
    Temp=17.2*C Humidity=43.1%
    Temp=17.2*C Humidity=43.0%

*Note: you may need to run the script as root in order to access the pins on the Pi (e.g. `sudo python cabin-temp.py`)*

**How it works..**

The file `cabin-temp.py` is a Python script which reads 2 values (temperature and humidity) from pin 4 every few seconds. The script uses the `Adafruit` library to access the GPIO pins on the Pi.

The script then connects to the MQTT broker on the server using the `paho` library and sends the temperature and humidity values to 2 topics.

### On the server

Mosquitto provides the MQTT broker in this case and needs to be running on the server.

I have installed Mosquitto as a service, running in the background. Default settings are used but you may find it useful to enable logging. This can be done by editing the conf file (`/etc/mosquitto/mosquito.conf` on Linux) and adding the line `log_type all`.

If logging is enabled, you can view the log file (`/var/log/mosquitto/mosquitto.log` on Linux) and you should see messages similar to:

    1589459913: Sending CONNACK to djad_mqtt (0, 0)
    1589459926: Received PUBLISH from djad_mqtt (d0, q0, r0, m0, 'cabin/temp', ... (18 bytes))
    1589459926: Received PUBLISH from djad_mqtt (d0, q0, r0, m0, 'cabin/humidity', ... (17 bytes))

Confirming that the MQTT broker is receiving data on the topic `djad_mqtt`.



A Node.JS app attaches as an MQTT client and exposes the URL `/temp` on port 9080. Hitting this URL will return the temperature value in a JSON object.

### Visualizing

I have used Node Red to show the value returned by the Node.JS app in a dashboard.

### Questions/To Do

* I cannot remember which server components are running on the command line and which run in Docker. There is a Docker file to run MQTT and the Node.JS app but not sure if it was used in the end.
* The Node.JS app only seems to read the temperature but this is odd as the dashboard was definitely showing temperature and humidity. Could be that the app is out of date?

