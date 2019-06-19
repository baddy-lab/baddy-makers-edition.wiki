# Set speed end point 
endpoint: /set_speed

This document describes the set_speed string that baddy expects to get to change motor's speeds configurations

## set_speed object
#### set speed json object sample

```json
{
    "PlayMode": "0",
    "Speeds": [845, 920, 890, 890, 920, 845, 900, 1050, 990, 990, 1050, 900, 1000, 1350, 1350, 1350, 1350, 1000]
}
```

__PlayMode__ get values from 0 to 2. 
__Speeds__ is a table that must include following attributes:

                // DROP SHOTS
                DROP_LEFT_SHOT_LEFT_MOTOR,DROP_LEFT_SHOT_RIGHT_MOTOR,
                DROP_CENTER_SHOT_LEFT_MOTOR,DROP_CENTER_SHOT_RIGHT_MOTOR,
                DROP_RIGHT_SHOT_LEFT_MOTOR,DROP_RIGHT_SHOT_RIGHT_MOTOR,
                //DRIVE SHOTS
                DRIVE_LEFT_SHOT_LEFT_MOTOR,DRIVE_LEFT_SHOT_RIGHT_MOTOR,
                DRIVE_CENTER_SHOT_LEFT_MOTOR,DRIVE_CENTER_SHOT_RIGHT_MOTOR,
                DRIVE_RIGHT_SHOT_LEFT_MOTOR,DRIVE_RIGHT_SHOT_RIGHT_MOTOR,
                //CLEAR SHOTS
                CLEAR_LEFT_SHOT_LEFT_MOTOR,CLEAR_LEFT_SHOT_RIGHT_MOTOR,
                CLEAR_CENTER_SHOT_LEFT_MOTOR,CLEAR_CENTER_SHOT_RIGHT_MOTOR,
                CLEAR_RIGHT_SHOT_LEFT_MOTOR,CLEAR_RIGHT_SHOT_RIGHT_MOTOR

- PlayMode 0 stands for BADDY on the floor
- PlayMode 1 stands for BADDY on tripod
- PlayMode 2 stands for BADDY BUDDY mode (using 2 BADDY on the same court
- Speeds get values from 830 to 1350. Value below 830 make motor stop, value above 1350 can damage wheels, at your own risk

#### set speed http request object sample
```
http://{baddy url}/set_speed?data=%7B%22PlayMode%22:0,%22Speeds%22:%5B800,800,1000,1000,900,900,750,1200,1200,1100,1100,1000,1000,900,900,1200,1100,950%5D%7D
```