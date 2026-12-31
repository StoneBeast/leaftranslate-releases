# Leaf Translate · Windows x64

选中文字按 **Alt + Q**，在浮窗里对比多种翻译结果。也可以按 **Alt + E** 输入原文，或按 **Alt + C** 读取剪贴板。快捷键被占用时请查看系统托盘菜单。

[下载最新正式版](https://github.com/StoneBeast/leaftranslate-releases/releases/latest) · [全部版本](https://github.com/StoneBeast/leaftranslate-releases/releases)

## 安装与更新

1. 选择正式版附件中的 `LeafTranslate-v版本号-windows-x64.zip`，另可下载同名的 `.sha256` 校验文件。GitHub 自动生成的 Source code 压缩包不含应用程序。
2. 在 PowerShell 中运行 `Get-FileHash .\文件名.zip -Algorithm SHA256`，将结果和校验文件中的首段十六进制值比对。
3. 解压后运行 `leaftranslate.exe`。升级时先在托盘中退出旧版，再将新版解压到原目录。用户配置保存在程序目录之外。
4. 在「设置 → 关于」点击「检查更新」。程序会查询此公开仓库的最新正式版，下载和安装由你确认。

## 使用前请注意

默认启用 Google 网页翻译和划词自动翻译。通过校验的原文会发送给全部已启用的在线服务。处理敏感信息前，请在「设置 → 翻译设置」关闭划词自动翻译，在「翻译服务」检查服务开关。

Google 和 Bing 的网页接口可能因站点变化而失效。网易有道翻译服务由有道智云提供。使用有道或自定义 AI 需自行配置服务，可能产生费用。请查看压缩包随附的隐私、服务和第三方许可说明。

本仓库只用于发布 Windows 成品。反馈问题时请勿附带密钥、私有地址、完整配置或敏感原文。
