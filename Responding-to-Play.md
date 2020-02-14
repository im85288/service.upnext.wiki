*This only applies to an implementation using `play_info`, not when using `play_url`.

At some point the up next addon will send a message instructing your addon to react to the [[play-info]] data that was supplied in the [[required data|Data to Send]]

This addon will append the string **play_action** to the [[source_id|Addon Identifier]] that was used when [[sending|Data to Send]] the up next data across. This assures the method name called is unique between addons. 

So with the example we used earlier we would end up with **plugin.video.random_play_action**

Your addon should register a listener to this event by doing something along the lines of:

```python
AddonSignals.registerSlot('upnextprovider', 'plugin.video.random_play_action', self.play_action)
```

Where the **first** parameter must be _upnextprovider_ and the **second** parameter must be the string identified above

Your `play_action` method will have the [[data|Play-Info]] sent from the up next addon and be called when it's time to play the episode, eg.

```python
def play_action(self, data):
```

Once the data is received playback of the next episode can proceed normally by getting the item_id, for example:

```python
play_id = data['item_id']
```