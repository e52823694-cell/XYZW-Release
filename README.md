# XYZW 游戏助手 · Windows Portable

在浏览器中管理账号、日常任务和多开窗口。解压即可运行，无需安装 Node.js。  
Manage accounts, daily tasks and multiple game windows in your browser. No Node.js installation required.

**[下载 Windows 便携版 · Download ZIP](https://github.com/e52823694-cell/XYZW-Release/releases/latest/download/XYZW-Windows.zip)**　｜　[更新记录 · Releases](https://github.com/e52823694-cell/XYZW-Release/releases)　｜　[English guide](#english-guide)

> 请下载 **XYZW-Windows.zip**。GitHub 的 **Code → Download ZIP** 只包含仓库文档，`latest.txt` 供更新程序使用。  
> Choose **XYZW-Windows.zip**. The **Code → Download ZIP** archive contains documentation only. The updater reads `latest.txt` automatically.

## 中文使用指南

### 第一次运行

1. [下载便携版](https://github.com/e52823694-cell/XYZW-Release/releases/latest/download/XYZW-Windows.zip)，右键选择 **全部解压**，放到有写入权限的文件夹。
2. 双击 **XYZW.exe**。默认浏览器会打开账号管理页。若页面没有出现，双击任务栏通知区域的助手图标，或在助手运行时访问 `http://127.0.0.1:18763/tokens`。
3. 导入自己的账号。先确认角色和服务器，再选择要运行的任务。

### 常用功能

| 想做什么 | 如何操作 |
| --- | --- |
| 执行日常任务 | 选择账号，检查 WebSocket 连接，勾选任务后启动。执行期间保持网页打开。 |
| 同时打开多个账号 | 在多开器中点击窗口顶部的账号名切换账号，按需要调整窗口顺序和各窗口帧率上限。 |
| 同步点击和滑动 | 先将各窗口切到同一界面，再开启同步。购买或消耗资源前请关闭同步，逐个确认。 |
| 检查更新 | 每次全新启动时检查一次。也可右击托盘图标选择 **检查更新**。保留文件名 `XYZW.exe`，方便程序替换。 |
| 退出助手 | 右击托盘图标选择 **退出助手**。仅关闭网页会中断网页任务，托盘程序仍可能运行。 |

### 常见问题

- **重新打开后看不到账号？** 请使用导入时的浏览器、用户配置和本地地址。清除站点数据可能删除本地账号、任务设置和阵容。
- **没有收到更新提示？** 网络超时时会继续运行当前版本。可从托盘重试，或退出助手后[手动下载最新版](https://github.com/e52823694-cell/XYZW-Release/releases/latest/download/XYZW-Windows.zip)并解压到新文件夹。
- **如何反馈问题？** 请在 [Issues](https://github.com/e52823694-cell/XYZW-Release/issues) 提供助手版本、Windows 版本、复现步骤和脱敏后的错误信息。**请勿公开 Token、BIN 文件、登录链接、二维码或含账号信息的截图。**

## English guide

### First launch

1. [Download XYZW-Windows.zip](https://github.com/e52823694-cell/XYZW-Release/releases/latest/download/XYZW-Windows.zip). Choose **Extract All** and select a folder you can write to.
2. Run **XYZW.exe**. If your browser does not open, double-click the system tray icon or visit `http://127.0.0.1:18763/tokens` while the helper is running.
3. Import your own account. Check the character and server before starting any tasks.

### Everyday use

| Goal | Steps |
| --- | --- |
| Run daily tasks | Select an account, check the WebSocket connection, choose tasks and start. Keep the page open. |
| Manage multiple windows | Click the account name above a window to switch accounts. Reorder windows and set individual FPS limits as needed. |
| Sync clicks and scrolling | Open the same screen in each window before enabling sync. Turn it off before purchases or actions that spend resources. |
| Update | The helper checks once per fresh launch. Right-click the tray icon and choose **检查更新** to retry. Keep the filename `XYZW.exe`. |
| Quit | Right-click the tray icon and choose **退出助手**. Closing the page interrupts browser tasks but may leave the tray app running. |

### Troubleshooting

- **Accounts missing?** Use the same browser, profile and local address as before. Clearing site data can remove accounts, task settings and saved lineups.
- **No update prompt?** If the check times out, the current version starts normally. Retry from the tray or quit and [extract the latest ZIP](https://github.com/e52823694-cell/XYZW-Release/releases/latest/download/XYZW-Windows.zip) into a new folder.
- **Reporting a problem?** Include the app version, Windows version, steps and redacted error message in [Issues](https://github.com/e52823694-cell/XYZW-Release/issues). **Never post tokens, BIN files, login links, QR codes or screenshots containing account details.**

---

### 致谢与许可 · Credits and license

本便携版基于 [XYZW Team 的原项目](https://github.com/w1249178256/xyzw_web_helper)，增加了本地启动、多开同步、限帧和签名更新等功能。修改版遵循 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)，仅限非商业使用。第三方资源归各自权利人所有。

Based on [XYZW Team’s original project](https://github.com/w1249178256/xyzw_web_helper), this edition adds a local launcher, synchronized windows, FPS limits and signed updates. The adaptation is licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) for noncommercial use. Third-party assets belong to their respective owners.
