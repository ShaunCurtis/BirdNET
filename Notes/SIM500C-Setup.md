# Setting up the SIM800C GSM/GPRS HAT

1. Install the HAT on ths Pi.  There are no jumper changes,

2. Disable the serial terminal

Run
```
sudo raspi-config
```
The goto `Interface Options`  and `I6 Serial Port`

Choose:
 - `No` for "Would you like a loginshell to be accessiblw over serial"
 - `Yes` to "Would you like the serial port hardware to be enabled"

Reboot when you exit raspi-config.

3. Update all packages

```
sudo apt update
```

4. Install Minicom

```
sudo apt install minicom
```


```
sudo minicom -D /dev/serial0 -b 115200
```

ATI - information about the model
AT+GMM - gets the device
AT+COPS? - gets the current connection
AT+CFUN=0 - switches off
AT+CFUN=1 - switches back on
AT+CSQ - signal strength +10 at least
AT+COPS=? - gets all available networks
AT+CMGF=1 - text mode
AT+CMGL="ALL"
AT+CMGR=1 - read message 1
AT+CMGS="+447812735914" - send a message  - complklere with CTL-Z

