Here I'll probably put info before I format it properly into their own pages so you guys have something to work with way before "it looks nice" :) ofc feel free to add stuff here too, formatting doesn't matter as long as it's clear what you mean!

----

Channel discovery:
==================
The camera will respond to a UDP broadcast on the local LAN to port 32108 with a payload of 4 bytes : f1 30 00 00 The response will be sent as a unicast to the source port of the machine that sent the broadcast.
The source port in the response is then open to receive further UDP commands.
The source port used in the first command from the client is retained and used as destination for further responses.

E.g. If the camera IP were on 192.168.0.129 and your test machine on 192.168.0.50 then:

```
Source IP.      Source Port    Dest.IP.        Dest.Port      Payload          Means
192.168.0.50  : (any)       -> 192.168.0.255 : 32108 (fixed)  (f1 30 00 00)    What's your port?
192.168.0.129 : server_port -> 192.168.0.50. : (any)          (f1 41 00 ..)    Talk to me on "server_port"

192.168.0.50  : client_port -> 192.168.0.129 : server_port    (f1 d0 00 24 ..) This and further commands from "client_port"
192.168.0.129 : server_port -> 192.168.0.50  : client_port    (f1 d1 00 06 ..) Command acknowledged
...
192.168.0.129 : server_port -> 192.168.0.50  : client_port    (f1 d0 00 20 ..) Response sent
192.168.0.50  : client_port -> 192.168.0.129 : server_port    (f1 d0 00 24 ..) Response acknowledged
```

