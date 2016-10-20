### Características
- minSdkVersion: Android 4.4 (API 19) -> 73,9% of devices
- targetSdkVersion: Android 7.0 (API 24)
- Internacionalización
- MVP (model-view-presenter)

### Librerías
- [OpenCV 3.1.0](http://sourceforge.net/projects/opencvlibrary/files/opencv-android/3.1.0/OpenCV-3.1.0-android-sdk.zip/download) (OpenCV4Android)
- [jacoco-android-gradle-plugin](https://github.com/arturdm/jacoco-android-gradle-plugin) (task for JaCoCo unit test coverage reports)

#### Opcionales 
- [Data Binding](https://developer.android.com/topic/libraries/data-binding/) (data binding)
- [Dagger 2](http://google.github.io/dagger/) (dependency injection)
- [MPAndroidChart](https://github.com/PhilJay/MPAndroidChart) (chart view / graph view)
- [Realm](https://realm.io/) (database)
- [Android Material Intro Screen](https://github.com/TangoAgency/material-intro-screen/) (intro screen)

### Consideraciones
- Utilizaremos la nueva API `android.hardware.Camera2` en dispositivos con API>=21 y `android.hardware.camera` en el resto para garantizar la compatibilidad. [+Info](http://stackoverflow.com/a/28066081/6305235)