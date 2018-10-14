At some point the up next addon will send a message instructing your addon to react to the play-info data that was supplied in the [required data](https://github.com/im85288/service.upnext/wiki/Data-to-Send)

```AddonSignals.registerSlot('upnextprovider', 'upnext_data', self.addon_data_received)```