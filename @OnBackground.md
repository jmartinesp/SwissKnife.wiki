This annotation will execute the code inside the method on a background Thread.

### Example

```groovy
@OnBackground()
public boolean getResult(){...}

// If myVariable declaration is done on a background Thread
boolean myVariable = getResult();
```