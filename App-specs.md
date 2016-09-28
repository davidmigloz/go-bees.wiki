### Características
- minSdkVersion: Android 4.4 (API 19) -> 73,9% of devices
- targetSdkVersion: Android 7.0 (API 24)
- Internacionalización
- MVP (model-view-presenter)

### Librerías
- [OpenCV 3.1.0](http://sourceforge.net/projects/opencvlibrary/files/opencv-android/3.1.0/OpenCV-3.1.0-android-sdk.zip/download) (OpenCV4Android)

#### Opcionales 
- [Butter Knife](https://github.com/JakeWharton/butterknife) (field and method binding)
- [Dagger 2](http://google.github.io/dagger/) (dependency injection)
- [MPAndroidChart](https://github.com/PhilJay/MPAndroidChart) (chart view / graph view)
- [Realm](https://realm.io/) (database)

### Consideraciones
- Utilizaremos `android.hardware.Camera` en vez de la nueva API `android.hardware.camera2` (API >=21) para garantizar la compatibilidad con KitKat.