![XYZW · 多开、同步、日常任务与切磋](images/overview.svg)

# XYZW 游戏助手 · Windows Portable

**[下载 Windows 便携版 · Download ZIP](https://github.com/e52823694-cell/XYZW-Release/releases/latest/download/XYZW-Windows.zip)**　｜　[更新记录 · Releases](https://github.com/e52823694-cell/XYZW-Release/releases)　｜　[首次运行](#第一次运行)　｜　[English guide](#english-guide)

在同一页打开五个游戏窗口，选择哪些账号跟随操作，哪些独立运行。解压即可使用，无需安装 Node.js。  
Open five game windows side by side. Choose which ones follow your input and leave the others independent.

[五窗同屏](#五窗同屏)　·　[窗口同步器](#窗口同步器)　·　[日常任务](#日常任务)　·　[切磋系统](#切磋系统)

## 五窗同屏

在 **Token 管理** 勾选已在本机准备好 BIN 数据的账号，点击 **批量进入游戏**。每个窗口都可单独换号、限帧和重新加载。

![五窗同屏，前四窗勾选同步，第五窗独立，五个窗口分别设置不同帧率上限](images/multi.png)

*以上是实际多开器界面。为保护隐私，游戏区使用离线占位画面。截图中的数值是帧率上限，非实测帧率。*  
*Actual window controls with offline placeholders. The numbers show FPS limits, not measured performance.*

| 操作 | 用法 |
| --- | --- |
| 调整顺序 | 拖动窗口左上角的序号到另一个标题栏，或点击 ← / → 微调。 |
| 切换账号 | 点击窗口顶部的账号名，选择尚未打开的账号。 |
| 降低负载 | 各窗口可分别选择 5、10、15、20 或 30 FPS。可先给常用窗口设 30 FPS，其余设 10 FPS。 |
| 腾出画面 | 用 **精简视图** 收起窗口栏，或单独隐藏浮窗。 |

## 窗口同步器

**想让四个窗口一起翻列表，第五个留在原处？** 按上图只勾选前四窗，再按以下步骤操作。

1. 等参与窗口全部登录，进入同一页面，对齐列表位置。确认每个窗口都没有额外弹窗。
2. 点击 **开启操作同步**，核对提示中的窗口数量并确认。
3. 在任意参与窗口内单击、上下拖动或滚动滚轮。其他勾选的窗口会跟随操作，第五窗保持独立。
4. 按 **Esc** 或点击 **停止同步**。更改参与窗口后，需要重新开启同步。

> [!WARNING]
> 同步器会转发操作，包括购买、删除和消耗资源的点击。发现任一窗口画面不同步，立即按 **Esc**。涉及资源的操作请逐窗确认。

## 日常任务

选择角色后点击 **连接 WebSocket**，勾选任务并检查执行设置，再点 **执行或继续已选功能**。任务按角色保存设置，已完成的当日任务会跳过。中断后在同一浏览器继续，可结合服务器进度和本地断点恢复。

![日常任务实拍，左侧按任务分类，右侧显示已选功能、处理进度、执行控制和工作日志](images/daily.png)

## 切磋系统

进入 **游戏功能 → 切磋**。从游戏好友、俱乐部成员或跨区好友中选择对手，也可以直接输入游戏 ID，点击 **查询对手**。

![切磋功能实拍，展示成员来源、搜索、对手查询、切磋次数和导出按钮](images/spar.png)

**查询不会自动开战。** 核对对手和阵容，设置切磋次数，再点 **开始切磋**。可查看胜率并导出数据。比较两套阵容时，建议固定同一对手和切磋次数，分别记录结果。

## 中文使用指南

> 请下载 **XYZW-Windows.zip**。GitHub 的 **Code → Download ZIP** 只包含仓库文档，`latest.txt` 供更新程序使用。  
> Choose **XYZW-Windows.zip**. The **Code → Download ZIP** archive contains documentation only. The updater reads `latest.txt` automatically.

### 第一次运行

1. [下载便携版](https://github.com/e52823694-cell/XYZW-Release/releases/latest/download/XYZW-Windows.zip)，右键选择 **全部解压**，放到有写入权限的文件夹。
2. 双击 **XYZW.exe**。默认浏览器会打开账号管理页。若页面没有出现，双击任务栏通知区域的助手图标，或在助手运行时访问 `http://127.0.0.1:18763/tokens`。
3. 导入自己的账号。先确认角色和服务器，再选择要运行的任务。

**运行与更新**　执行网页任务时请保持页面打开。每次全新启动会检查一次更新。右击托盘图标可选择 **检查更新** 或 **退出助手**。请保留文件名 `XYZW.exe`。

### 常见问题

- **重新打开后看不到账号？** 请使用导入时的浏览器、用户配置和本地地址。清除站点数据可能删除本地账号、任务设置和阵容。
- **没有收到更新提示？** 网络超时时会继续运行当前版本。可从托盘重试，或退出助手后[手动下载最新版](https://github.com/e52823694-cell/XYZW-Release/releases/latest/download/XYZW-Windows.zip)并解压到新文件夹。
- **如何反馈问题？** 请在 [Issues](https://github.com/e52823694-cell/XYZW-Release/issues) 提供助手版本、Windows 版本、复现步骤和脱敏后的错误信息。**请勿公开 Token、BIN 文件、登录链接、二维码或含账号信息的截图。**

## English guide

### First launch

1. [Download XYZW-Windows.zip](https://github.com/e52823694-cell/XYZW-Release/releases/latest/download/XYZW-Windows.zip). Choose **Extract All** and select a folder you can write to.
2. Run **XYZW.exe**. If your browser does not open, double-click the system tray icon or visit `http://127.0.0.1:18763/tokens` while the helper is running.
3. Import your own account. Check the character and server before starting any tasks.

### Feature tour

- **[Five windows](#五窗同屏)** — Select accounts with local BIN data in **Token 管理**, then click **批量进入游戏**. Drag the numbered handles to reorder windows. Click a name to switch accounts. Each window has its own FPS limit.
- **[Window sync](#窗口同步器)** — Align the screens, check **同步** on the windows you want to link, then click **开启操作同步**. A click, vertical drag or wheel scroll in any linked game window is mirrored to the others. Press **Esc** to stop. Purchases and deletions can also be mirrored. Stop sync before spending resources or whenever screens diverge.
- **[Daily tasks](#日常任务)** — Connect via WebSocket, select tasks and run them. Completed daily tasks are skipped. Resume in the same browser to use saved progress.
- **[Sparring](#切磋系统)** — Pick a member or look up an opponent by game ID. Review the lineup, set the number of matches and select **开始切磋**. Looking up a player does not start a fight. Review the win rate or export the results.

### Updates and shutdown

| Goal | Steps |
| --- | --- |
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
