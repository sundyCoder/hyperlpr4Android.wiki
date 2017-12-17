## End to End Chinese License Plate Recognition.
### Android Studio 开发环境配
依赖第三方图像处理库 opencv3.3,使用其中的dnn模块来读取caffe网络和参数。
核心部分采用C++语言，采用jni技术为android提供车牌识别接口， 算法细节请阅读代码以及hyperlpr群讨论。此处主要写一下android端的环境配置说明。

#### 1.Android SDK/NDK的配置。
![](https://github.com/sundyCoder/hyperlpr4Android/doc/1-ndk.png)