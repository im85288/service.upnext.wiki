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

The choice is yours, the `play_info` data is what gets [[returned|Responding to play]] to your add-on when playback is requested.