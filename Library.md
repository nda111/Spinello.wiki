# Library 

## Deep Learning
### 1. Kakao Developers API
> * PostureAPI<br>The coordinates of the waist and ankle in the image are obtained through the API and the distance between the waist and ankle is calculated.

To analyze image
```
import os
import requests

APP_KEY = '{REST_API_KEY}'
VIDEO_FILE_PATH = '$file_path'

session = requests.Session()
session.headers.update({'Authorization': 'KakaoAK ' + APP_KEY})

assert os.path.getsize(VIDEO_FILE_PATH) < 5e7
with open(VIDEO_FILE_PATH, 'rb') as f:
    response = session.post('https://cv-api.kakaobrain.com/pose/job', files=[('file', f)])
    print(response.status_code, response.json())
    job_id = response.json()['job_id']

```
Result
```
import requests
APP_KEY = '{REST_API_KEY}'
session = requests.Session()
session.headers.update({'Authorization': 'KakaoAK ' + APP_KEY})
response = session.get('https://cv-api.kakaobrain.com/pose/job/' + job_id)
print(response.status_code, response.json())

```



### 2. scikit-Learn
> * NN Model : MLPRegressor
> * Optimizer : Quasi-Newton

### 3. pandas



***

## Android
### 1. Lottie for Android
> Splash Screen

<img src="https://user-images.githubusercontent.com/63714074/114972602-bfdcf780-9eb9-11eb-8830-6657fc9f7204.gif" width="250" height="250"/>


Gradle is the only supported build configuration, so just add the dependency to your project `build.gradle` file:

```
dependencies {
  implementation 'com.airbnb.android:lottie:$lottieVersion'
}
```

Used Lottie version is:   ![Generic badge](https://img.shields.io/badge/version-3.4.2-blue.svg)


### 2. Firebase for Android
> Sign up & Login

add the dependency to your project `build.gradle` file:
```
buildscript {

  repositories {
    google()  // Google's Maven repository
  }

  dependencies {
    classpath 'com.google.gms:google-services:4.3.5'  // Google Services plugin
  }
}

allprojects {
  repositories {
    google() 
  }
}
```
add the dependency to your project `app/build.gradle` file:
```
apply plugin: 'com.google.gms.google-services'  // Google Services plugin

android {
  // ...
}

dependencies {
  implementation platform('com.google.firebase:firebase-bom:26.7.0')
  implementation 'com.google.firebase:firebase-analytics'
  implementation 'com.google.firebase:firebase-auth'
  implementation 'com.google.firebase:firebase-firestore'
}

```
