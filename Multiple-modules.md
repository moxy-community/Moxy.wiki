Multi-modular apps require almost no additional setup.

1. Follow the [Getting started guide](https://github.com/moxy-community/Moxy/wiki/Getting-started) for your main app module.

2. In each library module that has Moxy-powered screens, add `moxy-compiler` dependency as described in the guide:

#### Java
```groovy
dependencies {
  // ...
  annotationProcessor "com.github.moxy-community:moxy-compiler:$moxyVersion"
}
```
#### Kotlin
```groovy
apply plugin: 'kotlin-kapt'
// ...
dependencies {
  // ...
  kapt "com.github.moxy-community:moxy-compiler:$moxyVersion"
}
```  

Don't forget about Java 8:

```groovy
android {
  // ...

  // For Java-only projects use only this
  compileOptions {
    sourceCompatibility JavaVersion.VERSION_1_8
    targetCompatibility JavaVersion.VERSION_1_8
  }

  // For Kotlin and mixed projects also add this
  kotlinOptions {
    jvmTarget = "1.8"
  }
}
```

That's it, you're all set!