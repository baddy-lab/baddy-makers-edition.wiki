# Baddy app V3

this is the wiki for the V3 of Baddy's App you will find here specification about Baddy's endpoint and configuration and various info about the app

this wiki covers firmware V1, and V2 and the android / ios app in V3.x.x

## Generic information

Baddy network configuration, yo

### V1
ip: 192.168.1.2

### V2
ip: baddy.local
ssid: Client-BADDY

## api calls

most of the api expect a json object, passed as the first url param value, using URI encoding, unless the api description state otherwise (see /network)

## Endpoints list

- [/sequence][1]
- [/set_play_mode][2]
- [/network][3]
- [/status][4]
- [/set_speed][5]
- [/config][6]
- [/format_file_system][7]
- [/playmodedump][8]
- [/retainer_up][9]
- [/retainer_down][10]
- [/switch_forward][11]
- [/switch_backward][12]

## Wiki features

[Bitbucket documentation](https://confluence.atlassian.com/x/FA4zDQ) has more information about using a wiki.

You can check out the source of this page to see how that's done, and make sure to bookmark [the vast library of Pygment lexers][lexers], we accept the 'short name' or the 'mimetype' of anything in there.
[lexers]: http://pygments.org/docs/lexers/

[1]: /baddyteam/go-baddy-v3/wiki/Sequence
[2]: /baddyteam/go-baddy-v3/wiki/SetPlaymode
[3]: /baddyteam/go-baddy-v3/wiki/Network
[4]: /baddyteam/go-baddy-v3/wiki/Status
[5]: /baddyteam/go-baddy-v3/wiki/set_speed
[6]: /baddyteam/go-baddy-v3/wiki/config
[7]: /baddyteam/go-baddy-v3/wiki/format_file_system
[8]: /baddyteam/go-baddy-v3/wiki/Playmodedump
[9]: /baddyteam/go-baddy-v3/wiki/retainer_up
[10]: /baddyteam/go-baddy-v3/wiki/retainer_down
[11]: /baddyteam/go-baddy-v3/wiki/switch_forward
[12]: /baddyteam/go-baddy-v3/wiki/switch_backward