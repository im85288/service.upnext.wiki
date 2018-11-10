At some point the up next addon will send a message instructing your addon to react to the [play-info](https://github.com/im85288/service.upnext/wiki/Play-Info) data that was supplied in the [required data](https://github.com/im85288/service.upnext/wiki/Data-to-Send)

This addon will append the string **play_action** to the [source_id](https://github.com/im85288/service.upnext/wiki/Addon-Identifier) that was used when [sending](https://github.com/im85288/service.upnext/wiki/Data-to-Send) the up next data across. This assures the method name called is unique between addons. 

So with the example we used earlier we would end up with **plugin.video.random_play_action**

Your addon should register a listener to this event by doing something along the lines of:

```AddonSignals.registerSlot('upnextprovider', 'plugin.video.random_play_action', self.play_action)```

Where the **first** parameter must be _upnextprovider_ and the **second** parameter must be the string identified above

Your play_action method will have the data (the [play info](https://github.com/im85288/service.upnext/wiki/Play-Info)) sent from the up next addon and be called when it's time to play the episode, eg.

```def play_action(self, data):```

Once the data is received playback of the next episode can proceed normally by getting the item_id, for example:

```play_id = data["item_id"]```