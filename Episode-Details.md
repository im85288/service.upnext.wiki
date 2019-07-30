When sending information about the `current_episode` and `next_episode` to play the following structure must be provided

``   current_item = {}
    current_item["episodeid"] = episode id
    current_item["tvshowid"] = tv show id
    current_item["title"] = episode title
    current_item["art"] = {}
    current_item["art"]["tvshow.poster"] = tvshow poster
    current_item["art"]["thumb"] = episode thumb
    current_item["art"]["tvshow.fanart"] = tvshow fanart
    current_item["art"]["tvshow.landscape"] = tvshow landscape
    current_item["art"]["tvshow.clearart"] = tvshow clearart
    current_item["art"]["tvshow.clearlogo"] = tvshow clearlogo
    current_item["plot"] = episode plot
    current_item["showtitle"] = tvshow title
    current_item["playcount"] = number of plays
    current_item["season"] = episode season number
    current_item["episode"] = episode episode number
    current_item["rating"] = episode rating
    current_item["firstaired"] = episode aired date
    current_item["runtime"] = runtime in seconds of the episode``