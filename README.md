# DeepSeek Harness · macOS Intel 构建仓库

本仓库不存放官方源码，只用 GitHub Actions 从官方仓库 `deepseek-ai/deepseek-harness` 拉取指定 tag 的源码，在 Intel macOS runner (`macos-15-intel`) 上构建 **Intel (x86_64)** 的安装包（DMG + 更新 ZIP）。

默认源码版本：`dsh-v0.3.0-rc.5`（当前最新 RC，对应 npm `next` 通道）。

## 为什么需要自建工作流

官方 `.github/workflows/macos-intel-package.yml` 使用自托管 ARM64 macOS runner + Apple Developer 签名/公证证书，外部用户无法直接复用。本工作流改用 GitHub 托管 Intel runner，并调用官方内置的 `package:desktop:mac:x64:unsigned` 目标生成未签名安装包。

## 构建方法

1. 打开本仓库 **Actions → Build DeepSeek Harness · macOS Intel (x64) → Run workflow**
2. `source_ref`：填官方 tag（如 `dsh-v0.3.0-rc.5`）或分支；默认最新 RC
3. `create_release`：勾选后自动生成 GitHub Release 并附带 DMG / ZIP / SHA256SUMS

也可以直接向 `main` 分支 push 触发构建（不自动创建 Release）。构建完成后可在 Actions 的 Artifacts 或 Release 页面下载。

## 安装（Intel Mac）

1. 双击 DMG，把 `DeepSeek Harness.app` 拖到「应用程序」
2. 由于未做 Apple 签名与公证，首次打开如被 Gatekeeper 阻止，在终端执行：

   ```bash
   xattr -cr "/Applications/DeepSeek Harness.app"
   ```

   然后右键应用 →「打开」，或在「系统设置 → 隐私与安全性」中允许。
3. 校验文件完整性：

   ```bash
   shasum -a 256 -c SHA256SUMS.txt
   ```

## 校验与限制

- 工作流会校验 `uname -m = x86_64`、tag 与 `package.json` 版本一致，并对 DMG 内的主程序执行 `lipo -info` 确认包含 `x86_64`。
- 产物为**未签名**版本：自动更新、某些沙箱/权限能力可能受限，仅建议开发预览使用。若要正式签名与公证，需自备 Apple Developer 证书并配置 `CSC_LINK` / `CSC_KEY_PASSWORD` / `APPLE_*` 等 secrets，改用官方 `--skip-notarization` 或签名流程。
- GitHub 托管 Intel runner 标签 `macos-15-intel` 计划于 2027-08 退役，届时需迁移到自选自托管 Intel Mac。
