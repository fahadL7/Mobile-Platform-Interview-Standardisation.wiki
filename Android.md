**1.  Explain the build process in Android:-**
First step involves compiling the resources folder (/res) using the aapt (android asset packaging tool) tool. These are compiled to a single class file called R.java. This is a class that just contains constants.
Second step involves the java source code being compiled to .class files by javac, and then the class files are converted to Dalvik bytecode by the “dx” tool, which is included in the sdk ‘tools’. The output is classes.dex.
The final step involves the android apkbuilder which takes all the input and builds the apk (android packaging key) file.

**2.  Scenario in which only onDestroy is called for an activity without onPause() and onStop()?**
If finish() is called in the OnCreate method of an activity, the system will invoke onDestroy() method directly.

**3. Android App Performance Optimization:-**
Slow Rendering , Application Launching Time - Cold Start
Warm Start - Tips for improving battery usage in an android application:
https://medium.com/mindorks/android-app-performance-optimization-cdccb422e38e

**4. Outline the process of creating custom Views**
After extending View class, you need to complete the following steps:
1. Create a res/values/attrs.xml file and declare the attributes you want to use with your custom View.
2. In your View class, add a constructor method, instantiate the Paint object, and retrieve your custom attributes.
3. Override either onSizeChanged() or onMeasure().
4. Draw your View by overriding onDraw().

**5. What is the difference between Serializable and Parcelable?**
Serializable is a standard Java interface that’s easy to integrate into your app, as it doesn’t require any methods. Despite being easy to implement, Serializable uses the Java reflection API, which makes it a slow process that creates lots of temporary objects.
Parcelable is optimized for Android, so it’s faster than Serializable. It’s also fully customizable, so you can be explicit about the serialization process, which results in less garbage objects.


**6. Explain working of Retrofit? What are the advanttages of using Retrofit?**
Retrofit is the class through which your API interfaces are turned into callable objects. By default, Retrofit will give you sane defaults for your platform but it allows for customization.
When we use traditional way you have to handle many aspects, such as making connections, caching, retrying failed requests, threading, response parsing, error handling, and more. 
Retrofit, on the other hand, is a well-planned, documented and tested library that will save you a lot of precious time and headaches.
When you have a set of classes that do the same thing, and the only thing that is different can be expressed as a method call, using a proxy of an interface can be an option. Retrofit library does this. An HTTP request is created the same way no matter what the endpoint is, or what the parameters are.

**Advantages**
Retrofit will save your development time
Allows for customisation.

**7. How to securely store data in SharedPreferences **




**8. How garbage collection works in android?How can we avoid frequent Garbage Collection? **




** 9. Briefly explain Memory Management in Android? **




 **10. How to avoid Memory Leaks in android? **




