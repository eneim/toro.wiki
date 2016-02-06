# VideoPlayerManager (see [VideoPlayerManager](https://github.com/eneim/Toro/blob/master/toro/src/main/java/im/ene/lab/toro/VideoPlayerManager.java)) and [VideoPlayerManagerImpl](https://github.com/eneim/Toro/blob/master/toro/src/main/java/im/ene/lab/toro/VideoPlayerManagerImpl.java)

**VideoPlayerManager** provide a simple interface for **Toro** to handle playback. It was created with the following targets:

- Be able to control the playback state: start/pause and its progress.

- Could smartly save a player's playback state (last position, video Id) and use them to restore and re-use later.

Since there are many ways to handle that kinds of concept, I let user decide their own implementation. But still, I prepare a built-in **[VideoPlayerManagerImpl](https://github.com/eneim/Toro/blob/master/toro/src/main/java/im/ene/lab/toro/VideoPlayerManagerImpl.java)**.

### Custom VideoPlayerManager

- In case user wants to use their own **VideoPlayerManager**, **Toro** expect that she implement it through her ```RecyclerView#Adapter``` because Adapter creates its children, so its knows them best. Furthermore, it stays so close to the Parent's RecyclerView so **Toro** don't want to break that relationship.