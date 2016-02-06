Welcome to Toro!

### ToroPlayer (see [ToroPlayer.java](https://github.com/eneim/Toro/blob/master/toro/src/main/java/im/ene/lab/toro/ToroPlayer.java))

- An extension of MediaController.MediaPlayerControl, MediaPlayer.OnPreparedListener, MediaPlayer.OnCompletionListener, MediaPlayer.OnErrorListener, MediaPlayer.OnInfoListener, MediaPlayer.OnSeekCompleteListener, and be extends with useful callbacks to help **Toro** control, manage and decide the playback behaviour. Simply implement this interface in your ViewHolder to tell **Toro** that your View is a **Playable** component.

```
public class MyPlayerViewHolder extends RecyclerView.ViewHolder implements ToroPlayer {

    public MyPlayerViewHolder(View itemView) {
      super(itemView);
    }

    // many methods need to be implemented ..
  }
```
