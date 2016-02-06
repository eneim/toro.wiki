# RecyclerViewItemHelper (see [RecyclerViewItemHelper](https://github.com/eneim/Toro/blob/master/toro/src/main/java/im/ene/lab/toro/RecyclerViewItemHelper.java))

A powerful Helper, support every RecyclerView's child ViewHolder by connect it to **Toro**'s powerful API. Any custom ViewHolder which extends ```ToroViewHolder``` are supported by default. Users should create new final instance in their own custom ViewHolder:

```
public class MySimpleViewHolder extends ToroAdapter.ViewHolder implements ToroPlayer {

  private final RecyclerViewItemHelper mHelper;

  public MySimpleViewHolder(View itemView) {
    super(itemView);
    mHelper = new RecyclerViewItemHelper();
  }
}
```