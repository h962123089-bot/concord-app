# Concord

基于开源 FlClash（Concord 内核）的 Android 改版，UI 参考 Bowel 的卡片化布局，配色为现代 Material 风：
跟随系统深浅色、蓝色种子色、大圆角卡片。功能与 FlClash 一致
（订阅、JS 脚本覆写、TUN/VPN、测速、规则、日志）。

本仓库只放补丁与云编译流水线：GitHub Actions 克隆上游 FlClash 指定提交、
应用 `patches/` 下补丁、编译 arm64 release APK 并发布到 Releases。

- 应用名：Concord
- 包名：`com.h962123089.concord`（可与原版 FlClash 共存）
- 签名：debug 签名，仅供自用测试

上游项目遵循 GPL-3.0，本仓库补丁同此协议。
