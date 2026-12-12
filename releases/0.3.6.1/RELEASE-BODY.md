# FramePair 0.3.6.1

[English](#changes) · [简体中文](#更新内容)

## Changes

- Auto Ratio Correction can now adjust width and height by up to 1% each, with no 8-pixel cap. For example, a 3496 × 1966 photo can be cropped to 3488 × 1962 for an exact 16:9 ratio.
- FramePair now prefers the crop that keeps the most of your photo. It repeats edge pixels only when no crop fits within the limit.
- Fixed a rounding issue that could slightly distort corrected thumbnails.

## Requirements and installation

Requires an Apple Silicon Mac with macOS 26.0 or later. Download the DMG from GitHub Releases or check for updates from the app menu.

## Integrity

FramePair and the DMG are Developer ID signed and notarized by Apple, with their notarization tickets stapled. The update ZIP carries a Sparkle Ed25519 signature.

```text
57f9382603090947e2a7088fba87c2c2df5bf7c5f05a919e40902b22d5059956  FramePair-0.3.6.1-macOS-arm64.dmg
7ed346b914ffde879af14f7c28c768eb66561ebd0c42fa20a427c72908bbff9b  FramePair-0.3.6.1-macOS-arm64.zip
```

## 更新内容

- 自动比例校正现在允许宽高各调整最多 1%，取消了 8 像素上限。例如，3496 × 1966 的照片可居中裁切为 3488 × 1962，精确匹配 16:9
- 优先选择保留画面最多的裁切方案。只有在允许范围内无法通过裁切达到目标比例时，才复制边缘像素补齐
- 修复了取整误差导致校正后的缩略图比例略有偏差的问题

## 系统要求与安装

适用于运行 macOS 26.0 或更高版本的 Apple Silicon Mac。可从 GitHub Releases 下载 DMG，也可从应用菜单检查更新。

## 完整性

FramePair 应用与 DMG 均使用 Developer ID 签名，通过 Apple 公证并装订票据。更新 ZIP 带有 Sparkle Ed25519 签名。

```text
57f9382603090947e2a7088fba87c2c2df5bf7c5f05a919e40902b22d5059956  FramePair-0.3.6.1-macOS-arm64.dmg
7ed346b914ffde879af14f7c28c768eb66561ebd0c42fa20a427c72908bbff9b  FramePair-0.3.6.1-macOS-arm64.zip
```
