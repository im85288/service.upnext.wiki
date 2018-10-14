Other video addons that provide playback can take control of the up next episode by adhering to a few easy steps.

    * add an import to[Addon Signals](https://github.com/ruuk/script.module.addon.signals) to the addon.xml: ```<import addon="script.module.addon.signals" version="0.0.1"/>``` this allows the addons to communicate with each other (addon signals is in the official kodi repo so will always be available)

    * You will use addon signals to send the required data to this addon and respond when this addon instructs your addon to play the next episode.