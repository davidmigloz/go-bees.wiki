### Init library
```java
OpenCVLoader.initAsync(OpenCVLoader.OPENCV_VERSION_2_4_13, this, mLoaderCallback);
```
```java
OpenCVLoader.initAsync(OpenCVLoader.OPENCV_VERSION_3_1_0, this, mLoaderCallback);
```

### Highgui -> Imgcodecs / Videoio 
The functionality in `Highgui` has been split into two additional modules:

- Imgcodecs (imread / imwrite...).
- Videoio (VideoCapture, VideoWriter).

```java
Highgui.imread(fileName, Highgui.CV_LOAD_IMAGE_GRAYSCALE)
Highgui.imread(fileName)
Highgui.imwrite(photoPath, mBgr);
Highgui.imencode(".bmp", frame, mem);
...
```
```java
Imgcodecs.imread(fileName, Imgcodecs.CV_LOAD_IMAGE_GRAYSCALE)
Imgcodecs.imread(fileName)
Imgcodecs.imwrite(photoPath, mBgr);
Imgcodecs.imencode(".bmp", frame, mem); 
...
```

### Drawing functions: Core -> Imgproc
```java
Core.circle(..); 
Core.line(...);
```
```java
Imgproc.circle(..);
Imgproc.line(..);
```