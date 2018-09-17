### 0.3.1
* Feat: added loading indicator when unfolding enormous directory

### 0.3.0
* Feat: non-blocking initial loading process for enormous projects like [DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped), which it has over 4000 items under the `/types` dir. Smoother folder expanding feature is on the way!
* Feat: optimize architecture and better performance
* Feat: upload anonymous error data (error message and current page url) when and only when app crashes.

### 0.2.6
* Feat: user can open Folder/File in new tabs (just like a normal hyperlink).
* Feat: [compress singleton folder](../Compress-Singleton-Folder)
* Fix: modified URL for redirecting to blobs, about 30% faster than before.


### 0.2.5
Going back from preact to React. I chose preact because when implementing the first version of Gitako, the bundle size with React was about 4 times larger than with preact. Now thanks to React team's efforts, its size has shrink a lot! Also, performance of React is better!
