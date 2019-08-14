##Setup blocking of Netflix, allowing it for 30 minutes a day

Firstly, create a `netflix.json` file in `/etc/overseer/activities` with the following content:
````json
{
	"Limit":"30M"
}
````
You can change the `30M` to any time you desire, with the following format: `<number><unit>`
where `unit` is always has to be one of following: `sSmMhH`

Secondly, create the following scripts:

`/etc/overseer/scripts/enable/netflix` to remove Netflix from Pihole's blacklist
```shell script
#!/usr/bin/bash

pihole --wild -d -nr netflix.com
pihole --wild -d -nr nflxvideo.net
pihole --wild -d -nr nflxso.net

pihole restartdns
```


`/etc/overseer/scripts/disable/netflix` to add Netflix to Pihole's blacklist
```shell script
#!/usr/bin/bash

pihole --wild -nr netflix.com
pihole --wild -nr nflxvideo.net
pihole --wild -nr nflxso.net

pihole restartdns
```

`/etc/overseer/scripts/managers/netflix` to detect if Netflix is being used
```shell script
#!/usr/bin/bash

tail -n 40 /run/log/pihole/pihole.log | grep -Ei "nflxvideo.net|netflix"
```