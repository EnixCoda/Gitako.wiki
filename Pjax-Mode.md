GitHub might release a version with breaking change that would break Gitako's functionality after redirecting to other pages.

That already happened once, see [#239](https://github.com/EnixCoda/Gitako/issues/239).

To prevent running into that situation again, a new `Native PJAX mode` field has been added to Gitako's settings panel.

<img width="255" alt="image" src="https://user-images.githubusercontent.com/7480839/175646921-dc73576a-975a-47f1-bc62-cc5324bec813.png">

If you encounter the problem described in #239 issue, please uncheck `Native PJAX mode`, page would refresh and then redirecting should work properly.

If you still encounter any problem, please draft an issue. Thanks!
