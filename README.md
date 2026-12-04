# CosplayCollection-VR
Cosplay Collection HDRP v1.40 · Windows 64 位 VR 插件

安装
退出游戏，把压缩包里的全部内容解压到 Cosplay_Collection.exe 所在的文件夹。解压后，两个 .cmd 启动文件应与游戏的 .exe 并排。普通和 VR 模式都会使用这个目录里的角色、服装和游戏存档。
换电脑时，把这个 ZIP 复制过去，解压到目标电脑上同版本游戏的根目录即可。盘符、目录名和 Windows 用户名可以不同。加载框架、.NET 运行库和第一次启动时需要的 Unity 库都已随包附带。
目标环境为能运行本游戏的 Windows 10/11 x64 电脑。要玩 VR，还需要能运行 PC VR 的显卡、已连接的头显，以及在这台电脑上配置好的 SteamVR 或 Virtual Desktop OpenXR 运行时。
如果这个目录已经装有其他 BepInEx 插件，请先备份已有的 winhttp.dll、doorstop_config.ini 和 BepInEx/core。本包使用 BepInEx 6 IL2CPP，并附有适配本游戏的运行库。如果你原先开启了 Doorstop 来加载其他插件，可以保留已有的兼容 Doorstop 配置。

选择启动方式
普通模式　双击「启动普通模式.cmd」，也可以直接双击 Cosplay_Collection.exe。
VR 模式　先连接头显，再双击「启动VR模式.cmd」。切换模式时先退出当前游戏。

用 Steam Link 进入 VR
1. 在电脑上打开 Steam，在头显里打开 Steam Link 并连接这台电脑。
2. 进入 SteamVR，等到头显和手柄都已识别。使用 Steam Link 时，SteamVR 应是当前的 OpenXR 运行时，可在电脑端 SteamVR 的「设置 → OpenXR」中查看。
3. 在电脑桌面或头显里的桌面视图中，双击游戏目录下的「启动VR模式.cmd」。

用 Virtual Desktop 进入 VR
在头显里通过 Virtual Desktop 连接电脑，然后从串流桌面运行「启动VR模式.cmd」。使用 SteamVR 作为 OpenXR 运行时时，先在 Virtual Desktop 里启动 SteamVR；使用 VDXR 时，先在 Virtual Desktop Streamer 里选好 VDXR。

第一次启动
第一次启动 VR 时，插件会用包里附带的 Unity 库在本地生成游戏适配文件，进入画面可能比平时慢。以后会复用生成的文件。如果只看到电脑窗口，先确认头显串流已连接，并确认启动的是 VR 入口。加载记录在 BepInEx/LogOutput.log。

常用操作（PICO / Touch）
游戏主菜单　右手指向希望放置菜单的位置，短按并松开右手 A 键。菜单会正面朝向你。再按一次收起，换个方向重新打开就能换位置。用右扳机点击或拖动滑条。
腕部菜单　短按并松开左手 X，抬起左手查看。按住左握把再点按左摇杆，可以把游戏主菜单叫回眼前。
镜头移动　左摇杆前后或横移。右摇杆左右转身，上下调整视点高度。
镜头俯仰　右手离开菜单，按住右握把（扳机下方），转动手腕可左右转头、抬头和低头。点按右摇杆恢复水平视角。

第三方组件与许可位于 CosplayVR-Docs/ThirdParty。
