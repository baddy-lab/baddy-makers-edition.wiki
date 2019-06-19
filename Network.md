# Network endpoint 
endpoint: /network

this endpoint allows to change baddy ssid, if an invalid ssid / pass is provided, baddy will reboot in ap mode.

this endpoint is taking 2 params ```ssid``` and ```pwd``` ssid and passwords needs to be URI encoded

#### sample call
```
http://${baseUrl}/network?ssid=${encodeURI(apData.ssid)}&pwd=${encodeURI(apData.password)}
```

where baseUrl is baddy ip, sssid/pwd is the network ssidd/pwd