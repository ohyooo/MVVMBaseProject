# Android MVVM Base Project

------

## Introduction

This project is intent to provide a template with basic MVVM architecture framework. You can just copy it to workspace instead of creating a new project from Android Studio.

Advantages:

- Simple, easy to read
- Use few libs, save time for gradle syncing
- No dagger or any other DI lib

## Build

Use JDK 21 and install Android SDK Platform 37.0 and Android SDK Build-Tools 36.0.0
in Android Studio's SDK Manager. For a command-line setup, set `ANDROID_HOME`
to the SDK directory and use:

```sh
sdkmanager "platforms;android-37.0" "build-tools;36.0.0"
./gradlew :app:assembleDebug
```

To run the same checks and release build as CI:

```sh
./gradlew lint test assembleRelease bundleRelease --stacktrace
```

## Module

```cmd
├───app
│   ├───app       Application
│   ├───model     models
│   ├───ui        activities & fragments
│   │   ├───main  MainActivity
│   └───viewmodel viewmodels
│
├───lib
│   ├───adapter   databinding adapter
│   ├───extension kotlin extensions
│   └───mvvm      MVVM framework
│
└───network
    ├───api
    ├───model
    └───repository
```

## MVVM
Usually, a viwemodel can only aware the destroy of its owner in onClear() method. But after making it implements LifecycleObserver and observing owner's lifecycle in ViewModelProvider.Factory. It can use onCreate() or other lifecycle event now.
Check these codes in MVVMViewModelFactory.kt

## Todo
many many things..
