##Setup blocking of Reddit, allowing it for 30 minutes a day

Firstly, create a `reddit.json` file in `/etc/overseer/activities` with the following content:
````json
{
	"Limit":"30M"
}
````
You can change the `30M` to any time you desire, with the following format: `<number><unit>`
where `unit` is always has to be one of following: `sSmMhH`

Secondly, create the following scripts:

`/etc/overseer/scripts/enable/reddit` to remove Reddit from Pihole's blacklist
```shell script
#!/usr/bin/bash
pihole --wild -d reddit.com
```


`/etc/overseer/scripts/disable/reddit` to add Reddit to Pihole's blacklist
```shell script
#!/usr/bin/bash
pihole --wild reddit.com
```

`/etc/overseer/scripts/managers/reddit` to detect if Reddit is being used
```shell script
#!/usr/bin/bash
tail -n 40 /run/log/pihole/pihole.log | grep -Ei "reddit"
```