##Setup blocking of YouTube, allowing it for 30 minutes a day

Firstly, create a `youtube.json` file in `/etc/overseer/activities` with the following content:
````json
{
	"Limit":"30M"
}
````
You can change the `30M` to any time you desire, with the following format: `<number><unit>`
where `unit` is always has to be one of following: `sSmMhH`

Secondly, create the following scripts:

`/etc/overseer/scripts/enable/youtube` to remove YouTube from Pihole's blacklist
```shell script
#!/usr/bin/bash

pihole -w -nr youtube.com
pihole -w -nr www.youtube.com
pihole -w -nr youtubei.googleapis.com
pihole --wild -d -nr googlevideo.com

pihole restartdns
```


`/etc/overseer/scripts/disable/youtube` to add YouTube to Pihole's blacklist
```shell script
#!/usr/bin/bash

pihole -b -nr youtube.com
pihole -b -nr www.youtube.com
pihole -b -nr youtubei.googleapis.com
pihole --wild -nr googlevideo.com

pihole restartdns
```

`/etc/overseer/scripts/managers/youtube` to detect if YouTube is being used
```shell script
#!/usr/bin/bash
tail -n 40 /run/log/pihole/pihole.log | grep -Ei "youtube|googlevideo"
```