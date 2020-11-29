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

### Registering announcements

```kotlin
announcer.registerAnnouncement<data_type>(<announcement_id>, replayCount = 1)
```
`replayCount` is the count of repeated history values when any listener is subscribed

### Subscribing a listener

```kotlin
announcer.listenAnnouncement<data_type>(
            <announcement_id>,
            <coroutine_scope>,
            <thread>
        ) {
            //get announcements
        }
```
Listener will be unsubscribed automatically when the provided coroutine scope is cancelled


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