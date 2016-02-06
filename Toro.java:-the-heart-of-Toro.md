Advance users may want to understand the following basic components and terms in Toro:

# Toro (see [Toro.java](https://github.com/eneim/Toro/blob/master/toro/src/main/java/im/ene/lab/toro/Toro.java))

Top level class, the heart of this library. Toro class comes with the initialisation blocks, registering/unregistering support for Views and many other useful components.

**TL,DR**: ```Toro.init(Application)``` **or** ```Toro.attach(Activity)``` --> ```Toro.register(RecyclerView)``` --> ```Toro.unregister(RecyclerView)``` --> (if ```Toro.attach(Activity)``` is called) ```Toro.detach(Activity)```

### Init **Toro** to start the magic in your App

- Init **Toro** to your Application class is a good place to start with. I expect this usage.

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

### Register/Unregister RecyclerView to **Toro**

**Toro** will be activated for Views which are registered to it by calling ```Toro#register(RecyclerView)```. For best practice, user should register her View to **Toro** right after completing that View's setup (LayoutManager setup, Adapter setup, ...). And don't forget to unregister that View in preferable Lifecycle (```Fragment#onPause()``` or ```Fragment#onDestroyView()``` or ```Activity#onDestroy```, before ```Toro#detach```).

A simple Fragment which registered its RecyclerView to Toro would look like this:

```
public class SimpleFragment extends Fragment {

  RecyclerView mRecyclerView;
  
  // Create mRecyclerView in #onCreateView and/or #onViewCreated

  @Override public void onResume() {
    super.onResume();
    Toro.register(mRecyclerView);
  }

  @Override public void onPause() {
    Toro.unregister(mRecyclerView);
    super.onPause();
  }
}
```

That's the smallest code blocks to start using **Toro** in your App.

# ToroStrategy (see [ToroStrategy.java](https://github.com/eneim/Toro/blob/master/toro/src/main/java/im/ene/lab/toro/ToroStrategy.java))

**TL,DR**: **Toro** asks **ToroStrategy** to decide best player to start playing. **Toro** comes with 4 optimized built-in Strategies, but User can implement her own.

### Concept: 

**Toro** helps user to decide when to start her Player by providing **ToroStrategy**. A ToroStrategy will decide whether it allows a Player to player or not (despite of the Player's will). **Toro** ask **ToroStrategy** if it allows a specific Player to play inside its parent View by calling ```ToroStrategy#allowsToPlay(Player player, ViewParent parent)```. Furthermore, when a parent View holds many playable Children (called **Candidates**), **Toro** asks **ToroStrategy** to call ```ToroStrategy#findBestPlayer(List<ToroPlayer>)``` to get the best one to start playing.

### Built-in Strategies (see [Toro$Strategies](https://github.com/eneim/Toro/blob/master/toro/src/main/java/im/ene/lab/toro/Toro.java#L516))

- **MOST_VISIBLE_TOP_DOWN** (This is **Toro**'s default playing Strategy.): in the list of Candidates, this Strategy sort them in the increasing order (result from ``ToroPlayer#getPlayOrder()``), and then ask for the Best visibility candidate (results of ```ToroPlayer#visibleAreaOffset```) and chose the first one, despite the current player is playing or not.

- **MOST_VISIBLE_TOP_DOWN_KEEP_LAST**: same with **MOST_VISIBLE_TOP_DOWN**, but after finding the best candidate, if current Player is playing (``ToroPlayer#isPlaying()`` returns **true**), this Strategy allow that player to keep playing, and ignore the candidate.

- **FIRST_PLAYABLE_TOP_DOWN**: this Strategy scan though the list of candidate, sorted by their play order, then select the first Playable candidate, despite of its visibility and current player's playing status (i.e even if it is not the most visible candidate, as long as it [wants to play](https://github.com/eneim/Toro/blob/master/toro/src/main/java/im/ene/lab/toro/ToroPlayer.java#L40) and [be able to play](https://github.com/eneim/Toro/blob/master/toro/src/main/java/im/ene/lab/toro/ToroPlayer.java#L47), it is selected).

- **FIRST_PLAYABLE_TOP_DOWN_KEEP_LAST**: the same result with **FIRST_PLAYABLE_TOP_DOWN**. But if current player is still playing, ignore this result and let the current player keep playing.

### Customise a Strategy

- Simply implement ```ToroStrategy``` interface and provide expected result.

- !IMPORTANT: at the moment, ```ToroStrategy#allowsImmediateReplay``` is not being used. This method is suppose to tell if a Player is allowed to resume right after it stop playing or not. There's still not a good reason and implementation for it, so just hang on.



