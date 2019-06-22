# Config endpoint 
endpoint: /config

Enables to both, test motor speed values (makes motors spin at required speeds), and fire single shuttlecocks

#### config json object sample
```json
{
    "Type": "FIRE",
    "TestSpeeds": [845,920]

}
```
- If Type is "FIRE" will make BADDY fire a shuttlecock (unitary shot)
- TestSpeeds is a couple of Left motor Speed and Right motor Speed. BADDY motors will spin at the required speeds. Below 830, motor will stop, above 1350, motor speed can damage your BADDY.