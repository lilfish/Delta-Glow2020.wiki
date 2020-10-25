# Lamp protocol

On this page you'll learn how the lamp can be controlled using a byte array.  The byte array is send over a UDP socket. You can read more about how to connect with the lamp [here](www.google.com)

# The byte array

The byte array consists of integer numbers. For the lamp collor we send a integer number between 0 and 255. For the dimming effect we send a intiger number between 0 and 16.

The full lamp contains 38 smaller lamps. Each smaller lamp can read 10 bytes values to control it. The lamp also has 3 'fake' smaller lamps which can be used when a real smaller lamps breaks. In total you'll have an array container 41 times 10 byte arrays (410 in full length)

# One smaller lamp

Down here you see a table

| position| controls | value |
| ------ | ------ |  ------ |
| 0 | cell | cell |
| 0 | cell | cell |
| 0 | cell | cell |
| 0 | cell | cell |
| 0 | cell | cell |
| 0 | cell | cell |
| 0 | cell | cell |
| 0 | cell | cell |