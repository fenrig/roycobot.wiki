# Linux device
> /dev/ttyUSB0

met een baudrate van 38400

# Commando's
'm\r' show menu

'p\r' power on test

't\r' LED test

'v\r' voltage sensor test

'g [0 open/1close]\r' servo open close 
> g 1

> g 2

'q left right\r' - speed left [-100;100] & speed right [-100;100]
> q 100 100

> q -100 -100

'u\r' read distance sensor

**vergeet de carriage return na elk commando niet (\r)**

# python2-pyserial
```python
#!/usr/bin/python2

import serial
import time
import signal
import sys

globalstop = False

def signal_handler(signal, frame):
	print("ctrl+c")
	ser.close()
	sys.exit(1)

def writetoserial(msg):
	print(msg)
	ser.write(msg)
	time.sleep(3)
	

signal.signal(signal.SIGINT, signal_handler)

openclose = [b'g 1\r', b'g 0\r']
#openclose = []
drivecmd = [b'q 100 100\r', b'q 0 0\r', b'q -100 100\r', b'q -100 -100\r', b'q 0 0\r']

ser = serial.Serial('/dev/ttyUSB0')
print("Used serial port: " + ser.name)
ser.baudrate = 38400
#ser.open()
if(ser.is_open == True):
	while True:
		for i in range(2):
			for cmd in openclose:
				writetoserial(cmd)
		for cmd in drivecmd:
			writetoserial(cmd)
	print("while end")
else:
	print("kan serialport niet openen")
	exit(1)

ser.close()
exit(0)
```