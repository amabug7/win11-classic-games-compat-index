# Win10 / Win11 经典老游戏兼容修复索引（Classic Games Compatibility Index）

面向 Windows 10 / Windows 11（含 24H2）玩家的经典 PC / DOS 老游戏实测兼容索引表。按「典型故障 → 推荐兼容层 / 社区引擎 → 排查要点 → 完整分步方案」整理，不提供盗版镜像、破解补丁或序列号，专注**运行环境与图形/输入/联机兼容排障**。

> 在线环境快速排查与运行库检测：[OGlink 系统环境检测](https://oglink.cn/detect) ｜ 完整方案库：[OGlink 老游戏修复站](https://oglink.cn/games)

---

## 一、核心兼容层与工具速查

在动手修改兼容模式前，先分清问题属于「图形渲染」「局域网协议」「系统代码页」还是「16 位程序架构」：

| 工具 / 引擎 | 适用底层接口 / 场景 | 典型解决故障 | 详细指南 |
|---|---|---|---|
| **CnC-DDraw** | DirectDraw（西木引擎优先） | 红警2 / 尤里的复仇黑屏有声、24H2 退出卡死、切屏花屏 | [兼容层选型指南](https://oglink.cn/news/oldgame-compat-layer-select-guide) |
| **DDrawCompat** | DirectDraw 1–7（2D 经典） | 256 色花屏、紫屏绿屏、Alt+Tab 切屏黑屏、帧速异常 | [花屏/色彩异常修复](https://oglink.cn/faq/4.html) |
| **dgVoodoo2** | DirectDraw / D3D 1–9 / Glide | 3D 场景花屏、高分辨率缩放、D3D8 启动崩溃 | [dgVoodoo2 配置教程](https://oglink.cn/faq/16.html) |
| **IPXWrapper** | 旧版 IPX/SPX 局域网协议 | 红警2 / 星际1 / 帝国2 局域网建房看不到房间 | [IPXWrapper 四步分流](https://oglink.cn/news/oldgame-lan-ipxwrapper) |
| **DOSBox / js-dos** | 16 位 DOS 实模式游戏 | 64 位 Win11 无法直接运行 1990s DOS 经典作 | [金庸群侠传 DOSBox 配置](https://oglink.cn/game/jyqxz.html) |
| **CorsixTH** | 《主题医院》开源重制引擎 | 16 位原版无法启动、高清分辨率与简体中文支持 | [主题医院 CorsixTH 教程](https://oglink.cn/game/theme-hospital.html) |

更多底层原理与 DLL 放置规范见 [`guides/compat-layers.md`](guides/compat-layers.md)。

---

## 二、25 款高频经典 PC / DOS 游戏 Win11 实测索引

### 1. 即时战略 / 策略战棋（RTS / SLG）

| 游戏名称 | 高频 Win10/Win11 故障 | 首选修复路径 | 实测分步方案 |
|---|---|---|---|
| **红色警戒2：尤里的复仇** | 黑屏有声、`FATAL String Manager`、24H2 退出卡死、局域网无房间 | `CnC-DDraw` + 高 DPI 替代 + `IPXWrapper` | [查看方案](https://oglink.cn/game/red-alert-2-yuri.html) |
| **魔兽争霸Ⅲ：冰封王座** | 分辨率改不了、宽屏拉伸、过场黑屏、游戏内打不了中文 | 显卡纵横比 + 注册表 `reswidth/resheight` + 微软拼音兼容 | [查看方案](https://oglink.cn/game/warcraft-3-tft.html) · [中文输入修复](https://oglink.cn/faq/24.html) |
| **帝国时代2：征服者** | 无法打开、256 色花屏、1080P/2K 宽屏黑边、局域网联机 | `UserPatch 1.5` + DirectDraw 渲染补丁 | [查看方案](https://oglink.cn/game/aoe2-conquerors.html) |
| **星际争霸：母巢之战** | 切屏黑屏、画面缩左上角、提示 CD-ROM、宽屏拉伸 | `DDrawCompat` + `-full` + `IPXWrapper` | [查看方案](https://oglink.cn/game/starcraft-bw.html) |
| **英雄无敌3：死亡阴影** | 启动黑屏、花屏、分辨率异常、窗口化 | HD 高清补丁渲染层 + 16 位色深 + 注册表键值 | [查看方案](https://oglink.cn/game/heroes-3-sod.html) |
| **三国群英传7** | 界面方块字乱码、启动黑屏闪退、窗口化运行 | Big5 代码页 + 16 位色深 + DirectDraw 渲染层 | [查看方案](https://oglink.cn/game/sango-7.html) |
| **三国群英传2** | 开始游戏闪退、256 色花屏、全屏黑边、繁体乱码 | DirectDraw 补丁 + Big5 代码页 + 窗口化 | [查看方案](https://oglink.cn/game/sango-2.html) |
| **三国志曹操传** | 移动速度过快、鼠标点不准、宽屏画面拉扁 | 限帧 + DPI 坐标修正 + 保持纵横比缩放 | [查看方案](https://oglink.cn/game/sanguo-caocao.html) |
| **傲世三国** | 兼容模式冲突、花屏渲染、显卡拉伸、存档丢失 | `dgVoodoo2` + DEP 例外 + `VirtualStore` 排查 | [查看方案](https://oglink.cn/game/fate-dragon.html) |
| **盟军敢死队2：勇往直前** | 启动黑屏、动作速度过快、1024×768 错位、存档写不进 | 高分辨率补丁 + 限帧 + `VirtualStore` 权限 | [查看方案](https://oglink.cn/game/commandos-2.html) |

### 2. 动作 / 射击 / 竞速（ACT / FPS / RAC）

| 游戏名称 | 高频 Win10/Win11 故障 | 首选修复路径 | 实测分步方案 |
|---|---|---|---|
| **反恐精英 CS 1.6** | 切 D3D 打不开、进游戏无菜单、小窗黑边、准星发飘 | `-gl` OpenGL 启动参数 + 显卡缩放 + 原始鼠标输入 | [查看方案](https://oglink.cn/game/cs-16.html) |
| **GTA：罪恶都市** | 宽屏拉伸、鼠标无法转视角、倒车卡死、读档闪退 | `SilentPatch` + `WidescreenFixesPack` + 30 帧锁帧 + DEP | [查看方案](https://oglink.cn/game/gta-vice-city.html) |
| **流星蝴蝶剑 9.07** | 启动打不开、进场闪退回桌面、输入法卡顿、鼠标飘移 | 兼容档位 + 切换英文输入法 + 渲染层分流 | [查看方案](https://oglink.cn/game/meteor-907.html) |
| **三角洲特种部队** | 进游戏无声、界面乱码、画面速度异常 | 音频通道 + 代码页 + 限帧渲染三层排查 | [查看方案](https://oglink.cn/game/delta-force.html) |
| **极品飞车5：保时捷之旅** | 宽屏补丁仍拉扁、UI 过小、黑屏花屏 | 宽屏比例补丁 + `dgVoodoo2` 渲染层 | [查看方案](https://oglink.cn/game/nfs-5-porsche.html) |

### 3. 角色扮演 / 模拟经营（RPG / SIM）

| 游戏名称 | 高频 Win10/Win11 故障 | 首选修复路径 | 实测分步方案 |
|---|---|---|---|
| **暗黑破坏神2：毁灭之王** | 启动黑屏、切屏卡顿、宽屏拉伸、帧速异常 | Glide 包装器（`-3dfx`）+ `MaxFPS=60` 锁帧 | [查看方案](https://oglink.cn/game/diablo-2-lod.html) |
| **仙剑奇侠传98柔情篇** | 256 色花屏、中文乱码、走位过快、存档消失 | `dgVoodoo2` / `DxWnd` 窗口化 + `VirtualStore` 存档路径 | [查看方案](https://oglink.cn/game/pal-98.html) |
| **仙剑奇侠传三** | 点开始没反应、3D 花屏、过场动画黑屏、存档丢失 | `dgVoodoo2` `D3D8.dll` + 视频解码器 + `VirtualStore` | [查看方案](https://oglink.cn/game/pal-3.html) |
| **轩辕剑3外传：天之痕** | 启动无反应、最小化黑屏、花屏弹窗、存档不见 | 16 位色深 + 片头解码器 + `dgVoodoo2` + `VirtualStore` | [查看方案](https://oglink.cn/game/sword-3-tian.html) |
| **剑侠情缘2** | 过场动画黑屏、无法播放、无声、256 色花屏 | 系统解码器 + `dgVoodoo2` 分离排查 + 16 位色 | [查看方案](https://oglink.cn/game/jxqy-2.html) |
| **武林群侠传** | 打不开、窗口化失败、无声、乱码与变速异常 | 音频通道 + 代码页 + 限帧变速三层排查 | [查看方案](https://oglink.cn/game/wlqxz.html) |
| **秦殇** | 宽屏花屏、界面乱码、人物移动速度异常 | 渲染包装层 + 分辨率比例 + 代码页 + 限帧 | [查看方案](https://oglink.cn/game/prince-qin.html) |
| **金庸群侠传（1996 DOS）** | 64 位系统无法运行、乱码、无声、速度过快 | `DOSBox`（`dos/声卡/cpu/sdl` 四节配置） | [查看方案](https://oglink.cn/game/jyqxz.html) |
| **大富翁4** | 双击闪退、256 色花屏、存档清空、繁体乱码 | 纯英文路径 + 16 位色深 + `DDrawCompat` + `VirtualStore` | [查看方案](https://oglink.cn/game/rich-4.html) |
| **主题医院** | 16 位程序不兼容、闪退、花屏、分辨率过低 | 开源引擎 `CorsixTH` 挂载 `HOSP` 数据目录 | [查看方案](https://oglink.cn/game/theme-hospital.html) |

---

## 三、仓库结构

- `README.md`：全量经典游戏 Win10/Win11 兼容速查总表
- `guides/compat-layers.md`：DirectDraw / D3D8 / Glide / IPX / DOSBox 兼容层选型与 DLL 放置规范
- `data/compat-index.json`：结构化 JSON 兼容数据集，便于脚本检索或二次集成

## 四、贡献与反馈

欢迎提交 Issue 或 PR 补充你在 Windows 10 / Windows 11（请注明系统版本号如 `23H2` / `24H2`、显卡型号及实测有效的补丁参数）下的排障经验。请勿在 Issue 或 PR 中附带游戏本体下载链接、破解补丁或序列号。

License: MIT
