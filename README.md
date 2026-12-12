# Win11 经典老游戏兼容修复与排查索引

Classic PC Games Compatibility Index for Windows 10 / Windows 11.

这个仓库整理 1995–2005 年间经典 PC 游戏在 Windows 10 / Windows 11 上常见的启动与运行问题：黑屏、花屏、颜色错乱、画面拉伸、切屏卡死、局域网搜不到房、存档消失、输入法冲突等，并按症状给出兼容层选型和排查顺序。

> 适用范围：仅面向 Windows 电脑（Windows 10 / Windows 11）上的运行环境排查。本仓库只收录文字文档与索引链接，不托管任何游戏文件、游戏镜像或第三方二进制程序。文中提到的兼容工具请到其官方页面获取。

## 先做 3 项基础检查

很多"打不开"并不是游戏本身坏了，而是系统环境。动手换兼容层之前，先确认：

1. **安装路径**：游戏目录不要放在 `C:\Program Files` 或带中文、空格的路径下。UAC 的 VirtualStore 重定向会让存档和配置文件写到别处，表现为"存档消失、设置不生效"。建议放在 `D:\Games\<游戏名>` 这类纯英文短路径。细节见 [docs/windows-basics.md](docs/windows-basics.md)。
2. **旧版组件**：不少老游戏依赖 DirectPlay。Windows 10/11 默认不启用，需要在「启用或关闭 Windows 功能 → 旧版组件」里手动打开 DirectPlay。
3. **显示设置**：先确认系统缩放（DPI）与游戏分辨率的关系。4K 屏 150% 缩放下，老游戏常见的"画面拉扁、鼠标点不准"多半源于此，可在游戏 exe 的兼容性设置里勾选「替代高 DPI 缩放行为 → 应用程序」再对比。

想先快速定位是系统环境还是游戏本身的问题，可以用 [OGlink 环境检测](https://oglink.cn/detect) 做一次在线体检（浏览器本地检测，覆盖系统版本、分辨率、DPI 缩放、颜色深度等 12 项基础指标），再回到下面的索引对症排查。

## 症状 → 兼容层快速选型

| 症状 | 常见原因 | 优先尝试 |
|---|---|---|
| 黑屏有声音、Alt+Tab 切屏卡死 | DirectDraw 全屏独占与现代桌面合成冲突 | [DDrawCompat](https://github.com/narzoul/DDrawCompat) 或 [cnc-ddraw](https://github.com/FunkyFr3sh/cnc-ddraw)（西木系游戏） |
| 花屏、颜色错乱（紫绿条纹） | 8/16 位色深调色板在新显卡驱动下失效 | DDrawCompat；或先切窗口化验证 |
| Glide 游戏打不开 / 画面异常 | 现代显卡不再支持 3dfx Glide | [dgVoodoo2](https://dege.freeweb.hu/dgVoodoo2/) 的 Glide 包装 |
| Direct3D 3–9 老游戏黑屏、贴图错误 | 旧版 Direct3D 接口与新驱动不兼容 | dgVoodoo2 的 DirectX 包装 |
| 只能全屏、想窗口化运行 | 游戏本身不支持窗口模式 | [DxWnd](https://sourceforge.net/projects/dxwnd/) |
| 局域网搜不到房 / IPX 联机失效 | Windows Vista 起已移除 IPX/SPX 协议 | [IPXWrapper](https://github.com/solemnwarning/ipxwrapper)（IPX over UDP） |
| 输入法打不出字 / 一打字就卡 | 新版微软拼音与老游戏输入框冲突 | 开启「使用以前版本的微软拼音输入法」，见 [docs/windows-basics.md](docs/windows-basics.md) |
| 存档消失 / 设置重启就还原 | 游戏装在 Program Files，写入被 UAC 重定向 | 换到非系统盘英文路径，或以管理员身份运行一次对比 |

各兼容层的适用边界与"不要混放多套 DLL"的原则，见 [docs/compat-layers.md](docs/compat-layers.md)。

## 经典 PC 游戏单作排查索引

每款游戏列出在 Win10/Win11 上最高频的症状与首选排查方向，深度步骤见链接的单作页面。

| 游戏 | 高频症状 | 首选方向 | 深度排查 |
|---|---|---|---|
| 红色警戒2 / 尤里的复仇 | Win11 黑屏有声音、切屏卡死、运行卡顿 | cnc-ddraw 渲染 + 单核亲和性 | [单作页](https://oglink.cn/game/red-alert-2-yuri.html) |
| 魔兽争霸3：冰封王座 | Win11 频繁闪退、画面黑边拉伸、局域网搜不到房 | -window 窗口化对比、宽屏补丁、IPXWrapper | [单作页](https://oglink.cn/game/warcraft-3-tft.html) |
| 帝国时代2：征服者 | Win11 草地花屏、画面拉扁、闪退 | UserPatch + DirectDraw 渲染器切换 | [单作页](https://oglink.cn/game/aoe2-conquerors.html) |
| 星际争霸：母巢之战 | Win10/11 画面花屏、颜色错乱、切屏后黑屏 | DDrawCompat / 窗口化 | [单作页](https://oglink.cn/game/starcraft-bw.html) |
| 暗黑破坏神2：毁灭之王 | 全屏花屏、切屏卡死、高分辨率下画面过小 | Glide 包装（dgVoodoo2）或 -w 窗口化 | [单作页](https://oglink.cn/game/diablo-2-lod.html) |
| 英雄无敌3：死亡阴影 | Win11 黑屏、闪退、分辨率不适配 | HD Mod / DDrawCompat | [单作页](https://oglink.cn/game/heroes-3-sod.html) |
| 仙剑奇侠传98柔情版 | 全屏颜色异常、存档路径问题、速度过快 | 窗口化 + 帧率限制 | [单作页](https://oglink.cn/game/pal-98.html) |
| 主题医院 | Win11 启动异常、语言与分辨率问题 | 开源引擎 [CorsixTH](https://github.com/CorsixTH/CorsixTH) | [单作页](https://oglink.cn/game/theme-hospital.html) |
| 三国群英传7 | 窗口化、16 位色花屏、进战场卡顿、存档路径 | DDrawCompat + 路径与权限检查 | [排障记录](https://oglink.cn/news/sango-7-garbled-text-windowed-fix) |

## 排查顺序建议

1. 先做上面的 3 项基础检查（路径、DirectPlay、DPI）。
2. 用窗口化模式启动一次：窗口化正常、全屏异常，问题基本锁定在图形兼容层。
3. 一次只引入一套兼容层，确认有效后再叠加其他调整；无效就撤掉，避免多套 DLL 互相打架。
4. 联机问题先分清是 IPX 协议缺失还是防火墙/网段问题，再决定是否上 IPXWrapper。

## 致谢：上游项目

本索引的方法论建立在这些长期维护的社区项目之上，感谢作者们：

- [DDrawCompat](https://github.com/narzoul/DDrawCompat) — DirectDraw 兼容层（开源）
- [cnc-ddraw](https://github.com/FunkyFr3sh/cnc-ddraw) — 面向西木系等 DirectDraw 游戏的渲染包装（开源）
- [dgVoodoo2](https://dege.freeweb.hu/dgVoodoo2/) — Glide / DirectX 图形包装（作者 Dege 维护的免费软件）
- [DxWnd](https://sourceforge.net/projects/dxwnd/) — 窗口化与兼容性工具（开源）
- [IPXWrapper](https://github.com/solemnwarning/ipxwrapper) — IPX/SPX over UDP 局域网联机（开源）
- [CorsixTH](https://github.com/CorsixTH/CorsixTH) — 主题医院开源引擎（开源）

## 参与补充

遇到索引里没有的游戏或症状，欢迎按 [CONTRIBUTING.md](CONTRIBUTING.md) 的模板提 Issue 或 PR：系统版本、游戏名、具体症状、你验证有效的方案。

## 许可

文档内容以 [MIT License](LICENSE) 发布。文中游戏名称归各自权利方所有，本仓库与游戏发行方无关联。
