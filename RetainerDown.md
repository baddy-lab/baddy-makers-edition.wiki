# retainer_down endpoint 
endpoint: /retainer_down

this endpoint will lower BADDY's retainer absolute's position  (retainer machanics will move 3 degrees down). This new absolute's position parameters will be automatically updated and saved into BADDY file system. 

this endpoint is taking no parameters

#### sample call
```
http://${baseUrl}/retainer_down
```

where baseUrl is baddy ip

As a result, the return code shall be 200OK