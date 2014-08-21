This annotation will trigger an event when an AbsListView (ListView, GridView...) item is long-clicked.

## How to use
The method should be this way (the method and variable names can be changed):

* public boolean onItemClick(int position)
* public boolean onItemClick(int position, AdapterView adapterView)
* public boolean onItemClick(int position, AdapterView adapterView, View clickedView)

**Notice it must return a boolean**

### Example

```groovy

@OnItemLongClick(R.id.list)
public void onItemLongClick(int position) {
    Toast.makeText(this, "Item $position long-clicked", Toast.LENGTH_SHORT).show();
}

```

## More information about return
* [View.OnLongClickListener](http://developer.android.com/reference/android/view/View.OnLongClickListener.html)