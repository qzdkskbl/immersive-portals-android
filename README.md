# 沉浸式传送门：安卓增强（Immersive Portals Android）

<p align="center"><img src="icon.png" alt="icon" width="200"></p>

让 [Immersive Portals](https://modrinth.com/mod/immersive-portals) 5.2.0 在安卓（GLES 渲染层，如 MobileGlues）上不再崩溃，并把传送门该有的画面效果完整保留下来，同时兼容 Sodium。

- 游戏版本：Minecraft 1.20.1 / Fabric / Java 17
- 模组 ID：`imm_ptl_android`

## 下载

**最新版：[Releases → v1.3.2](https://github.com/qzdkskbl/immersive-portals-android/releases/latest)**

直链（永久有效）：

```
https://github.com/qzdkskbl/immersive-portals-android/releases/download/v1.3.2/ImmersivePortalsAndroid-1.3.2.jar
```

## 它解决什么

Immersive Portals 用 `gl_ClipDistance` 做「门框前方裁剪」，这个变量在 GLES 环境里是保留名。MobileGlues 把桌面 GLSL 翻译到 GLES 时直接拒绝编译，粒子着色器校验失败，渲染线程随之空指针崩溃——也就是安卓玩家装好 IP 一进世界就闪退。

本模组不关掉裁剪（那样门会变成能看穿的墙），而是把裁剪改写成逐片元实现：

- 顶点着色器把 `gl_ClipDistance[i]` 换到自定义 varying；
- 片元着色器按裁剪距离 `discard`；
- 剥掉 GLES 不认的 `#extension GL_EXT_clip_cull_distance` 声明。

同一套改写也作用在 Sodium 的区块着色器编译点上，所以钠可以一起开着用（0.5.13）。

## 功能

- **逐片元裁剪**：解决 MobileGlues / GLES 下传送门着色器编译失败导致的崩溃，保留门前裁剪画面效果。
- **Sodium 兼容**：适配 Sodium 0.5.13 的区块着色器。
- **内置中文教程库**：基础 / 进阶 / 高阶三档，共 10 篇；Ore UI 与 Material You 两套皮肤；内置浏览器可实时抓取官方 wiki（站内链接页内跳转，缓存 7 天）；B 站视频条目读出标题、UP 主、时长与简介并交给外部打开（Java 版没有视频解码器，游戏内无法直接播放画面）。
- **汉化补全**：补齐官方 5.2.0 缺的 8 条中文命令文案（`sculpt`、`reset_shape`、`night_vision` 等），不需要手改语言文件。
- **进服提示**：进入世界约 4 秒后，在聊天栏列出未安装的联动模组（Pehkui、Gravity Changer（qouteall fork）、MiniScaled），每条可点击复制 Modrinth 下载链接；可在模组设置里关闭。
- **创造模式分类**：「沉浸式传送门」分类收纳传送门辅助方块、命令法杖、传送门法杖，并从原版分类中移除，不重复出现。
- **三个入口**：主界面语言按钮上方图标、暂停菜单右上角、Mod Menu 里 IP 配置页左下角，另外按 O 键随时打开教程库。

## 安装

1. 把 `MobileGluesFix-*.jar` 从 `mods` 目录删掉（两者改写同一批着色器，留着必冲突）。
2. 把 `ImmersivePortalsAndroid-1.3.2.jar` 放进 `mods`。
3. 必需：Immersive Portals 5.2.0（`immersive-portals-5.2.0-mc1.20.1-fabric.jar`，其内置的 imm_ptl_core、q_misc_util、cloth-config 无需单独安装）、Fabric API、Fabric Loader 0.15 以上、渲染器 MobileGlues 2.0.1 以上。
4. 建议保留：`sodium-fabric-0.5.13+mc1.20.1.jar`、`modmenu-7.2.2.jar`。
5. 可选的光影：Iris 1.7.6（5.2.0 只允许恰好 1.7.6；Sodium 同理只允许恰好 0.5.13）。

## 联动模组

与 Immersive Portals 联动的模组（装了才会有对应功能，进服提示会检查）：

| 模组 | 作用 | 下载 |
| --- | --- | --- |
| Pehkui | 缩放体型、长距离伸手 | https://modrinth.com/mod/pehkui |
| Gravity Changer (qouteall fork) | 改变重力方向 | https://modrinth.com/mod/gravity-api-fork |
| MiniScaled | 把一个小世界缩小带在身边 | https://modrinth.com/mod/miniscaled |

## 版本说明

### 1.3.2

- 加上模组图标（`assets/imm_ptl_android/icon.png`，256×256 PNG，`fabric.mod.json` 的 `icon` 字段），Mod Menu、Mod 列表里会显示；
- 仓库根目录附 `ImmersivePortalsAndroid-1.3.2-source.zip`（完整源码 + 构建脚本 + README/LICENSE，第三方依赖 jar 未打包）。

### 1.3.1

- 进服提示的缺失联动模组改为 Pehkui、Gravity Changer（qouteall fork）、MiniScaled；
- 教程库「联动模组与常见坑」补 MiniScaled；
- `fabric.mod.json` 的 suggests 更新（`gravity_changer_q`、`mini_scaled`）。

### 1.3.0 及更早

- 1.3.0：上一版教程库 / 内置浏览器完善；
- 1.2.0：初版完整功能（逐片元裁剪、教程库、双皮肤、汉化补全）；
- 1.0.0 起的前身是 MobileGluesFix，已由本模组取代。

## 许可

[Apache-2.0](LICENSE)