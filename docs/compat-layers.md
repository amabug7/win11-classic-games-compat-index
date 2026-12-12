# 兼容层选型说明

Win10/Win11 上跑老游戏，绝大多数图形与联机问题靠"兼容层"解决：把游戏调用的旧接口（DirectDraw、Glide、旧版 Direct3D、IPX）翻译成现代系统能理解的调用。工具不多，但分工明确，选错或混用反而会引入新问题。

## 四类工具的分工

### DDrawCompat / cnc-ddraw：DirectDraw 游戏

- 适用：1996–2001 年以 DirectDraw 为主的 2D 游戏，如红色警戒2、星际争霸、帝国时代2、英雄无敌3。
- 解决：黑屏有声音、花屏与调色板错乱、Alt+Tab 切屏卡死、全屏独占冲突。
- 区别：[DDrawCompat](https://github.com/narzoul/DDrawCompat) 通用性强、配置项多；[cnc-ddraw](https://github.com/FunkyFr3sh/cnc-ddraw) 对西木系（C&C / 红警）游戏针对性优化，渲染后端可选 OpenGL / Direct3D 9 / GDI。
- 用法要点：把 DLL 放到游戏 exe 同目录即可生效；先用默认配置验证，不要一上来改一堆参数。

### dgVoodoo2：Glide 与旧版 Direct3D

- 适用：3dfx Glide 游戏（暗黑破坏神2 的 Glide 模式等）以及 Direct3D 3–9 时代的 3D 游戏。
- 解决：Glide 游戏无法启动、旧 Direct3D 黑屏/贴图错误、想用现代分辨率渲染老画面。
- 说明：[dgVoodoo2](https://dege.freeweb.hu/dgVoodoo2/) 是作者 Dege 长期维护的免费软件（非开源），请从官网获取；通过自带控制面板（dgVoodooCpl）配置分辨率与缩放方式。

### DxWnd：窗口化与行为修正

- 适用：本身只支持全屏、或全屏下鼠标/帧率行为异常的游戏。
- 解决：强制窗口化、限制帧率、修正鼠标捕获与窗口位置。
- 说明：[DxWnd](https://sourceforge.net/projects/dxwnd/) 是开源工具，靠注入方式工作，个别杀毒软件可能误报，请从官方页面获取并自行判断。

### IPXWrapper：局域网联机

- 适用：依赖 IPX/SPX 协议的局域网联机游戏（红警2、星际争霸、暗黑破坏神、英雄无敌3 等）。Windows Vista 起系统已移除 IPX 协议，没有开关可以重新打开。
- 原理：[IPXWrapper](https://github.com/solemnwarning/ipxwrapper) 把 IPX 数据包封装进 UDP，在现代局域网上传输。
- 用法要点：把 DLL 复制到游戏目录，并按系统位数运行包内的 directplay 注册表文件；联机双方都要装，且处于同一网段。

## 不要混放多套兼容层

这是最常见的二次故障来源：

1. **同一目录只放一套图形兼容层。** DDrawCompat、cnc-ddraw、dgVoodoo2 都可能提供同名 DLL（如 `ddraw.dll`），混放时谁先被加载全靠运气，症状会变得不可复现。
2. **一次只改一个变量。** 引入新工具前先备份游戏目录；验证无效就完整撤掉，再试下一套。
3. **窗口化是诊断手段，不只是偏好。** 窗口化正常、全屏异常，说明问题在图形路径；窗口化也异常，先回到路径、权限、DirectPlay 等基础检查（见 [windows-basics.md](windows-basics.md)）。
4. **联机层与图形层可以叠加**（如 cnc-ddraw + IPXWrapper），因为它们处理的是不同接口；同类工具之间不要叠加。

## 选型速记

- 2D 即时战略 / 回合制花屏黑屏 → DDrawCompat 或 cnc-ddraw
- Glide / 早期 3D 游戏 → dgVoodoo2
- 只想窗口化、限帧 → DxWnd
- 局域网搜不到房 → IPXWrapper
- 以上都无效 → 回到基础检查，并确认游戏文件完整、路径为纯英文、未装在 Program Files 下
