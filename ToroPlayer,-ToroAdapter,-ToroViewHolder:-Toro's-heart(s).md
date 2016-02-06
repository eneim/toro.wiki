### ToroPlayer (see [ToroPlayer.java](https://github.com/eneim/Toro/blob/master/toro/src/main/java/im/ene/lab/toro/ToroPlayer.java))

An extension of MediaController.MediaPlayerControl, MediaPlayer.OnPreparedListener, MediaPlayer.OnCompletionListener, MediaPlayer.OnErrorListener, MediaPlayer.OnInfoListener, MediaPlayer.OnSeekCompleteListener.

Be extended by useful callbacks to help **Toro** control, manage and decide the playback behaviour. Simply implement this interface in your ViewHolder to tell **Toro** that your View is a **Playable** component.

```
public class MyPlayerViewHolder extends RecyclerView.ViewHolder implements ToroPlayer {

    public MyPlayerViewHolder(View itemView) {
      super(itemView);
    }

    // many methods need to be implemented ..
  }
```

# ToroAdapter and ToroAdapter#ViewHolder

Superset of RecyclerView's Adapter and ViewHolder, built on top of them, given more control by useful callback to tell user: [when a ViewHolder is attached to RecyclerView parent](https://github.com/eneim/Toro/blob/master/toro/src/main/java/im/ene/lab/toro/ToroAdapter.java#L75), [when a ViewHolder is detached from RecyclerView parent](https://github.com/eneim/Toro/blob/master/toro/src/main/java/im/ene/lab/toro/ToroAdapter.java#L82), [when a ViewHolder finish binding its Data](https://github.com/eneim/Toro/blob/master/toro/src/main/java/im/ene/lab/toro/ToroAdapter.java#L104), etc. Users should override those callback to provide more control and expected behavior. But it requires user to callback to super implementation because **Toro** join the control too.

**ToroAdapter** and **ToroAdapter$ViewHolder** do nothing with Video playback, but they created the helpful based for other components to make your life easier. **ToroViewHolder** is one of the components which is benefited from them.

# ToroViewHolder

An Abstract class which, by default, extends ``ToroAdapter#ViewHolder`` and provide many helpful control for ``ToroPlayer``. User could extend this class in her own implementation to receive full support from **Toro**. Implementing necessary methods will make sure your Video Player works properly. See a [Deadly sample here](https://github.com/eneim/Toro/blob/master/app/src/main/java/im/ene/lab/toro/sample/fragment/DeadlySimpleListFragment.java#L86)