# Introduction
Other video add-ons that provide playback of episodes can take control of the **Up Next** add-on by adhering to just one or two easy steps.

1. On playback, send a notification:
    - as sender `plugin.video.addon.SIGNAL` (where `plugin.video.addon` is the ID of your add-on)
    - as message use `upnext_data`
    - as data use a base64-encoded dictionary that includes:
        - information about the current episode (`current_episode`)
        - information about the next episode (`next_episode`)
        - a callback to start playing the next episode
          - either a dictionary (`play_info`) we send back as-is to the calling add-on
          - or a plugin URL (`play_url`) we call for starting playback immediately
        - optionally a `notification_time` or `notification_offset`

2. During playback, **wait for a notification** from Up Next to start playing the next episode.
   *(Only needed in case of `play_info` callback, not when using `play_url` callback)*

That completes the integration!

> NOTE: The use of **Addon Signals** for communication is optional, for developers who prefer to implement this themselves look at the [[example source code]].

Let us know when your add-on supports **Up Next** so we can add it to [[our list|Stakeholders]].