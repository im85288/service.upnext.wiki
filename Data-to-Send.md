The following data in JSON format should be sent to the Up Next add-on preferably as soon as playback begins.

This information should only be sent when the current item being played is an episode and there is an episode to watch next for that tv show.

The JSON object must contain three items, one called `current_episode` the other called `next_episode` (for details of the required fields see [[Episode Details]] and one for `play_info` or `play_url`. 

Below we would send `next_info` to the Up Next add-on, either using an internal implementation or using Addon Signals.

The [[play_info|Play Info]] key is what will be sent back to your addon and can contain any JSON.

To do so simply call this line (best done `onPlaybackStarted`):

```python
AddonSignals.sendSignal('upnext_data', next_info, source_id='plugin.video.random')
```

The [[source_id|Addon Identifier]] key is what will be used to register via Addon Signals to [[respond|Responding to Play]] to play the next episode.


#### Notification Time (Optional)
Some addons may know exactly when the notification should be shown (eg. they are aware of when the credits start)
This notification time (in seconds before the end) can be sent across with the data.

```python
notification_time = 30  # NOTE: Popup will happen 30 seconds before the end of the current episode
```

### Example

```python
next_info = dict(
    current_episode=dict(
        episodeid=item_details.id,
        tvshowid=item_details.series_id,
        title=item_details.name,
        art={
            'tvshow.poster': item_details.art.get('tvshow.poster', ''),
            'thumb': item_details.art.get('thumb', ''),
            'tvshow.fanart': item_details.art.get('tvshow.fanart', ''),
            'tvshow.landscape': item_details.art.get('tvshow.landscape', ''),
            'tvshow.clearart': item_details.art.get('tvshow.clearart', ''),
            'tvshow.clearlogo': item_details.art.get('tvshow.clearlogo', ''),
        },
        plot=item_details.plot,
        showtitle=item_details.series_name,
        playcount=item_details.play_count,
        season=item_details.season_number,
        episode=item_details.episode_number,
        rating=item_details.critic_rating,
        firstaired=item_details.year,
        runtime=item_details.runtime,  # NOTE: This is optional
    ),
    next_episode=dict(
        episodeid=next_item_details.id,
        tvshowid=next_item_details.series_name,
        title=next_item_details.name,
        art={
            'tvshow.poster': next_item_details.art.get('tvshow.poster', ''),
            'thumb': next_item_details.art.get('thumb', ''),
            'tvshow.fanart': next_item_details.art.get('tvshow.fanart', ''),
            'tvshow.landscape:': next_item_details.art.get('tvshow.landscape', ''),
            'tvshow.clearart': next_item_details.art.get('tvshow.clearart', ''),
            'tvshow.clearlogo': next_item_details.art.get('tvshow.clearlogo', ''),
        },
        plot=next_item_details.plot,
        showtitle=next_item_details.series_name,
        playcount=next_item_details.play_count,
        season=next_item_details.season_number,
        episode=next_item_details.episode_number,
        rating=next_item_details.critic_rating,
        firstaired=next_item_details.year,
        runtime=next_item_details.runtime,  # NOTE: This is optional
    ),
# NOTE: You need to provide either `play_info` or `play_url`
#    play_info=dict(
#        item_id=next_item_details.id,
#    ),
    play_url='plugin://your.addon.id/play_item/' + item_id,
    notification_time=notification_time,  # NOTE: This is optional
)
```

> NOTE: **All** keys are mandatory even if the values are empty!