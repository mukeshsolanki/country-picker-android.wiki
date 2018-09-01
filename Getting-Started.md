Integrating and using the project is simple all you need to do is follow the below step

* Add the JitPack repository to your build file. Add it in your root `build.gradle` at the end of repositories:

```java
allprojects {
  repositories {
    ...
    maven { url "https://jitpack.io" }
  }
}
```

* Add the dependency

```java
dependencies {
        compile 'com.github.mukeshsolanki:country-picker-android:<latest-version>'
}
```