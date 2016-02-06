Welcome to Toro!

Advance users may want to understand the following basic term of Toro:

### Toro (see [Toro.java](https://github.com/eneim/Toro/blob/master/toro/src/main/java/im/ene/lab/toro/Toro.java))

Top level class, the heart of this library. Toro class comes with the initialisation blocks, registering/unregistering support for Views and many other useful components.

Init **Toro** to start the magic in your App by the following code snippets:

- Init **Toro** from your Application class is a good place to start with. I expect this usage.

```
public class ToroSampleApp extends Application {

  @Override public void onCreate() {
    super.onCreate();
    Toro.init(this);
  }
}
```

- If you don't want to use Application, simply attach **Toro** from your Activity's onCreate()

```
public class HomeActivity extends AppCompatActivity {

  @Override protected void onCreate(Bundle savedInstanceState) {
      super.onCreate(savedInstanceState);
      setContentView(R.layout.activity_home);
      Toro.attach(this);
  }
}

```

- If you attached **Toro** to an Activity, don't forget to detach **Toro** to prevent unexpected result.

```
  @Override protected void onDestroy() {
      Toro.detach(this);
      super.onDestroy();
  }
```

- Register/Unregister RecyclerView to **Toro**

**Toro** will be activated for Views which are registered to it by calling ```Toro#register(RecyclerView)```. For best practice, user should register her View to **Toro** right after completing that View's setup (LayoutManager setup, Adapter setup, ...).

That's the smallest code blocks to start using **Toro** in your App.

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
