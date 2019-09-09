This guide will teach you how to migrate to the new version of Moxy and keep all your code working. You can also check out the full changelog (TODO add link).

Version 2 of Moxy introduces some breaking changes:

1. Artifacts group name changed from `com.arello-mobile` to `com.github.moxy-community`.
2. Package changed from `com.arellomobile.mvp` to `moxy`.
3. No more default strategy for your `View` methods. 
4. `MoxyReflector` is not generated anymore, so `moxyReflectorPackage` compiler option is not needed.
5. No more `WEAK` and `GLOBAL` presenters. They are considered antipatterns and removed from Moxy.

Here is what you have to do to support these changes.

## 1. Update Gradle dependencies

If you are already using moxy-community, start from step 3.

Gradle dependencies now have different names. The minimum setup is:

```gradle
implementation "com.github.moxy-community:moxy:$moxyVersion"
annotationProcessor "com.github.moxy-community:moxy-compiler:$moxyVersion"
```

Please refer to the [readme](https://github.com/moxy-community/Moxy) for full artifact list and the latest Moxy version.

## 2. Change base package name

All Moxy dependencies now have different package name: instead of `com.arellomobile.mvp` it's just `moxy`. This means that all your imports that looked like that:

```java
import com.arellomobile.mvp.MvpPresenter;
```

now have to be changed like that:

```java
import moxy.MvpPresenter;
```

The easiest way to do this is to perform a full-text search-and-replace (`Ctrl+Shift+R` for "Replace in Path" action in Android Studio).

## 3. Define a Strategy for all `View` methods

The `AddToEndStrategy` used to be the default Strategy in Moxy 1. According to our users, it was a pretty controversial decision. Many users considered `AddToEndSingleStrategy` to be a better choice for a default Strategy, but there were adepts for almost all Strategies that Moxy had. So we decided to leave the choice of a default Strategy to you, and removed the built-in default startegy completely.

Let's sum it up:

1. There is no more default Strategy for `View` methods.
2. You have to specify a Strategy for **all** your `View` methods.

You have several options to deal with this.

### Option A (recommended): support the new behavior

You just have to specify a Strategy for each method of your `View` interfaces with `@StateStrategyType` annotation.

In case you forget to provide a Strategy for some method, compilation will fail with an error message telling you which View contains non-annotated methods.

To make the migration easier you can temporarily enable a migration helper with a compiler option:

```gradle
enableEmptyStrategyHelper : 'true'
```

You can specify Moxy compiler options in your `build.gradle` file like that:

```gradle
android {
    ...
    defaultConfig {
        ...
        javaCompileOptions {
            annotationProcessorOptions {
                arguments = [
                    // here go the options for Moxy compiler
                    enableEmptyStrategyHelper: 'true',
                    ...
                ]
            }
        }
    }
    ...
}
```

For a complete example check out the [build.gradle file of the sample project](https://github.com/moxy-community/Moxy/blob/develop/sample-app/build.gradle).

What does `enableEmptyStrategyHelper` option do? It collects all errors associated with an empty strategy in a generated class called `EmptyStrategyHelper`. With this class you can easily navigate to all methods with a missing Strategy annotation.

Please remove the `enableEmptyStrategyHelper` option when you're done, the compilation will be a bit faster.

### Option B: fall back to the old behavior

TBD

## 4. Remove `moxyReflectorPackage` compiler option

TBD

## 5. Remove all `WEAK` and `GLOBAL` Presenters

TBD
