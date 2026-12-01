# wuwa · lily

鸣潮同人 Android ROM，首个产品是魅族 20 Pro（`wuwa_m2391`）。Android 17 对应项目版本 `lily`，系统保留设备代号 `m2391`，方便 Recovery 和 A/B OTA 校验机型。阿布原画内置为产品开机画面。

## 源码

`default.xml` 派生自 Google 的 Android 17 正式版 `android-17.0.0_r1`（CP2A）。`snippets/security.xml` 将合并后源码与 Google 安全标签一致的仓更新至 `android-security-17.0.0_r3`。`snippets/lily.xml` 固定 SM8550 CAF HAL、Flyme vendor、Linux 6.18 内核和模块，并选用 LineageOS 的 Make、Soong、内核打包和旧硬件兼容实现。项目的分仓方式参考 [PixelOS Android 17](https://github.com/PixelOS-AOSP/android_manifest/tree/seventeen)。

| 项目仓 | Android 源码路径 | wuwa 维护内容 |
| --- | --- | --- |
| android_manifest | .repo/manifests | 上游标签、仓库与提交映射 |
| android_build | build/make | 选择 AOSP system_server 类路径，保留 inline 内核与 OTA 规则 |
| android_build_soong | build/soong | 硬件构建扩展，允许纯 AOSP 的资源叠加层只链接 framework-res |
| android_art | art | CP2A 上移植运行时生成的应用镜像只读保护 |
| android_packages_modules_Bluetooth | packages/modules/Bluetooth | 蓝牙协议栈与控制器输入校验等 11 月安全修复 |
| android_packages_services_Telephony | packages/services/Telephony | CP2A 上移植 USSD 用户隔离、呼叫转移联系人访问校验及卫星授权异常修复 |
| android_frameworks_native | frameworks/native | 保留 libgui_vendor 兼容层并移植输入、显示和 Binder 安全修复 |
| android_frameworks_av | frameworks/av | 合并 Google CP2A 发布线与 11 月安全媒体修复，移植动态 HIDL USB 音频路由修复 |
| android_vendor_wuwa | vendor/wuwa | 手机产品配置、阿布开机画面和 OTA 目标 |
| android_device_meizu_m2391 | device/meizu/m2391 | 产品注册与设备配置 |
| android_hardware_qcom-caf_common | hardware/qcom-caf/common | 高通音频 multilib 配置 |
| android_vendor_qcom_opensource_agm | hardware/qcom-caf/sm8550/audio/agm | AGM 的架构和编译兼容 |
| android_hardware_qcom_display | hardware/qcom-caf/sm8550/display | 开机分辨率和 Linux 6.18 ION 兼容 |
| android_development | development | CP2A 上合入 Google 11 月安全分支的修复 |
| android_frameworks_base | frameworks/base | CP2A 上合入 Google 11 月安全分支的修复 |
| android_frameworks_opt_telephony | frameworks/opt/telephony | CP2A 上合入 Google 11 月安全分支的修复 |
| android_packages_apps_Settings | packages/apps/Settings | CP2A 上合入 Google 11 月安全分支的修复 |
| android_packages_modules_Nfc | packages/modules/Nfc | CP2A 上合入 Google 11 月安全分支的修复 |
| android_packages_modules_Uwb | packages/modules/Uwb | CP2A 上合入 Google 11 月安全分支的修复 |
| android_packages_providers_TelephonyProvider | packages/providers/TelephonyProvider | CP2A 上合入 Google 11 月安全分支的修复 |
| android_packages_services_Telecomm | packages/services/Telecomm | CP2A 上合入 Google 11 月安全分支的修复 |
| android_system_fs_fs_mgr | system/fs/fs_mgr | CP2A 上合入 Google 11 月安全分支的修复 |

以上仓库均使用 `lily` 分支。项目尚在本地开发，先把表中各仓作为同级目录放到 Linux 的 `~/wuwa/repos/`。公开到 GitHub 时使用同一组织下的同名仓库。`wuwa` remote 的相对 URL 让同一份 manifest 可以从本地或 GitHub 使用。调整自有仓后，先提交代码，再更新清单中对应的 SHA。

## 构建

使用 x86-64 Linux 和大小写敏感文件系统。安装 Android 平台构建依赖、Git LFS 和 Google repo，预留源码和输出空间。源码目录与项目仓库分开放置。

```bash
mkdir -p ~/wuwa/src
cd ~/wuwa/src
git lfs install
repo init -u "file://$HOME/wuwa/repos/android_manifest" -b lily \
    --git-lfs --depth=1 --no-use-superproject
repo sync -c -j12 --no-clone-bundle
export SOONG_INCREMENTAL_ANALYSIS=false
source build/envsetup.sh
lunch wuwa_m2391 cp2a userdebug
m nothing
m -j24 wuwa
```

在 `out/target/product/m2391/` 核对 OTA 和同名的 `.zip.sha256sum` 文件。包名使用 OTA 内的构建时间，按北京时间取八位日期，例如 `WuWaROM-lily-20261201-m2391-Community-Stable.zip`。完整构建、OTA 离线检查和刷机验证分别记录在维护工作区的 `docs/wuwa.md`。
