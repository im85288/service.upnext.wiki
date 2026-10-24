There are five skin xml files

1. [script-upnext-upnext.xml](https://github.com/im85288/service.upnext/blob/master/resources/skins/default/1080i/script-upnext-upnext.xml)
2. [script-upnext-upnext-simple.xml](https://github.com/im85288/service.upnext/blob/master/resources/skins/default/1080i/script-upnext-upnext-simple.xml)
3. [script-upnext-stillwatching.xml](https://github.com/im85288/service.upnext/blob/master/resources/skins/default/1080i/script-upnext-stillwatching.xml)
4. [script-upnext-stillwatching-simple.xml](https://github.com/im85288/service.upnext/blob/master/resources/skins/default/1080i/script-upnext-stillwatching-simple.xml)
5. [script-upnext-skip.xml](https://github.com/im85288/service.upnext/blob/master/resources/skins/default/1080i/script-upnext-skip.xml) *(Skip intro / Skip recap button, from v1.3.0)*

Simply copy the versions you want to adjust to your skin folder and adjust it how you like it.

To assist with skinning there is a **developer mode** setting in the settings which will show the selected window (up next/upnextsimple/stillwatching/stillwatchingsimple) immediately upon playback of any media using dummy data (Game of Thrones) and will simply close when any of the buttons are pressed.

###### Developer Mode Settings
![](https://github.com/im85288/service.upnext/blob/master/resources/media/upnext-developer.jpg)

The simple versions are shown when the corresponding setting is selected by the user in the addon settings

When any of the windows are showing the following window home property will be filled and emptied when it is not showing: `Window(home).Property(service.upnext.dialog)`

* `script-upnext-upnext.xml` and `script-upnext-upnext-simple.xml`
    * 3012 - Watch Now Button
    * 3013 - Cancel Button
    * 3014 - Progress Control Timer Countdown
          
* `script-upnext-stillwatching.xml` and `script-upnext-stillwatching-simple.xml`
    * 3012 - Continue Watching Button
    * 3013 - Cancel Button
    * 3014 - Progress Control Timer Countdown

* `script-upnext-skip.xml` *(from v1.3.0)*
    * 3010 - Skip Button, shown while playback is inside an intro or recap the add-on marked
    * Window.Property(label) - the button text, *Skip intro* or *Skip recap*
    * A **Test Skip button** entry in the developer settings shows it for 10 seconds
          
* Various Window Propertys are available including
    * Window.Property(fanart) - tvshow fanart
    * Window.Property(clearlogo) - tvshow clearlogo
    * Window.Property(clearart) - tvshow clearart
    * Window.Property(landscape) - tvshow landscape
    * Window.Property(poster) - tvshow poster
    * Window.Property(thumb) - thumb
    * Window.Property(plot) - episode plot
    * Window.Property(tvshowtitle) - episode tvshow title
    * Window.Property(title) - episode title
    * Window.Property(season) - episode season number
    * Window.Property(episode) - episode episode number
    * Window.Property(year) - episode preimiered year
    * Window.Property(rating) - episode rating
    * Window.Property(seasonepisode) - season/episode
    * Window.Property(playcount) - playcount    

* While the Up Next popup counts down during the credits *(the optional credits delay, from v1.2.2)*
    * Window.Property(credits_countdown) - `true` while the credits countdown is running
    * Window.Property(credits_remaining) - seconds left before the next episode starts
    * Window.Property(remaining) - the same countdown, zero-padded, for the numbered icons

* Even if some propertys are'nt set for some missing infolabels you can workaround them via

>    VideoPlayer.Offset(1).*listitem
>    
    * e.g. : $INFO[VideoPlayer.Offset(1).studio]  $INFO[VideoPlayer.Offset(1).dbid]  $INFO[VideoPlayer.Offset(1).mpaa]  
    
   