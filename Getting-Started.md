CountryPicker is a simple library that can show a country picker. See the example to see more detail.

[![Demo Video](https://img.youtube.com/vi/wgOn0zvpUUk/0.jpg)](https://www.youtube.com/watch?v=wgOn0zvpUUk)


Integrating and using the project is simple all you need to do is follow the below steps

Step 1\. Add the JitPack repository to your build file. Add it in your root build.gradle at the end of repositories:

```java
allprojects {
  repositories {
    ...
    maven { url "https://jitpack.io" }
  }
}
```

Step 2\. Add the dependency

```java
dependencies {
        compile 'com.github.mukeshsolanki:country-picker-android:<latest-version>'
}
```