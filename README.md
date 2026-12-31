# 字里有光 Android 工程

面向小学至初中阶段的汉字学习应用。应用包含 193 条分年级字卡（含拼音、词语和例句）、触摸书写练习、拼音辨字、8 首古诗、5 篇经典故事改写，以及可输入文字和手指/触控笔书写的本机日记。

## 功能

- 识字：按年级、主题筛选，搜索汉字/拼音/词语，调用设备中文语音朗读。
- 书写：触控画布、田字格辅助显示、撤销和重写。
- 练习：随机拼音辨字题，记录答题数、连续答对和星星。
- 古诗：逐句点读或慢速朗读，附简短赏析。
- 故事：阅读经典故事改写，配有开放式思考问题。
- 日记：输入文字或触摸手写后保存到本机浏览器/WebView 的 localStorage，最多保留最近 40 篇。

数据在 app/src/main/assets/index.html 中的 DATA_TEXT、POEMS、STORIES 数组。新增字卡时按“年级|主题|汉字|拼音|词语|例句”添加一行；扩充古诗或故事分别编辑对应数组。保存的数据只存在本机，不会同步到云端；清除应用数据会删除日记。

## Android Studio 构建

使用 JDK 17、Android SDK Platform 35 打开本工程，执行 :app:assembleDebug。最低支持 Android 6.0（API 23）。构建完成后 APK 位于 app/build/outputs/apk/debug/app-debug.apk。

## GitHub Actions 构建

工程包含 .github/workflows/build-apk.yml。将 ZIP 解压后把工程文件放入自己的 GitHub 仓库，打开 Actions → Build Zi Li You Guang APK → Run workflow。运行完成后从 Artifacts 下载 ZiLiYouGuang-debug-apk。

注意：当前交付的是可构建的 Android 工程和网页源码，不是已签名发布版 APK。