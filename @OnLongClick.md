This annotation will trigger an event when a View (for example, a Button) receives a Long Click.

## How to use
The method should be this way:
* public boolean onLongClick()
* public boolean onLongClick(View v)

**Notice it must return a boolean**

### Example

```groovy

@OnLongClick(R.id.button)
public boolean onLongClick() {
    Toast.makeText(this, "Button long clicked", Toast.LENGTH_SHORT).show();
    return true;
}

```

## More information about return
* [View.OnLongClickListener](http://developer.android.com/reference/android/view/View.OnLongClickListener.html)