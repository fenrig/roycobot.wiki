# Rijden en visie script

commando's staan op lijn 50 bij de list **cmds** (bestaat uit een 2de list die bestaat uit commando en timeout)

Neemt foto's (in de huidige current working directory) **van 0.jpeg tot oneindig.jpeg**, maar stopt zodra de commando lijst (met bijhorende timeouts) is afgewerkt


Met behulp van volgend commando kunnen de fotos gekopieerd worden naar de computer waarop je werkt (client):
```
scp <user>@<adres (ip)>:<location on remote> <location on client>
scp alarm@192.168.1.12:driveandcapture/*.jpeg .
```

```python
# Import the parts we need from SimpleCV
from SimpleCV import Camera, VideoStream
 
# This import is just to create the video (if you want to do something meanwhile)
from multiprocessing import Process
 
# To give the correct name to the output file
import time
 
# Imports to treat command line arguments 
import sys
import getopt

import serial
import thread
import signal

globalstop = False

def signal_handler(signal, frame):
    globalstop = True
    return

def takepicture(cam):
	teller = 0
	while globalstop == False:
		img = cam.getImage()
		img.save( str(teller) + ".jpeg")
		teller = teller + 1
	cam.close()
	return
	
def writetoserial(ser, msg , timeout):
	print(msg)
	ser.write(msg)
	time.sleep(timeout)	
	return


if __name__ == '__main__':
	width = 640
	height = 480
	
	cam = Camera(0, prop_set={"width": width, "height": height})
	ser = serial.Serial('/dev/ttyUSB0')
	ser.baudrate = 38400
	
	
	signal.signal(signal.SIGINT, signal_handler)
	cmds = [[b'q 100 100\r', 10], [b'q -100 -100\r', 10]]
	thread.start_new_thread ( takepicture, (cam, ))
	for cmd,timeout in cmds:
		if globalstop:
			break
		writetoserial(ser, cmd, timeout)
	globalstop = True
	time.sleep(1)
	ser.close()
	exit(1)
```