## Getting Moxy

First, add the base Moxy module and the compiler module to your `app/build.gradle` `dependencies` block.

Please replace `$moxyVersion` with the latest version number: [ ![Bintray](https://api.bintray.com/packages/moxy-community/maven/moxy/images/download.svg) ](https://bintray.com/moxy-community/maven/moxy/_latestVersion)

### Base modules integration:
#### Java
```groovy
dependencies {
  // ...
  implementation "com.github.moxy-community:moxy:$moxyVersion"
  annotationProcessor "com.github.moxy-community:moxy-compiler:$moxyVersion"
}
```
#### Kotlin
```groovy
apply plugin: 'kotlin-kapt'
// ...
dependencies {
  // ...
  implementation "com.github.moxy-community:moxy:$moxyVersion"
  kapt "com.github.moxy-community:moxy-compiler:$moxyVersion"
}
```

Base Moxy module provides all basic components, such as `MvpPresenter`, `MvpView`, `MvpDelegate` and so on.

Compiler will be generate code:
- for `MvpPresenter` creation and injection
- of `ViewState`
- for injection `ViewState` to `Presenter`

Moxy uses [Java 8 features](https://developer.android.com/studio/write/java8-support), so you also need to specify source and target compatibility for each Module that uses Moxy:

```groovy
android {
  ...
  // For Java projects
  compileOptions {
    sourceCompatibility JavaVersion.VERSION_1_8
    targetCompatibility JavaVersion.VERSION_1_8
  }
  // For Kotlin projects
  kotlinOptions {
    jvmTarget = "1.8"
  }
}
```

### Default android module
For additional base view classes `MvpActivity` and `MvpFragment` add this:
```groovy
implementation "com.github.moxy-community:moxy-android:$moxyVersion"
```
### AppCompat module
If you are using AppCompat, you'll need `MvpAppCompatActivity` and `MvpAppCompatFragment` classes. Add this:
```groovy
implementation "com.github.moxy-community:moxy-app-compat:$moxyVersion"
```
### AndroidX module
If you're using AndroidX, you'll need a different implementation for `MvpAppCompatActivity` and `MvpAppCompatFragment` classes. Use this one:
```groovy
implementation "com.github.moxy-community:moxy-androidx:$moxyVersion"
```
### AndroidX (Google material) module
If you're using Google material, use `MvpBottomSheetDialogFragment` and add this:
```groovy
implementation "com.github.moxy-community:moxy-material:$moxyVersion"
```
### Kotlin extensions
Declare presenters in your views using property delegate:
```kotlin
class MyFragment: MvpFragment() {
    ...
    private val presenter by moxyPresenter { presenterProvider.get() }
    ...
}
```
Launch coroutines in presenter scope:
```kotlin
class MyPresenter : MvpPresenter<MvpView>() {
    override fun onFirstViewAttach() {
        presenterScope.launch {
            // Coroutine that will be canceled when presenter is destroyed
        }
    }
}
```
To use `MvpDelegateHolder.moxyPresenter` and `MvpPresenter.presenterScope`, add this:
```groovy
implementation "com.github.moxy-community:moxy-ktx:$moxyVersion"
```

## Hello world
The simplest use of Moxy is as follows:

### Create _View_ interface
```java
public interface HelloWorldView extends MvpView {
	void showMessage(int message);
}
```
This allow _Presenter_ to know, what _View_ can do.

### Create _Presenter_
```java
@InjectViewState
public class HelloWorldPresenter extends MvpPresenter<HelloWorldView> {
	public HelloWorldPresenter() {
		getViewState().showMessage(R.string.hello_world);
	}
}
```
Here we determine that `Presenter` will be work with`HelloWorldView`. And that _Presenter_ sends _Command_ `showMessage` ASAP. Also, `@InjectViewState` will **generate** _ViewState_-class for `HelloWorldView`, will **create** new instance of this _ViewState_ and will **inject** this instance to _Presenter_. And then you can don't worry about nullability of `getViewState()` – it's always not-null.

### Implementation of _View_
```java
public class HelloWorldActivity extends MvpAppCompatActivity implements HelloWorldView {

	@InjectPresenter
	HelloWorldPresenter mHelloWorldPresenter;

	private TextView mHelloWorldTextView;

	@Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		setContentView(R.layout.activity_hello_world);

		mHelloWorldTextView = ((TextView) findViewById(R.id.activity_hello_world_text_view_message));
	}

	@Override
	public void showMessage(int message) {
		mHelloWorldTextView.setText(message);
	}
}
```
This `HelloWorldActivity` extends `MvpAppCompatActivity`. This allow to much simply inject _Presenter_ to this `Activity`. Also, this removes from us liable for processing lifecycle callbacks. Next we inject `HelloWorldPresenter` to this `Activity`. We should not worry about instance of this _Presenter_. Regardless of _Activity_ will be restarted, here will be injected same instance of HelloWorldPresenter.

## Run
Thats all! Next you should build and run project. You shouldn't worry about communications between MVP-components. Moxy do it. Moxy generate boilerplate code. Moxy will take care of lifecycle Android components. You should write only logic and UI. No more =)