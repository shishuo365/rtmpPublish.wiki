## Minimum SDK
Minimum Required SDK 是指您的应用所能支持的最低 Android 版本， 由 API 级别表示。为支持尽可能多的设备，您应将其设置成可让您的应用提供核心功能集的最低可用版本。 如果应用的任何功能只能在更新版本的 Android上运行，并且不属于核心功能集的关键功能，则可仅当在支持该功能的版本上运行时启用该功能（请参阅支持不同平台版本）。  

针对此项目，Minimum SDK的选择取决于[核心功能](https://github.com/shishuo365/rtmpPublish/wiki/%E6%A0%B8%E5%BF%83%E5%8A%9F%E8%83%BD)和安卓版本的市场分布，下面详细列出:  
#### 核心功能
* 前后置摄像头预览
* 前后置摄像头预览动态切换

Class                             | API | Deprecated since API
----------------------------------|-----|----------------------
android.hardware.Camera           | 1   | 21
android.hardware.Camera.open      | 9   |
android.hardware.Camera.setDisplayOrientation | 8   |
android.hardware.camera2          | 21  |
android.view.SurfaceView          | 1   |
android.view.SurfaceHolder        | 1   |
android.graphics.ImageFormat      | 8   |

* 横竖屏预览
* 横竖屏预览动态切换

Class                             | API | Deprecated since API
----------------------------------|-----|----------------------
android.content.pm.ActivityInfo   | 1   |

* 麦克风录制

Class                             | API | Deprecated since API
----------------------------------|-----|----------------------
android.media.AudioRecord         | 3   |
android.media.AudioFormat         | 3   |
android.media.MediaRecorder.AudioSource | 1 |
java.nio.ByteBuffer               | 1   |

* H.264硬件编码
* H.264软件编码
* AAC硬件编码
* AAC软件编码
* RTMP封装推送
* 自动对焦
* 手动对焦

Class                             | API | Deprecated since API
----------------------------------|-----|----------------------
android.hardware.Camera.AutoFocusMoveCallback | 16 |

* 美颜
* 录制MP4
* 录制FLV
* 录屏直播
* 自定义滤镜


#### 安卓版本的市场分布
国际市场，[谷歌Google Play商店的统计数据](https://developer.android.com/about/dashboards/index.html#Platform)（截止于2016年8月1日）  

Version       | Codename           | API | Distribution 
--------------|--------------------|-----|-------------
2.2           | Froyo              | 8   | 0.1%
2.3.3 - 2.3.7 | Gingerbread        | 10  | 1.7%
4.0.3 - 4.0.4 | Ice Cream Sandwich | 15  | 1.6%
4.1.x         | Jelly Bean         | 16  | 6.0%
4.2.x         | Jelly Bean         | 17  | 8.3%
4.3           | Jelly Bean         | 18  | 2.4%
4.4           | KitKat             | 19  | 29.2%
5.0           | Lollipop           | 21  | 14.1%
5.1           | Lollipop           | 22  | 21.4%
6.0           | Marshmallow        | 23  | 15.2%

国内市场，[腾讯TalkingData的统计数据](https://www.talkingdata.com/index/#/device/os/zh_CN)（2016年第四季度）  

Version       | Codename           | API | Distribution 
--------------|--------------------|-----|-------------
4.2.x         | Jelly Bean         | 17  | 5.25%
4.3           | Jelly Bean         | 18  | 4.57%
4.4           | KitKat             | 19  | 31.37%
5.0           | Lollipop           | 21  | 8.47%
5.1           | Lollipop           | 22  | 22.78%
6.0           | Marshmallow        | 23  | 13.95%

国内市场，[阿里云友盟+的统计数据](http://www.umindex.com/)  
友盟+官网升级，暂缺数据...


根据以上数据，选择 API 16 基本上可以覆盖市面上95%的机型；

**参考:**  
[什么是 API 级别？](https://developer.android.com/guide/topics/manifest/uses-sdk-element.html#ApiLevels)  
[API 级别在 Android 中的使用](https://developer.android.com/guide/topics/manifest/uses-sdk-element.html#uses)  
