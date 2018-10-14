The ```play_info``` member of the current_episode and next_episode should contain information that allows your addon to playback that particular episode.

That may be as simple as:

```play_info = {}
   play_info["item_id"] = next_item_details.id```

Or more complicated such as:

```play_info = {}
   play_info["item_id"] = next_item_details.id
   play_info["auto_resume"] = False
   play_info["force_transcode"] = False```

The choice is yours, the play_info data is what gets [returned](https://github.com/im85288/service.upnext/wiki/Responding-to-Play) to your addon when playback is requested.