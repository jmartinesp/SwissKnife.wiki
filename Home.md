# Introduction. What is SwissKnife?

SwissKnife is a multi-purpose library based -only in behavior, not in code- on other libraries such as *[ButterKnife](https://github.com/JakeWharton/butterknife)* or *[AndroidAnnotations](https://github.com/excilys/androidannotations)*.

A *swiss army knife* is like a *[Dagger](https://github.com/square/dagger)*, but although it may be less sharp, it can be more handy :wink:.

This library **is only compatible with [Groovy](http://groovy.codehaus.org/)** language as it uses its Ast processing to generate the final code. If you don't use *Groovy* on your Android projects yet, you can find some info about how to use it [here](https://github.com/melix/groovy-android-gradle-plugin). 

Don't be afraid to use Groovy, Android Studio supports it really well, its syntax is almost the same as Java's, it's compatible with Dalvik and ART and can be mixed with your existing Java code. Also, most times turning a Java class into a Groovy one is as easy as changing the file extension from *.java* to *.groovy*.

# How to use the annotations

