On this page you'll learn how the lamp can be controlled using a byte array.  The byte array is send over a UDP socket. You can read more about how to connect with the lamp [here](Lamp connection).

# Imports / "Socket" 

The only built in Python tool we need is "Socket", it basically makes it possible to send data to a specific IP-adress and port.

For more info / Official Python Docs: https://docs.python.org/3/library/socket.html 

```python
import socket
```


# Conncection Variables

In order to connect to the Right lamp(s) you need to define one or more IP adresses to connect to. Besides an IP-adress you need a specific port number where the lamps will check if data is send to them.

```python
HOST = '192.168.4.204'  #IP of the lamp
PORT = 4210 # Predefined Port the lamp listens to
```
Whether you try to connect to more than one lamp you can just define more values with the other IP-adresses.

_[Script with multiple connections / TO DO]_
```python
# TO DO
```

# Sending

_Important: Sending data will have to go through "UDP"_ -
This is because UDP does not recieve a response and will send the message anyway, normally you would like a secured connection but since everything is connected through a WLAN connection we jsut secured the network.

By using the socket tool we can send data to the pre defined IP and Port, sending data over the socket looks like this:

```python
try:
    sock = socket.socket(socket.AF_INET, # Internet
                        socket.SOCK_DGRAM) # UDP
    sock.sendto(bytearray(array), (HOST, PORT))
except:
    print("Unexpected error:", sys.exc_info()[0])

print("Done")
```