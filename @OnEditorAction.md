This annotation will trigger an event when a TextView receives an action such as pressing ENTER key or a custom action on the keyboard. More info [here](http://developer.android.com/reference/android/widget/TextView.html#setOnEditorActionListener%28android.widget.TextView.OnEditorActionListener%29).

## How to use
The method should be this way:
* public boolean onEditorAction(KeyEvent event)
* public boolean onEditorAction(TextView textView, KeyEvent event)

### Example

```groovy

@OnEditorAction(R.id.edit_text)
public boolean onEditorAction(KeyEvent event) {
    Toast.makeText(this, "Editor action received", Toast.LENGTH_SHORT).show();
    return false;
}

```