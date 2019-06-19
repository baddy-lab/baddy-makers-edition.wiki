# Format_file_system endpoint 
endpoint: /format_file_system

this endpoint will format BADDY filesystem, which will reset all configuration values (ssid and password, motor speeds configurations, retainer and switch max and min positions), it requires no argument 

#### response when successful is 200 OK with newly formatted json config object dump

```json

    "SpeedProfile"= [ 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16],
    "SpeedfloorProfile"= [ 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16],
    "SpeedbuddyProfile"= [ 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16], 
    "RetainerProfile"= [ 0, 1],
    "SwitchProfile" = [ 0, 1]

```