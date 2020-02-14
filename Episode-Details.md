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