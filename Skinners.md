There are four skin xml files **script-upnext-upnext.xml**, **script-upnext-upnext-simple.xml**, **script-upnext-stillwatching.xml** and **script-upnext-stillwatching-simple.xml** located in default/1080i/ 

Simply copy the versions you want to adjust to your skin folder and adjust it how you like it.

To assist with skinning there is a **developer mode** setting in the settings which will show the selected window (up next/stillwatching) immediately upon playback (showing simple/fancy from the settings) using the currently playing episode  and will simply close when any of the buttons are pressed.

The simple versions are shown when the corresponding setting is selected by the user on the addon settings 
  
      - script-upnext-upnext.xml and script-upnext-upnext-simple.xml
          - 3012 - Watch Now Button
          - 3013 - Cancel Button
          
      - script-upnext-stillwatching.xml and script-upnext-stillwatching-simple.xml
          - 4012 - Continue Watching Button
          - 4013 - Cancel Button
          
      - Various Window Propertys are available including
          - Window.Property(fanart) - tvshow fanart
          - Window.Property(clearlogo) - tvshow clearlogo
          - Window.Property(clearart) - tvshow banner
          - Window.Property(landscape) - tvshow landscape
          - Window.Property(poster) - tvshow poster
          - Window.Property(thumb) - thumb
          - Window.Property(plot) - episode plot
          - Window.Property(tvshowtitle) - episode tvshow title
          - Window.Property(title) - episode title
          - Window.Property(season) - episode season number
          - Window.Property(episode) - episode episode number
          - Window.Property(year) - episode preimiered year
          - Window.Property(rating) - episode rating
          - Window.Property(seasonepisode) - season/episode
          - Window.Property(playcount) - playcount       