This annotation will help you to reduce your persistance code.
It has two sepparated behaviours: When it's applied to Views, and when it's not.

Instead of having to override the onSaveInstanceState method, add everything to the Bundle, check if the savedInstanceState was null at the onCreate... you can simplify it by only annotating a variable with @SaveState.

## How to use
In order to work propperly, you must ensure that:
* Your variable can be written to a Bundle object (check [Bundle](developer.android.com/reference/android/os/Bundle.html) documentation)
* You must make a call to `SwissKnife.restoreState(this, savedInstanceState)` in order for the state to be restored.

> ### Keep calm
> Don't worry if you manually override the onSaveInstanceState method with some code, it doesn't matter, SwissKnife will append any necessary statements to the already existing code

### Example

```groovy
@SaveInstance
public int myInt

// You can also set a custom tag to your variable
@SaveInstance("MYSTRING")
public String myString

@Override
public void onCreate(Bundle savedInstanceState){
    // Your previous code
    SwissKnife.restoreState(this, savedInstanceState)
}
```


In case your variable is not one of the types that can be written to a Bundle, the compilation will fail and show which class is giving the error.

Of course, it supports Parcelable objects (also arrays and ArrayLists).

Make sure you check the sample for more examples.