# WestPlay 拉拉货 + 客车管家

基于 **WestPlay**（原作者 enes-less）及其国内改良版 **WestPlay CN Vision**（LucianLuu）的插件整合项目，给欧卡2客车模式增加一个更实用的任务 App，同时保留并增强拉拉货。

- **客车管家 1.2.0**：旅游/合约任务浏览、真实停靠站、已到访标记、实时价格、单价/公里、起点客运站导航、离我最近排序
- **拉拉货 1.5.0**：原有货运/货物市场功能、实时价格、单价/公里、离我最近排序
- **设置 1.0.0**：默认排序、独立个人声明页、作者署名、支持链接、反馈 Q 群
- 合并后端 `westplay_lala.dll`，共用连通 WestPlay 的本地回环桥
- **车机 GIF 动态壁纸**：安装器会应用 GIF 壁纸补丁，动态壁纸不会停在第一帧

## 下载

发布页：[Releases](https://github.com/fsrm0v0/WestPlay-Lala-Coach/releases)

- `WestPlay-Lala-Coach-1.7.0-Setup.exe`：**单文件一键安装包**，推荐分享给别人使用；会自动检测/安装 WestPlay 3.1.2，替换旧插件并安装“客车管家”“拉拉货”“设置”
- `WestPlay-Lala-Coach-1.7.0-full.zip`：完整包，包含 **WestPlay 3.1.2 官方安装器**、插件安装包、源码包、许可证和安装说明
- `WestPlay-Lala-Coach-1.7.0.zip`：仅插件包（需要自己先安装 WestPlay 3.1.2）
- `WestPlay-Lala-Coach-1.7.0-source.zip`：WestPlay 源码快照 + 3.1.2 UI 源码 + 插件源码
- `WestPlay-Lala-Coach-Uninstall.exe`：一键卸载整个 WestPlay 和本插件（不删除欧卡2游戏本体、存档和其他第三方插件）

## 安装

最简单的方式：直接下载并双击 `WestPlay-Lala-Coach-1.7.0-Setup.exe`。

- 安装器会自动查找 WestPlay；如果还没安装，会启动随包的 WestPlay 3.1.2 官方安装器。
- 安装器会自动备份并替换旧版 `lala`、`coach`、`settings` 插件和共享 DLL，然后重新安装三个 App。
- 安装过程中会提示退出 ETS2 和 WestPlay；请从右下角托盘完全退出 WestPlay 后按回车继续。

完整包 ZIP 也内置了同样的 `Setup.cmd`，解压后双击即可；手动安装方式如下：

1. 完全退出欧卡2和 WestPlay。
2. 解压完整包，运行 `WestPlay_3.1.2_x64-setup.exe` 安装 WestPlay。
3. 如果 WestPlay 自动启动，先退出它。
4. 运行 `Install.cmd`，或执行：

   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File ".\WestPlay-Lala-Coach-1.7.0\install.ps1"
   ```

5. 启动欧卡2，打开 WestPlay，在 Home 中选择“客车管家”“拉拉货”或“设置”。

仅插件包：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File ".\install.ps1"
```

安装器支持 WestPlay 官方默认安装位置 `%LOCALAPPDATA%\WestPlay` 和游戏目录里的 `WestPlay`，会自动识别当前使用的 WestPlay，把三个 App 装进该 WestPlay 的 `ui\plugins`，把共享 DLL 装进游戏目录的插件目录。安装器会自动备份旧的 DLL、App 和 `plugins.json`。安装器还会修改 WestPlay 的支持页和侧边栏：左下角 B站 / GitHub / 爱发电按钮改为本项目作者链接，“支持我”页按钮改为作者爱发电，并在侧边栏新增“个人声明”页面。补丁会同时更新本地 UI 文件和 `westplay.exe` 内嵌的同伴界面，并修改 exe 内置支持链接；保留 `.bak-ui-时间` 备份。WestPlay 更新后重新运行安装器即可。

## 客车管家主要功能

- 合约任务 / 旅游任务切换
- 实时价格与 `€xx.xx/km`
- 按距离、价格、单价/公里、离我最近、停靠站数、时长排序
- 搜索只匹配起点和终点，不匹配中途停靠站
- 起点客运站导航：读取任务的 `sourceStop`，选择附近道路节点，调用游戏原生导航
- 站点显示/隐藏和已到访标记
- **不自动接单**；接单仍在游戏任务市场完成，接单后游戏自动导航到最终目的地

## 设置

新增独立 App“设置”，内容包括：

- 客车管家/拉拉货默认排序设置
- 独立“个人声明”页面：项目基于 WestPlay 及国内改良版，新增与游戏内容相关的 App；后续视情况继续添加公司、车库、银行等相关 App；个人制作可能有未测试出的 bug，问题欢迎 Q 群反馈，个人承诺永不收费
- 原作者与国内改良版作者
- 我的 B站、爱发电、GitHub
- 问题反馈 Q 群：**917481530**

## 兼容性

- Euro Truck Simulator 2 **1.62.4.2**
- WestPlay **3.1.2 CN Vision** 或带 `westplay-plugin-host/1` 的版本
- 导航和实时价格使用当前版本地址，游戏升级后可能需要适配

## 许可证与原作者

- 原作者：**enes-less**；原项目：<https://github.com/enes-less/WestPlay>
- 国内改良版作者：**LucianLuu**；项目：<https://github.com/LucianLuu/WestPlay-CN-Vision>
- 本项目基于 WestPlay 及其国内改良版修改和扩展，并按 **GNU GPLv3** 分发；许可证见 [LICENSE](LICENSE)
- 第三方组件声明见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)
- 本仓库不是 WestPlay 官方发行版；原作者不承担本修改版的维护责任
- 维护者：**fsrm0v0**：<https://github.com/fsrm0v0/WestPlay-Lala-Coach>
- 我的 B站：<https://space.bilibili.com/1745471205>
- 我的爱发电：<https://afdian.com/a/FSRM_0v0>
- 问题反馈 Q 群：**917481530**
- 个人承诺：**永不收费**

## 源码

- 插件源码、WestPlay 源码快照和 3.1.2 UI 源码都放在发布包 `WestPlay-Lala-Coach-1.7.0-source.zip` 中。
- 源码包中的 `README-SOURCE.md` 说明了版本对应、修改内容和构建方式。
- 本仓库不包含任何私有签名密钥。

## 版本

- 合并安装包：1.7.0
- 客车管家：1.2.0
- 拉拉货：1.5.0
- 设置：1.0.0
