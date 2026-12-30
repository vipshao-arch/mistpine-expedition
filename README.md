# 联盟探险日志

[打开网页试玩](https://vipshao-arch.github.io/mistpine-expedition/) · [互动玩法图鉴](https://vipshao-arch.github.io/mistpine-expedition/guide/)　·　[下载单文件 HTML](https://github.com/vipshao-arch/mistpine-expedition/releases/download/web-v0.9.3/Alliance-Expedition-Log.html)　·　[房主下载 Windows 开服工具](https://github.com/vipshao-arch/mistpine-expedition/releases/download/web-v0.9.3/Alliance-Expedition-Host-win-x64.zip)

**用微信分享给 iPhone 好友**　发送上方「打开网页试玩」的网址。请对方在 Safari 打开，横屏游玩。微信里的 HTML 附件预览无法保证运行游戏。只看玩法可以直接发[长图](guide/guide.jpg)、[九页图鉴](guide/guide.pdf)或[44 秒演示](guide/forest.mp4)。

从十名英雄中选一位，进入不断变化的雾杉林。探索地标、打开宝箱、收集装备。地块会随着移动加载和卸载。趁附近的地形还在记忆中，可以沿原路折返。离得足够远再回去，可能就会遇见一片新林地。

![联盟探险日志 · 好友联机与本地探险](camp.png)

## 选择入口

**自己玩**　选好英雄后，点「本地探险」。进度由当前浏览器保管。希望离线玩，可以下载单文件 HTML，用桌面版 Chrome 或 Edge 打开。网页和本地文件分别存档，尽量使用原浏览器和原路径继续。

**和好友玩**　需要和房主在同一可信局域网。GitHub 提供游戏页面与文件下载，联机由朋友的电脑主持。暂不提供跨公网匹配。

1. 房主下载 Windows 64 位开服工具，完整解压，双击「联盟探险日志-一键开服.exe」。保留黑色窗口。确认网络允许后点「复制邀请」，私下发给朋友。房主自己点「打开游戏」。
2. 朋友在大厅点「加入好友营地」，粘贴完整邀请。网页会打开房主的局域网页面。单文件版可以直接连接房主。也可以直接打开邀请或扫码，手机请横屏。
3. 双方选「进入联机探险」。各自的 3 分钟保护结束后，在相同线路和层数脱战，离开庇护所并探索新地块。进度和战力接近才可能随机相遇。在线安全探险与本地探险都不触发交汇。
4. 交汇时可对战或临时合作。清营后掉落可立即逐件抢拾，5 秒后恢复敌对。同一局不会重复遇到同一人。
5. 离开前先保存返回大厅。风险模式需要脱战静止 5 秒，交汇时无法封存。最后由房主「保存并关服」。重新开服需要新邀请。

在线进度保存在房主电脑。换浏览器、地址或切换单文件与房主网页前，在封存或结算时使用「换设备继续」，生成接续码后退出原档案，再在同一房主的新入口选择「接续档案」。接续码只供本人使用。请勿公开邀请、接续码或控制台地址。

## 如何带回战利品

探索和战斗可以获得积分。达到目标后，终点守卫会现身。点小地图上的金冠可以查看它的位置。想提前结束本局，可以在绿色撤离圈内停留 5 秒。离开范围需要重新计时。

| 操作 | 键鼠默认键位 |
| --- | --- |
| 移动、普攻 | WASD 移动，按住空格连续攻击 |
| 技能 | 用鼠标指向目标，按 Q、E、R、F |
| 开箱、拾取 | 点击宝箱，按左 Shift 拾取附近掉落 |
| 整理背包、查看强化 | I、T |
| 喝药、使用主动装备 | H、C |
| 切换英雄、查看委托、地标交互 | U、M、Y |
| 暂停、保存返回大厅 | Esc |

推荐使用新版桌面 Chrome 或 Edge，开启硬件加速。手机横屏时默认使用双轮盘。如已有键鼠配置，打开「操作设置」切换到「双轮盘」。首次网页载入约 49 MB。清除网站数据或启用无痕浏览可能导致进度丢失。房主程序使用局域网 HTTP 和 WebSocket，仅在可信网络内使用。

## 素材说明

本仓库提供可运行的 WebGL 游戏。公开试玩包含十名可选英雄及其头像、技能图标与动画。英雄及相关美术归各自权利人所有。本作是独立玩法原型。场景、旅人和生物使用 POLYGON 系列素材。宝箱等道具来自 Kay Lousberg 的 [KayKit Dungeon](Licenses/KayKit-Dungeon.txt)。

字体为 Noto Sans SC、Noto Serif SC、Ma Shan Zheng 的子集。详见 [界面字体](Licenses/Forest-UI-OFL.txt)、[标题字体](Licenses/ForestSerif-OFL.txt)、[书法字体](Licenses/ForestBrush-OFL.txt) 与 [Unity 运行时声明](Licenses/Unity-Third-Party-Notices.txt)。各素材沿用各自的许可。
