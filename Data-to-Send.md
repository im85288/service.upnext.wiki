The following data in json format should be sent to the up next addon preferably as soon as playback begins and at the very worst about 5 minutes before the end of playback. This information should only be sent when the current item being played is an episode and there is an episode to watch next for that tv show. 

The json object must contain three items, one called `current_episode` the other called `next_episode` (for details of the required fields see [episode details](https://github.com/im85288/service.upnext/wiki/Episode-Details)) and one for `play_info`. 

Below we would send `next_info` to the up next addon using Addon Signals.

The [play-info](https://github.com/im85288/service.upnext/wiki/Play-Info) key is what will be sent back to your addon and can contain any json

To do so simply call this line (best done onPlaybackStarted):

`AddonSignals.sendSignal("upnext_data", next_info, source_id="plugin.video.random")`

The [source_id](https://github.com/im85288/service.upnext/wiki/Addon-Identifier) key is what will be used to register via Addon Signals to [respond](https://github.com/im85288/service.upnext/wiki/Responding-to-Play) to play the next episode.

###### Notification Time (Optional)
Some addons may know exactly when the notification should be shown (eg. they are aware of when the credits start)
This notification time (in seconds before the end) can be sent across with the data.

`notification_time = 30` // popup will happen 30 seconds before the end of the current episode

For example (**all** keys are mandatory even if the values are empty)`

    current_episode = {}
    current_episode["episodeid"] = item_details.id
    current_episode["tvshowid"] = item_details.series_id
    current_episode["title"] = item_details.name
    current_episode["art"] = {}
    current_episode["art"]["tvshow.poster"] = item_details.art.get('tvshow.poster', '')
    current_episode["art"]["thumb"] = item_details.art.get('thumb', '')
    current_episode["art"]["tvshow.fanart"] = item_details.art.get('tvshow.fanart', '')
    current_episode["art"]["tvshow.landscape"] = item_details.art.get('tvshow.landscape', '')
    current_episode["art"]["tvshow.clearart"] = item_details.art.get('tvshow.clearart', '')
    current_episode["art"]["tvshow.clearlogo"] = item_details.art.get('tvshow.clearlogo', '')
    current_episode["plot"] = item_details.plot
    current_episode["showtitle"] = item_details.series_name
    current_episode["playcount"] = item_details.play_count
    current_episode["season"] = item_details.season_number
    current_episode["episode"] = item_details.episode_number
    current_episode["rating"] = item_details.critic_rating
    current_episode["firstaired"] = item_details.year
    current_episode["runtime"] = item_details.runtime // note this is optional

    next_episode = {}
    next_episode["episodeid"] = next_item_details.id
    next_episode["tvshowid"] = next_item_details.series_name
    next_episode["title"] = next_item_details.name
    next_episode["art"] = {}
    next_episode["art"]["tvshow.poster"] = next_item_details.art.get('tvshow.poster', '')
    next_episode["art"]["thumb"] = next_item_details.art.get('thumb', '')
    next_episode["art"]["tvshow.fanart"] = next_item_details.art.get('tvshow.fanart', '')
    next_episode["art"]["tvshow.landscape"] = next_item_details.art.get('tvshow.landscape', '')
    next_episode["art"]["tvshow.clearart"] = next_item_details.art.get('tvshow.clearart', '')
    next_episode["art"]["tvshow.clearlogo"] = next_item_details.art.get('tvshow.clearlogo', '')
    next_episode["plot"] = next_item_details.plot
    next_episode["showtitle"] = next_item_details.series_name
    next_episode["playcount"] = next_item_details.play_count
    next_episode["season"] = next_item_details.season_number
    next_episode["episode"] = next_item_details.episode_number
    next_episode["rating"] = next_item_details.critic_rating
    next_episode["firstaired"] = next_item_details.year
    next_episode["runtime"] = next_item_details.runtime // note this is optional
    
    play_info = {}
    play_info["item_id"] = next_item_details.id

    next_info = {
        "current_episode": current_episode,
        "next_episode": next_episode,
        "play_info": play_info,
        "notification_time": notification_time   // note this is optional
    }`