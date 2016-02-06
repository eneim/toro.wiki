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



