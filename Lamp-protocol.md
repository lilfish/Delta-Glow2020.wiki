# Lamp protocol

On this page you'll learn how the lamp can be controlled using a byte array.  The byte array is send over a UDP socket. You can read more about how to connect with the lamp [here](www.google.com)

# The byte array

The byte array consists of integer numbers. For the lamp color we send a integer number between 0 and 255. For the dimming effect we send a intiger number between 0 and 16.

The full lamp contains 38 smaller lamps. Each smaller lamp can read 10 bytes values to control it. The lamp also has 3 'fake' smaller lamps which can be used when a real smaller lamps breaks. In total you'll have an array container 41 times 10 byte arrays (410 in full length)

# One smaller lamp

Down here you see a table which represents one part of the full byte array. 

| position| controls | value |
| ------ | ------ |  ------ |
| 0 | red dim| 0 - 16 |
| 1 | red color | 0 - 255 |
| 2 | green dim | 0 - 16 |
| 3 | green color | 0 - 255 |
| 4 | blue dim | 0 - 16 |
| 5 | blue color | 0 - 255 |
| 6 | warm white dim | 0 - 16 |
| 7 | warm white color | 0 - 255 |
| 8 | cold white dim | 0 - 16 |
| 9 | cold white color | 0 - 255 |

# Python example

Down here you can see a python example on how this works.

Here we prepare the array to put red on on each smaller lamp:

```python
import socket
import sys
import time 

array = []
counter = 0
# prepare bite array
for i in range(410):
    if counter == 0:
        # red dim 16
        array.append(16)
    elif counter == 1:
        #  red 255
        array.append(255)
    elif counter == 2:
        # green dim 16
        array.append(0)
    elif counter == 3:
        # green 0 255
        array.append(0)
    elif counter == 4:
        # blue dim 16
        array.append(0)
    elif counter == 5:
        # blue 0 255
        array.append(0)
    elif counter == 6:
        # warm white dim 16
        array.append(0)
    elif counter == 7:
        # warm white 0 255
        array.append(0)
    elif counter == 8:
        # cold white dim 16
        array.append(0)
    elif counter == 9:
        # cold white 0 255
        array.append(0)
        counter = -1
    counter = counter + 1

```

After preparing the array and filling it with integers we can convert the int array to an byte array doing this:

```python
data = bytearray(array)
```

After that we can send the array using a UDP socket:

```python
HOST = '192.168.4.204'  # Standard loopback interface address (localhost)
PORT = 4210 # Port of the philips lamp

print("UDP target IP: %s" % HOST)
print("UDP target port: %s" % PORT)

try:
    sock = socket.socket(socket.AF_INET, # Internet
                        socket.SOCK_DGRAM) # UDP
    sock.sendto(data, (HOST, PORT))
except:
    print("Unexpected error:", sys.exc_info()[0])
```

That's it. If you send this byte array to the lamp, you'll see every light turning a full red color.

