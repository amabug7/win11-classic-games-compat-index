# Win10 / Win11 老游戏兼容层选型与 DLL 放置规范

老游戏在现代 Windows 上无法正常运行，90% 以上并非硬件性能不足，而是图形 API、色深、窗口管理或网络协议已被新系统移除或变更。**切忌同时叠加多个同类渲染补丁（例如同时放 `CnC-DDraw` 和 `dgVoodoo2` 的 `ddraw.dll`）**，否则会直接导致启动秒退。

## 1. 四步定位决策树

1. **双击完全没反应 / 弹窗提示缺失 `.dll`**：
   - 先检查路径是否含中文、是否缺 `DirectX 9.0c (d3dx9_xx.dll)` / `VC++ 2005–2022` / Windows 旧版组件 `DirectPlay`。
   - 可使用 [OGlink 系统环境检测](https://oglink.cn/detect) 快速定位缺失运行库。
2. **能听到声音但黑屏 / 256 色紫屏绿屏 / 切屏后花屏**：
   - 典型 DirectDraw 兼容问题。西木引擎（红警2 / 泰伯利亚之日）优先用 **CnC-DDraw**；其余 2D 老游戏优先 **DDrawCompat**；需要强行升分辨率或同时修 D3D8/9 则用 **dgVoodoo2**。
   - 详见 [老游戏花屏与色彩异常修复](https://oglink.cn/faq/4.html)。
3. **3D 画面撕裂、贴图缺失、过场动画黑屏**：
   - 先区分「3D 渲染（`D3D8.dll` / `Glide`）」与「视频解码器（Bink / Indeo / MPEG）」。
   - 使用 **dgVoodoo2** 时，务必从 `MS/x86/` 目录复制 32 位 DLL（即使系统是 64 位 Windows，老游戏本体仍是 32 位进程），放到游戏主程序 `.exe` 同级目录。详见 [dgVoodoo2 完整配置教程](https://oglink.cn/faq/16.html)。
4. **局域网联机搜不到房间**：
   - Win10/Win11 已移除 IPX/SPX 协议，需通过 **IPXWrapper** 转发至 UDP，并在配置工具中显式勾选物理主网卡、放行防火墙。详见 [IPXWrapper 局域网联机四步分流](https://oglink.cn/news/oldgame-lan-ipxwrapper)。

## 2. 常见避坑清单

- **32 位 vs 64 位 DLL 放错**：绝大多数 1995–2008 年经典单机为 32 位程序，必须复制 `x86` 版包装 DLL。
- **叠加多个 `ddraw.dll`**：更换兼容层前，先删除旧的 `ddraw.dll`、`ddraw.ini` 及 `dgVoodoo.conf`。
- **安装在 `C:\Program Files (x86)\`**：老游戏直接向安装目录写存档会触发 UAC 虚拟化，导致存档被重定向至 `%LOCALAPPDATA%\VirtualStore\`，表现为「重开游戏存档消失」。建议一律安装到非系统盘纯英文目录（如 `D:\Games\...`）。

完整图文对比见：[老游戏兼容层怎么选：dgVoodoo、DDrawCompat 与社区补丁](https://oglink.cn/news/oldgame-compat-layer-select-guide)。
