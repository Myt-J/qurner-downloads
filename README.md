# Qurner Windows 下载

本仓库提供 Windows 软件、使用说明和界面预览。桌面应用源码不在本仓库分发。

- **[下载 Windows 0.2.0 完整软件包](https://github.com/Myt-J/qurner-downloads/releases/download/v0.2.0/Qurner-0.2.0-Windows-x64.zip)**
- **[在线浏览界面](https://myt-j.github.io/qurner-downloads/)**
- [下载离线预览 HTML](https://github.com/Myt-J/qurner-downloads/releases/download/v0.2.0/qurner-preview.html)
- [使用说明](使用说明.md) · [所有发行版](https://github.com/Myt-J/qurner-downloads/releases)

## 安装与运行

**Edge 提示“很少有人下载”？** 确认来自本仓库后，点击下载项右侧 **“…” →“保留”**；若有第二次确认，再选择 **“显示更多” →“仍然保留”**。[完整说明与校验方法](下载提示说明.md)。这条下载提示本身不是软件启动报错，不需要关闭安全保护。

需要 Windows x64、D 盘与 WebView2 Runtime。完整解压 ZIP 到 D 盘，双击 Install-D.cmd 安装，之后使用安装目录里的 Launch-Qurner.cmd 启动。首次打开为空书库，请导入自己的书。

支持 EPUB / TXT / PDF、收藏夹与元数据、目录和脚注、插图、阅读进度、书签、高亮批注、四种主题、备份恢复、中文/英文、自定义快捷键与多窗口。原始书籍只读。

## 预览说明

在线与离线预览使用虚构书名、自拟正文和固定配色封面，可体验完整功能布局与交互。TXT 可读取选定文本；EPUB / PDF 展示示例正文。数据只保存在浏览者自己的浏览器，不上传到此仓库。目录迁移、原文件重定位和更新为流程演示。

## 当前版本说明

0.2.0 内置更新检查仍连接旧私有源，公开下载用户请从此仓库的 Releases 获取新版。本版没有 Windows 发布者证书签名。卸载保留阅读数据；备份不包含原始电子书。分发包保留第三方组件的许可声明。

本仓库仅提交发布说明和网页预览；软件包通过 Releases 提供，不包含桌面应用源码、签名私钥、个人书库或开发日志。
