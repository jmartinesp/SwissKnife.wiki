This annotation will generate hidden code for automatically parsing Intent extras.

## How to use
You would put extras on an *Intent* as you usually do:

```groovy
Intent goToActivityIntent = new Intent(this, SomeActivity.class)
goToActivityIntent.putExtra("some_key", "my api key")
startActivity(goToActivityIntent)
```

To parse the `"some_key"` extra, you would add this field:

```groovy
@Extra("some_key")
String myKey

// or

@Extra
String some_key
```

And then, to load them, you would need to call:

```groovy

public void onCreate(Bundle savedInstanceState) {
    ...
    SwissKnife.loadExtras(this)
    println myKey // It's usable!
}
```