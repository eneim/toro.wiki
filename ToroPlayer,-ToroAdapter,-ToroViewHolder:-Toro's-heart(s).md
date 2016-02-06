## [ToroPlayer](https://github.com/eneim/Toro/blob/master/toro/src/main/java/im/ene/lab/toro/ToroPlayer.java)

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

## [ToroAdapter](https://github.com/eneim/Toro/blob/master/toro/src/main/java/im/ene/lab/toro/ToroAdapter.java#L27) and [ToroAdapter#ViewHolder](https://github.com/eneim/Toro/blob/master/toro/src/main/java/im/ene/lab/toro/ToroAdapter.java#L59)

Superset of RecyclerView's Adapter and ViewHolder, built on top of them, given more control by useful callback to tell user: [when a ViewHolder is attached to RecyclerView parent](https://github.com/eneim/Toro/blob/master/toro/src/main/java/im/ene/lab/toro/ToroAdapter.java#L75), [when a ViewHolder is detached from RecyclerView parent](https://github.com/eneim/Toro/blob/master/toro/src/main/java/im/ene/lab/toro/ToroAdapter.java#L82), [when a ViewHolder finish binding its Data](https://github.com/eneim/Toro/blob/master/toro/src/main/java/im/ene/lab/toro/ToroAdapter.java#L104), etc. Users should override those callback to provide more control and expected behavior. But it requires user to callback to super implementation because **Toro** join the control too.

**ToroAdapter** and **ToroAdapter$ViewHolder** do nothing with Video playback, but they created the helpful based for other components to make your life easier. **ToroViewHolder** is one of the components which is benefited from them.

## [ToroViewHolder](https://github.com/eneim/Toro/blob/master/toro/src/main/java/im/ene/lab/toro/ToroViewHolder.java)

**TL,DR**: tired of directly implementing ``ToroPlayer`` and its bunch of methods? Implement ``ToroViewHolder`` instead.

An Abstract class which, by default, extends ``ToroAdapter#ViewHolder`` and provide many helpful control for ``ToroPlayer``. User could extend this class in her own implementation to receive full support from **Toro**. Implementing necessary methods will make sure your Video Player works properly. See a [Deadly sample here](https://github.com/eneim/Toro/blob/master/app/src/main/java/im/ene/lab/toro/sample/fragment/DeadlySimpleListFragment.java#L86)

#### Built-in components (extends this class):

- [ToroVideoViewHolder](https://github.com/eneim/Toro/blob/master/toro/src/main/java/im/ene/lab/toro/ToroVideoViewHolder.java): A custom ViewHolder whose main Video view is a [ToroVideoView](https://github.com/eneim/Toro/blob/master/toro/src/main/java/im/ene/lab/toro/widget/ToroVideoView.java), which extends and improve ```TextureVideoView``` from [this library](https://github.com/sprylab/texturevideoview).

- [TextureVideoViewHolder](https://github.com/eneim/Toro/blob/master/toro/src/main/java/im/ene/lab/toro/TextureVideoViewHolder.java): A custom ViewHolder whose main Video view is a ```TextureVideoView``` from [this library](https://github.com/sprylab/texturevideoview).

- [AbsVideoViewHolder](https://github.com/eneim/Toro/blob/master/toro/src/main/java/im/ene/lab/toro/AbsVideoViewHolder.java): A custom ViewHolder whose main Video view is an Android official VideoView.

Those built-in components helps user to start from very simple ViewHolder. For more complicated usage and complex ViewHolder's hierarchy, users can still reference from these classes to implement their own ViewHolder. 

## [ToroAdapter$ViewHolder#setOnItemLongClickListener(View.OnLongClickListener)](https://github.com/eneim/Toro/blob/master/toro/src/main/java/im/ene/lab/toro/ToroAdapter.java#L68)

**Toro**'s ViewHolder comes with an interesting long click support for every ViewHolder extends it. **Toro** and its [helper](https://github.com/eneim/Toro/blob/master/toro/src/main/java/im/ene/lab/toro/RecyclerViewItemHelper.java) provides long press support, which will:

<div>

<p align="left">
<img src="https://github.com/eneim/Toro/blob/master/art/sample_5.gif" width="180">
</p>

<p align="right">
- Pause a player if user long-press on ***currently playing player***, and resume it if user long-press on it again.

- If pressed player is not the current player, and it wants to play, and it is able to play, and current **Toro**'s strategy allows it to play, **Toro** will active this player, and pause the current player if there is any.
</p>
</div>

**These feature will be very helpful if your client has a grid of Videos, or has many list in same Window, by which **Toro** may not know which video you would like to play most (since there will be many on them staying in the same row). By enable long press support, your user could long-press on a Video to trigger its playback.**
By calling ```#setOnItemLongClickListener()``` and setup the callback, your ViewHolder could give the same benefit of ```ListView#setOnItemLongClickListener```. By default, your ViewHolder will set the listener to its ```ViewHolder#itemView``` (note that this object is final and will never be null).

By default, **ToroViewHolder** and all its extension don't support this. But users can always trigger this by extends the default components or create their own ones, and return **true** from ```ToroViewHolder#allowLongPressSupport()```.

If user wants to support their own long click behavior along with **Toro**'s implementation, make sure that her app setup long click listener by calling ```ToroViewHolder#setOnItemLongClickListener(View.OnLongClickListener)``` to include **Toro** implementation inside. See more [here](https://github.com/eneim/Toro/blob/master/toro/src/main/java/im/ene/lab/toro/ToroViewHolder.java#L59)
