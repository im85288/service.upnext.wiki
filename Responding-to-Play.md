At some point the up next addon will send a message instructing your addon to react to the [play-info](https://github.com/im85288/service.upnext/wiki/Play-Info) data that was supplied in the [required data](https://github.com/im85288/service.upnext/wiki/Data-to-Send)

Your addon should register a listener to this event by doing something along the lines of:

```AddonSignals.registerSlot('addon.id', 'play_action', self.play_action)```

Your play_action method will have the data sent from the up next addon and be called when it's time to play the episode, eg.

```def play_action(self, data):```

Once the data is received playback of the next episode can proceed.