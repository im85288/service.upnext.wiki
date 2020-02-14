The following data in JSON format should be sent to the Up Next add-on preferably as soon as playback begins.

This information should only be sent when the current item being played is an episode and there is an episode to watch next for that tv show.

The JSON object must contain three items:
- `current_episode`  *- information about the current episode being played*
- `next_episode` *- information about the next episode to be played, see [[Episode Details]]*
- `play_info` or `play_url` *- information on how to play the next episode*

And optionally one more item:
- `notification_time` or `notification_offset` *- influences the exact timing when to start the popup*

Below we would send `next_info` to the Up Next add-on, either using an internal implementation or using Addon Signals.

## `play_url` vs `play_info`
There are two ways to make Up Next initiate the next episode.

### `play_url`
This is by far the easiest way to initiate playing the next episode.

The URL provided here will be used to play the next episode.
Up Next will call this URL when the next episode is to be started.

### `play_info`
The [[play_info|Play Info]] key is what will be sent back to your add-on and can contain any JSON.

To do so simply call this line (best done `onPlaybackStarted`):

```python
AddonSignals.sendSignal('upnext_data', next_info, source_id='plugin.video.random')
```

Your add-on will then need to wait for this signal, and use the returned information to play the next episode.


The [[source_id|Addon Identifier]] key is what will be used to register via Addon Signals to [[respond|Responding to Play]] to play the next episode.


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