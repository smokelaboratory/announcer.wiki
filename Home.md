# Announcer

Announcer is a kotlin-first Android library which leverages Kotlin Flow and Coroutines to create an event bus.

## Topics
* [Features](#features)
* [Installation](#Installation)
* [Usage](#Usage)

## Features

* Written in Kotlin
* No boilerplate code
* Leverages Flow and Coroutines
* Easy management with announcement ID
* Auto-cancellation of announcements based on coroutine scope

## Installation

### Gradle Dependency

* Add the JitPack repository to your **project level build.gradle** file.

```
allprojects {
    repositories {
        ...
        maven { url 'https://jitpack.io' }
    }
}
```

* Add the library dependency in your **app level build.gradle** file.

```
dependencies {
    implementation 'com.github.smokelaboratory:announcer:1.0.0'
}
```

## Usage

### Initialisation

```kotlin
val announcer = Announcer()
```
### Creating data holder

```kotlin
data class CounterData(var counter: Int) : Announcement()
```
* Every data holder class should extend `Announcement` class

### Registering announcements

```kotlin
announcer.registerAnnouncement<CounterData>("unique_id", replayCount = 1)
```
* `replayCount` is the count of repeated history values when any listener is subscribed<br/>
* `overwrite` will overwrite old announcement with same ID

### Subscribing a listener

```kotlin
announcer.listenAnnouncement<CounterData>(
            "unique_id",
            lifecycleScope,
            Dispatchers.Main
        ) {
            //get announcements
        }
```
* Listener will be unsubscribed automatically when the provided coroutine scope is cancelled<br/>
* The callback code will run on the provided dispatcher thread 

### Making an Announcement

```kotlin
announcer.announce("unique_id", CounterData(21))
```
* Announcing will broadcast the provided data to all the active listeners of this announcement

### Unregistering announcements

```kotlin
announcer.unregisterAnnouncement("unique_id")
```
* Unregistering an announcement will unsubscribe all its listeners forever

### Shut down

```kotlin
announcer.shutDown()
```
* This function call will shut down the entire announcement system

## License

```
   Copyright © 2020 smokelaboratory

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.
```