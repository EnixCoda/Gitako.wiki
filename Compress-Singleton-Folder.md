In projects of few specific languages (e.g. Java, Scala) folder path could be very long.
It will be great if Gitako could hide(or compress?) those empty middle folders.

For example, in Gitako project, it will display
```
-- src
---- asserts/icons
-------- Gitako.jpg
```
instead of
```
-- src
---- asserts
-------- icons
------------ Gitako.jpg
```

This feature was requested by [@xuchuanyin](https://github.com/xuchuanyin) in [this issue](https://github.com/EnixCoda/Gitako/issues/7). Now it has been implemented!

Take [RxJava](!https://github.com/ReactiveX/RxJava) as example. You can notice there is a big difference of how much vertical space they take for expanding to `reactivex` folder.

| disabled | enabled |
| --- | --- |
| ![image](https://user-images.githubusercontent.com/7480839/41818195-2f869f08-77dc-11e8-8690-9818b5df6a37.png) | ![image](https://user-images.githubusercontent.com/7480839/41818179-c00751d6-77db-11e8-89bc-4ddbcf4a9bfd.png) |
