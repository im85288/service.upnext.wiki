Even if some propertys are'nt set for some missing infolabels you can workaround them via

  * VideoPlayer.Offset(1).*listitem

  * as this labels will be filled when the service  runs the playlist.add() function ( and naturally just if they are returned by via json )

>    * e.g.
>        $INFO[VideoPlayer.Offset(1).studio]
>        $INFO[VideoPlayer.Offset(1).dbid]
>        $INFO[VideoPlayer.Offset(1).mpaa]


*Feel free to add to or improve this Wiki space. Questions can be asked by [opening an issue](https://github.com/im85288/service.upnext/issues/new).*