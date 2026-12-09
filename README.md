# 3a.CREATION FOR ECHO CLIENT AND ECHO SERVER USING TCP SOCKETS
# AIM
To write a python program for creating Echo Client and Echo Server using TCP
Sockets Links.
## ALGORITHM:
1. Import the necessary modules in python
2. Create a socket connection to using the socket module.
3. Send message to the client and receive the message from the client using the Socket module in
 server .
4. Send and receive the message using the send function in socket.
## PROGRAM
### Server:
```
import socket

s = socket.socket()
s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
s.bind(('localhost', 8080))
s.listen(5)

print("Waiting for connection...")
c, addr = s.accept()

while True:
    data = c.recv(1024).decode()

    if not data or data.lower() == "exit":
        break

    c.send(data.encode())

c.close()
s.close()

```
### Client:
```
import socket

s = socket.socket()
s.connect(('localhost', 8080))

while True:
    msg = input("Client: ")
    s.send(msg.encode())

    if msg.lower() == "exit":
        break

    print("Server:", s.recv(1024).decode())

s.close()

```
## OUPUT
<img width="2880" height="1704" alt="image" src="https://github.com/user-attachments/assets/bf15f93f-0163-4480-9cdd-0a8cd79f1225" />

## RESULT
Thus, the python program for creating Echo Client and Echo Server using TCP Sockets Links 
was successfully created and executed.
