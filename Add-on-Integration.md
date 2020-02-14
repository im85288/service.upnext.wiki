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

# Data to send
The following data in JSON format should be sent to the Up Next add-on preferably as soon as playback begins.

This information should only be sent when the current item being played is an episode and there is an episode to watch next for that tv show.

The JSON object must contain three items:
- `current_episode`  *- information about the current episode being played*
- `next_episode` *- information about the next episode to be played, see [Episode Details](#episode-details)*
- `play_info` or `play_url` *- information on how to play the next episode*

And optionally one more item:
- `notification_time` or `notification_offset` *- influences the exact timing when to start the popup*

Below we would send `next_info` to the Up Next add-on, either using an internal implementation or using Addon Signals.
To do so simply call this line (best done `onPlaybackStarted`):

```python
AddonSignals.sendSignal('upnext_data', next_info, source_id='plugin.video.random')
```

Your add-on will then need to wait for this signal, and use the returned information to play the next episode.

The [source_id](#add-on-identifier) key is what will be used to register via Addon Signals to [respond](#responding-to-play) to play the next episode.


## Episode details
When sending information about the `current_episode` and `next_episode` to play the following structure must be provided

```python
current_item = dict(
    episodeid='12345',  # Unique episode id
    tvshowid='67890',   # Unique TV show id
    title='Lorem ipsum dolor sit amet',  # Episode title
    art={
        'thumb': 'https://link.to/episode/thumb',  # Episode thumb
        'tvshow.clearart': 'https://link.to/tvshow/clearart',  # TV show clearart
        'tvshow.clearlogo': 'https://link.to/tvshow/clearlogo',  # TV show clearlogo
        'tvshow.fanart': 'https://link.to/tvshow/fanart',  # TV show fanart
        'tvshow.landscape': 'https://link.to/tvshow/landscape',  # TV show landscape
        'tvshow.poster': 'https://link.to/tvshow/poster',  # TV show poster
    }
    season='1',  # Episode season
    episode='1',  # Episode episode
    showtitle='Foo bar',  # TV show title
    plot='Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.',  # Episode plot
    playcount=0,  # Number of times the episode was played
    rating=5,  # Episode rating
    firstaired='2020-02-14',  # Episode aired date
    runtime=2230,  # Total episode length in seconds (optional)
)
```

## `play_url` vs `play_info`
There are two ways to make Up Next initiate the next episode.

### `play_url`
This is by far the easiest way to initiate playing the next episode.

The URL provided here will be used to play the next episode.
Up Next will call this URL when the next episode is to be started.

### `play_info`
The `play_info` key is what will be sent back to your add-on and can contain any JSON.

## Play info
The `play_info` key should contain information that allows your addon to playback the next episode

That may be as simple as:

```python
play_info = dict(
    item_id=next_item_details.id,
)
```

Or more complicated such as:

```python
play_info = dict(
    item_id=next_item_details.id,
    auto_resume=False,
    force_transcode=False,
)
```

The choice is yours, the `play_info` data is what gets [returned](#responding-to-play) to your add-on when playback is requested.


### `notification_time` vs `notification_offset` *(optional)*
Some addons may know exactly when the notification should be shown (eg. they are aware of when the credits start)
This notification time (in seconds before the end) can be sent across with the data.

```python
notification_time = 30  # NOTE: Popup happens 30 seconds before the end of the current episode
```

In some cases the add-on has this information as an absolute offset in the video (e.g. Netflix), in that case you can do:

```python
notification_offset = 1643  # NOTE: Popup happens at 1643 seconds into the current episode
```

## Example

```python
next_info = dict(
    current_episode=dict(
        episodeid=item_details.id,
        tvshowid=item_details.series_id,
        title=item_details.name,
        art={
            'thumb': item_details.art.get('thumb', ''),
            'tvshow.clearart': item_details.art.get('tvshow.clearart', ''),
            'tvshow.clearlogo': item_details.art.get('tvshow.clearlogo', ''),
            'tvshow.fanart': item_details.art.get('tvshow.fanart', ''),
            'tvshow.landscape': item_details.art.get('tvshow.landscape', ''),
            'tvshow.poster': item_details.art.get('tvshow.poster', ''),
        },
        season=item_details.season_number,
        episode=item_details.episode_number,
        showtitle=item_details.series_name,
        plot=item_details.plot,
        playcount=item_details.play_count,
        rating=item_details.critic_rating,
        firstaired=item_details.year,
        runtime=item_details.runtime,  # NOTE: This is optional
    ),
    next_episode=dict(
        episodeid=next_item_details.id,
        tvshowid=next_item_details.series_name,
        title=next_item_details.name,
        art={
            'thumb': next_item_details.art.get('thumb', ''),
            'tvshow.clearart': next_item_details.art.get('tvshow.clearart', ''),
            'tvshow.clearlogo': next_item_details.art.get('tvshow.clearlogo', ''),
            'tvshow.fanart': next_item_details.art.get('tvshow.fanart', ''),
            'tvshow.landscape:': next_item_details.art.get('tvshow.landscape', ''),
            'tvshow.poster': next_item_details.art.get('tvshow.poster', ''),
        },
        season=next_item_details.season_number,
        episode=next_item_details.episode_number,
        showtitle=next_item_details.series_name,
        plot=next_item_details.plot,
        playcount=next_item_details.play_count,
        rating=next_item_details.critic_rating,
        firstaired=next_item_details.year,
        runtime=next_item_details.runtime,  # NOTE: This is optional
    ),
    # NOTE: You need to provide either `play_info` or `play_url`
    play_url='plugin://your.addon.id/play_item/' + item_id,
#    play_info=dict(
#        item_id=next_item_details.id,
#    ),
    notification_time=notification_time,  # NOTE: This is optional
#    notification_offset=notification_offset,
)
```

> NOTE: **All** keys are mandatory even if the values are empty!

## Add-on identifier
The ```source_id``` property that is sent with the send message to AddonSignals should be a unique id (for example the addon-id) that will subsequently be used to [respond](#responding-to-play) to calls to play the next episode.

A simple example would be: ```"plugin.video.random"```


## Responding to play (when using `play_info`)
*This only applies to an implementation using `play_info`, not when using `play_url`.

At some point the up next addon will send a message instructing your addon to react to the [[play-info]] data that was supplied in the [required data](#data-to-send).

This addon will append the string **play_action** to the [source_id](#addon-identifier) that was used when [sending](#data-to-send) the up next data across. This assures the method name called is unique between addons. 

So with the example we used earlier we would end up with **plugin.video.random_play_action**

Your addon should register a listener to this event by doing something along the lines of:

```python
AddonSignals.registerSlot('upnextprovider', 'plugin.video.random_play_action', self.play_action)
```

Where the **first** parameter must be _upnextprovider_ and the **second** parameter must be the string identified above

Your `play_action` method will have the [data](#play-info) sent from the up next addon and be called when it's time to play the episode, eg.

```python
def play_action(self, data):
```

Once the data is received playback of the next episode can proceed normally by getting the item_id, for example:

```python
play_id = data['item_id']
```