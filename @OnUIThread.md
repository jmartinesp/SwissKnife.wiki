This annotation will execute the code inside the method on the UI Thread using a Handler.

### Example

```groovy
@OnUIThread()
public void getResult(Context context, boolean value){
    if(value == true) {
        Toast.makeText(context, "Result was: $value", Toast.LENGTH_SHORT).show()
    }
}
```