# 星潭沉眠 · StarPool

一段约六分钟的 PICO 全空间水下旅程。跟随水母的舒展和收拢呼吸，伸手接近鱼群，随鲸鸣下潜，再沿着十二米的微光回到水面。

## 体验

- 授予手部追踪权限后，向前伸手，再向后划水。靠近水母或轻点生物，观察它们的回应。
- 也可以使用「前行」按钮，或停下动作，让水流带你走完全程。
- 开场只允许小范围移动。下潜、观鲸和结尾期间由剧情接管移动。
- 完成七幕旅程后，可在浅滩与深海间自由探索。

## 构建

本仓库为单应用 Android Spatial 工程，包名为 `com.yidianmofa.starpool.underwater`。使用 JDK 17、Android SDK 35、Gradle 8.13、AGP 8.13.2 和 PICO Spatial SDK 6.3.4。目标架构为 arm64-v8a。

配置 Android SDK 后，从根目录执行以下命令。

```sh
./gradlew testDebugUnitTest assembleRelease
```

Windows 可使用 `gradlew.bat testDebugUnitTest assembleRelease`。Release 构建生成一个未签名的 APK，由 PICO Vibe Lab 统一签名。运行所需的场景资源已预打包，构建无需启动空间编辑器。

## 字体

应用使用 Noto Serif SC 字体子集，许可文本见 [OFL](app/src/main/assets/NotoSerifSC-OFL.txt)。
