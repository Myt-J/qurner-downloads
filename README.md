# Qurner Windows 下载

本仓库提供 Windows 软件、使用说明和界面预览。桌面应用源码不在本仓库分发。

- **[下载 Windows 0.2.4 安装程序](https://github.com/Myt-J/qurner-downloads/releases/latest/download/Qurner-Setup.exe)**
- [下载完整 ZIP](https://github.com/Myt-J/qurner-downloads/releases/download/v0.2.4/Qurner-0.2.4-Windows-x64.zip)
- **[在线浏览界面](https://myt-j.github.io/qurner-downloads/)**
- [下载离线预览 HTML](https://github.com/Myt-J/qurner-downloads/releases/latest/download/qurner-preview.html)
- [使用说明](使用说明.md) · [所有发行版](https://github.com/Myt-J/qurner-downloads/releases)

## 安装与运行

**Edge 提示“很少有人下载”？** 确认来自本仓库后，点击下载项右侧 **“…” →“保留”**；若有第二次确认，再选择 **“显示更多” →“仍然保留”**。[完整说明与校验方法](下载提示说明.md)。这条下载提示本身不是软件启动报错，不需要关闭安全保护。

需要 Windows x64、D 盘与 WebView2 Runtime。推荐下载 Qurner-Setup.exe，双击并选择“安装并打开”；ZIP 用户完整解压到 D 盘后双击 Install-D.cmd。安装后可直接打开 D:\Apps\Qurner\Qurner.exe 或同目录 Qurner.lnk。首次打开为空书库，请导入自己的书。

软件提供阅读统计：累计时长、书库内读完数、7/30 天图表和阅读历程。只计入已加载内容的前台阅读；旧累计时长保留，逐日明细从新版本开始积累，不倒推历史。升级保留原书库与原数据目录。

支持 EPUB / TXT / PDF、收藏夹与元数据、目录和脚注、插图、阅读进度、书签、高亮批注、四种主题、备份恢复、中文/英文、自定义快捷键与多窗口。原始书籍只读。

## 预览说明

在线与离线预览使用虚构书名、自拟正文和固定配色封面，可体验完整功能布局与交互。TXT 可读取选定文本；EPUB / PDF 展示示例正文。数据只保存在浏览者自己的浏览器，不上传到此仓库。目录迁移、原文件重定位和更新为流程演示。

## 当前版本说明

0.2.0 用户请从本页手动升级一次；0.2.4 起可在应用设置中检查公开更新，无需 GitHub 登录或访问令牌。安装更新仍需确认。本版没有 Windows 发布者证书签名，新文件可能继续出现下载信誉提示。卸载保留阅读数据；备份不包含原始电子书。分发包保留第三方组件的许可声明。

本仓库仅提交发布说明和网页预览；软件包通过 Releases 提供，不包含桌面应用源码、签名私钥、个人书库或开发日志。


## 0.2.4 更新
修复导入结果的键盘焦点和夜间配色，提高护眼主题计数可读性；新导入 TXT 支持财务数字及带空格章名，旧书定位保持兼容。新增带出处复制、按书籍/收藏夹筛选后导出 Markdown/TXT，以及 EPUB/TXT/PDF 跳转后返回原位置。
