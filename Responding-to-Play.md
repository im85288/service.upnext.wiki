At some point the up next addon will send a message instructing your addon to react to the [play-info](https://github.com/im85288/service.upnext/wiki/Play-Info) data that was supplied in the [required data](https://github.com/im85288/service.upnext/wiki/Data-to-Send)

Your addon should register a listener to this event by doing something along the lines of:

```AddonSignals.registerSlot('plugin.video.random', 'play_action', self.play_action)```

Where the **first** parameter must be the [addon identifier](https://github.com/im85288/service.upnext/wiki/Addon-Identifier) that was supplied in the [data to send](https://github.com/im85288/service.upnext/wiki/Data-to-Send) section.

Your play_action method will have the data (the [play info](https://github.com/im85288/service.upnext/wiki/Play-Info)) sent from the up next addon and be called when it's time to play the episode, eg.

```def play_action(self, data):```

Once the data is received playback of the next episode can proceed normally by getting the item_id, for example:

```play_id = data["item_id"]```