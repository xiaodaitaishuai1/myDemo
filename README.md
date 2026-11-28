# myDemo · Android 开发示例集

这个工程把常见的 Android 开发问题做成了可以单独打开的小示例。从应用首页点一个标签就能进入对应页面，适合一边操作，一边对照 Activity 和控件源码。

## 从哪个示例开始

| 想看的效果 | 源码入口 |
| --- | --- |
| 点赞时的按钮动画 | [LikeActivity](app/src/main/java/com/example/glidedemo/activity/LikeActivity.kt) · [shinebuttonlib](shinebuttonlib/) |
| 首次使用时高亮某个控件 | [GuideViewActivity](app/src/main/java/com/example/glidedemo/activity/GuideViewActivity.kt) · [guideview](guideview/) |
| 滚动列表中的吸顶效果 | [CeilingActivity](app/src/main/java/com/example/glidedemo/activity/CeilingActivity.kt) |
| 从设备相册读取照片 | [AlbumsActivity](app/src/main/java/com/example/glidedemo/activity/AlbumsActivity.kt) |
| 在本机读写 Room 数据 | [RoomActivity](app/src/main/java/com/example/glidedemo/activity/RoomActivity.kt) |

完整的标签列表和页面跳转集中在 [MainActivity](app/src/main/java/com/example/glidedemo/activity/MainActivity.kt)。如果只想研究图片缩放，可以直接从 [GestureViews](GestureViews/) 和 [subsampling](subsampling/) 两个模块读起。

## 运行示例

1. 用 Android Studio 打开仓库根目录，使用 JDK 17，安装 Android SDK Platform 34。
2. 同步 Gradle，选择 `app`，在 Android 8.0（API 26）或更高版本的设备或模拟器上运行。
3. 在首页点「点赞」「吸顶」或「新手引导」体验对应示例。
