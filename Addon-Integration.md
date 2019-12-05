Other video addons that provide playback of episodes can take control of the up next episode by adhering to a few easy steps.

1. Add an import to [Addon Signals](https://github.com/ruuk/script.module.addon.signals) to your addon.xml: ```<import addon="script.module.addon.signals" version="0.0.1"/>``` this allows the addons to communicate with each other (addon signals is in the official kodi repo so will always be available)

2. You will use addon signals to send the [required data](https://github.com/im85288/service.upnext/wiki/Data-to-Send) to this addon and [respond](https://github.com/im85288/service.upnext/wiki/Responding-to-Play) when this addon instructs your addon to play the next episode.

That complete's the integration! Be sure to update us if your addon supports up next and it will be added to the [list](https://github.com/im85288/service.upnext/wiki/Video-Addons-with-Integration).

> NOTE: The use of Addon Signals is optional, for developers who do not want to use it they can set up the monitoring of messages internally in their addon (for examples see the source code)