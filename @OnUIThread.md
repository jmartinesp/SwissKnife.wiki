This annotation will execute the code inside the method on the UI Thread using a Handler.

### Example

```groovy
@OnUIThread()
public boolean getResult(){...}

// If myVariable declaration is done on the UI Thread
boolean myVariable = getResult();
```