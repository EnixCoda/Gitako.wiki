I'd like to put change log here, start from `0.2.5`.

### 0.2.6
* Feat: user can open Folder/File in new tabs (just like a normal hyperlink).
* Feat: [compress singleton folder](../Compress-Singleton-Folder)
* Fix: modified URL for redirecting to blobs, about 30% faster than before.


### 0.2.5
Going back from preact to React. I chose preact because when implementing the first version of Gitako, the bundle size with React was about 4 times larger than with preact. Now thanks to React team's efforts, its size has shrink a lot! Also, performance of React is better!
