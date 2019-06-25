# switch_backward endpoint 
endpoint: /switch_backward

this endpoint will move BADDY's switch (also called trigger) absolute's position backward. This new absolute's position parameters will be automatically updated and saved into BADDY file system. 

this endpoint is taking no parameters

#### sample call
```
http://${baseUrl}/switch_backward
```

where baseUrl is baddy ip

As a result, the return code shall be 200OK