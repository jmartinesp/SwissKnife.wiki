This annotation will trigger an event when a ViewPager scroll changes.

##Annotation arguments
@OnPageChanged uses an extra "method" argument to specify the listener method which will call this method.

The annotation must be:

```groovy
@OnPageChanged(value=R.id.view_pager, method=OnPageChanged.Method.PAGE_SCROLLED)
// or
@OnPageChanged(value=R.id.view_pager, method=OnPageChanged.Method.PAGE_SELECTED)
// or
@OnPageChanged(value=R.id.view_pager, method=OnPageChanged.Method.PAGE_SCROLL_STATE_CHANGED)
```

## How to use
The method should be this way (the method and variable names can be changed):

* public void onPageScrolled(int position)
* public void onPageScrolled(int position, float offset, int pixelOffset)

* public void onPageSelected(int position)

* public void onPageScrollStateChanged(int state)

### Example

```groovy

@OnPageChanged(value=R.id.list, method=OnPageChanged.Method.PAGE_SELECTED)
public void onPageSelected(int position) {
    Toast.makeText(this, "Current page: $position", Toast.LENGTH_SHORT).show();
}

```