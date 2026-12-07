# AC-leran 工程大纲

> **代码快照**：`master` @ `13f0d8ee`  
> **整理日期**：2026-12-06  
> **覆盖范围**：定位、技术栈、目录、构建、运行时、模块、协议、配置、资源、风险、扩展点  
> **阅读约定**：`source/src/server.cpp:4528` 表示「文件:行号」，均对应当前提交的真实代码，可直接跳转核对。

---

## 0. 摘要（先读这一段）

AC-leran 是 **AssaultCube（Cube 引擎分支）1.3 系列源码的 fork**。它不是新引擎，而是一个高度自包含的传统 C++ 游戏工程：

- **一个仓库 = 引擎 + 游戏 + 全部美术资源 + 脚本配置 + 服务器工具**；
- **约 5.9 万行 C++**（`source/src` 90 个 `.cpp/.h`），2310 个 Git 跟踪文件，工作区约 72 MB（不含 `.git`）；
- 客户端**内置本地服务器**：单机、局域网、联机共用同一套 `server.cpp` 逻辑；
- 网络层用 **ENet 1.3.6（可靠 UDP）**，协议版本 1300；命中由客户端计算、服务器校验结算（半权威模型）；
- UI / 菜单 / HUD / 管理命令大量由自研 **CubeScript**（`config/*.cfg`）驱动，C++ 只提供原语；
- 渲染是 **OpenGL 固定功能管线（无 GLSL shader）**，刻意兼容老硬件；
- 构建是**手写 Makefile + 四套 IDE 工程**并存（Make / Visual Studio / Xcode / Code::Blocks），没有 CMake、没有自动化测试。

一句话：**这是一个「引擎 + 内容 + 运维脚本」全在单体仓库里的老派 FPS 工程，改代码之前先理解它的配置驱动和客户端内置服务器模型。**

---

## 1. 项目速览

| 项 | 值 |
| --- | --- |
| 项目名 | AC-leran（AssaultCube fork） |
| 上游 | `assaultcube/AC`（GitHub），本仓库跟踪 1.3 开发线 |
| 远程 | `git@github.com:arno-sh/AC-leran.git`，分支 `master` |
| 当前提交 | `13f0d8ee`（历史上多次 revert/重提 “editor camera bugfix”） |
| 版本号 | `AC_VERSION 1302`；未定义 `PRODUCTION` 时为 `-1302`（开发版 1.3.0.2） |
| 网络协议 | `PROTOCOL_VERSION 1300`；服务器可用 `SERVER_PROTOCOL_VERSION` 覆盖（`server.h:5`） |
| Demo 格式 | `DEMO_VERSION 2`，魔数 `ASSAULTCUBE_DEMO` |
| 主要语言 | C++（C++98 风格；无命名空间、无异常、自研容器） |
| 脚本 | 自研 CubeScript（`command.cpp`），玩家/服务端/UI 配置全部是脚本 |
| 渲染 | OpenGL 固定功能管线 + 扩展检测（`rendergl.cpp:52`），SDL2 建窗 |
| 音频 | OpenAL + Ogg Vorbis 流式播放 |
| 网络 | ENet 1.3.6，内嵌 `source/enet` |
| 第三方头文件 | SDL2 2.0.14、zlib、libjpeg、libogg、libvorbis、OpenAL、`GL/glext.h`（`source/include`） |
| 产物 | `ac_client`、`ac_server`、`ac_master`（Windows 为 `.exe`） |
| 支持平台 | Windows（2000~11）、Linux、macOS（含 Xcode 工程） |
| 项目文档 | `README.md`、`CONTRIBUTING.md`、`GOVERNANCE.md`、`SECURITY.md`、`docs/`、`source/dev_tools/*.txt` |

---

## 2. 技术栈与依赖

### 2.1 运行期依赖

| 领域 | 选型 | 代码位置 | 说明 |
| --- | --- | --- | --- |
| 窗口/输入/计时 | SDL2 + SDL2_image | `main.cpp` | 事件循环、键鼠、窗口、PNG/JPEG 解码 |
| 渲染 | OpenGL 固定管线 | `rendergl.cpp`、`rendercubes.cpp`、`rendermodel.cpp` | 无 shader，靠 `GL_EXT_*`/`GL_ARB_*` 扩展探测 |
| 音频 | OpenAL（1.1 API） | `openal.cpp`、`audiomanager.cpp` | 3D 音源、位置衰减 |
| 音频解码 | Ogg Vorbis | `oggstream.cpp` | 音乐/音效流式播放 |
| 网络 | ENet 1.3.6 | `source/enet`、`protocol.cpp` | 可靠 UDP、多通道 |
| 压缩 | zlib + 自研 zip 读取 | `stream.cpp`、`zip.cpp` | `.cgz` 地图 gzip、自动下载解包 |
| 图像编码 | 内置 JPEG 编码 + libjpeg 解码 | `jpegenc.h`、`main.cpp` | 截图/地图预览 |
| 加密/签名 | Tiger 哈希 + ed25519/ge25519 | `crypto.cpp`、`crypto_tools.h` | 证书、服务器密钥、密码哈希 |
| 脚本 | 自研 CubeScript | `command.cpp`、`config/*.cfg` | 变量、别名、命令、钩子 |
| 容器 | 自研 `vector`/`hashtable`/`ringbuf` | `tools.h:319/545/674` | 无 STL 依赖 |

### 2.2 构建期依赖

| 平台 | 编译器/工具 | 库 |
| --- | --- | --- |
| Linux | `clang++`（Makefile 默认）、`make`，可选 `g++` | SDL2、SDL2_image、OpenAL、vorbisfile、zlib、X11（`libsdl2-dev …`） |
| Windows（MSVC） | Visual Studio + `source/vcpp/assaultcube.sln` | 预编译 `.lib` 在 `source/lib`，DLL 在 `bin_win32` |
| Windows（MinGW） | `mingw32-make PLATFORM=MINGW`（`source/src/mingw.bat`） | 同上，`-L../lib` |
| macOS | Xcode 工程 + `source/xcode/Frameworks` | SDL2/SDL2_image/Ogg/Vorbis framework 已随仓库提供 |

---

## 3. 目录地图

```text
AC-leran/
├─ assaultcube.sh / .bat      客户端启动器（按 uname 选 bin_unix 二进制）
├─ server.sh / .bat           服务器启动器（默认读 config/servercmdline.txt）
├─ server_wizard.sh / .bat    ac_server --wizard 包装
├─ check_install.sh           安装自检（依赖库 + MD5 清单）
├─ install_or_remove_menuitem.sh / install_connectprotocol.sh   桌面集成
├─ bin_win32/                 Windows 运行库 DLL（SDL2/openal/vorbis/zlib/jpeg/png…）
├─ bin_unix/                  Linux 二进制输出目录（被 .gitignore，仅 .gitignore 入库）
├─ bot/                       bot 名称/技能配置 + waypoints/（44 张地图的 .wpt 导航数据）
├─ config/                    运行期配置与 CubeScript（菜单、按键、服务端参数、地图轮换…）
│  ├─ autostart/              启动阶段自动执行的脚本（_veryfirst_ / _beforesaved_ / 普通）
│  └─ opt/                    可选脚本（兼容性、替代编辑按键、FAQ 等）
├─ demos/  screenshots/       玩家录制/截图输出（仅占位）
├─ docs/                      Cube 引擎文档、reference.xml、bot readme、XML 工具链
├─ mods/                      预置 mod 包（zip）与说明
├─ packages/                  游戏资源：audio/maps/models/textures/crosshairs/misc
└─ source/
   ├─ src/                    C++ 源码（核心，见 §6）
   │  └─ bot/                 Bot AI 源码
   ├─ enet/                   ENet 网络库源码（autotools 构建）
   ├─ include/                SDL2 / zlib / jpeg / ogg / vorbis / OpenAL / GL 头文件
   ├─ lib/                    Windows 预编译 .lib
   ├─ vcpp/                   Visual Studio 工程 + NSIS 安装包脚本
   ├─ xcode/                  Xcode 工程 + macOS 启动器（Objective-C）
   ├─ codeblocks/             两套 Code::Blocks 工程
   ├─ doxygen/                Doxygen 配置
   ├─ dev_tools/              打包/发布/文档生成脚本
   └─ tools/                  geoip 数据转换脚本（awk）
```

**资源规模（`packages/`）**：models 928 个文件、textures 516、audio 160、maps 92（其中 44 张 `official/*.cgz` + 44 张 `official/preview/*.jpg`，其余为目录占位/说明文件）、misc 50、crosshairs 16。

---

## 4. 构建与发布

### 4.1 Unix Makefile（主构建，`source/src/Makefile`）

| 目标 | 产物 | 说明 |
| --- | --- | --- |
| `make`（默认 `all`） | `ac_client` + `ac_server` | 客户端 46 个对象 + 7 个 bot 对象（`Makefile:67-120`） |
| `make client` | `ac_client` | 只构建客户端 |
| `make server` | `ac_server` | 8 个 `*-standalone.o`（`-DSTANDALONE` 复用同名 .cpp） |
| `make master` | `ac_master` | 3 个 `*-standalone.o`（`master.cpp` + `command.cpp` + `stream.cpp`） |
| `make install` | `bin_unix/native_client`、`native_server` | `client_install` + `server_install` |
| `DEBUGBUILD=1 make` | 产物名 `debug_*` | `-O0 -g -D_DEBUG`，`PLATFORM_PREFIX=debug` |
| `make clean` / `mrproper` | 清对象 / 连 enet 一起清 | |

关键机制：

- `CXX=clang++` **硬编码**（注释说明历史上 g++ 曾导致随机崩溃），可用 `Makefile_local` 覆盖；`INCLUDES`、`CLIENT_LIBS`、`SERVER_LIBS` 均按 `MINGW` / 非 `MINGW` 分叉。
- 预编译头 `cube.h.gch`（`%.h.gch` 规则），所有客户端对象依赖它。
- ENet 首次构建时自动 `cd ../enet; ./configure --enable-shared=no --enable-static=yes`。
- 文件底部有 `makedepend` 生成的完整依赖列表（`Makefile:236-437`）——**新增/删除源文件后必须同步 `CLIENT_OBJS`/`SERVER_OBJS` 并重新 `make depend`**。
- 无 `-std=` 参数，按编译器默认标准编译。

### 4.2 Windows

- **MSVC**：`source/vcpp/assaultcube.sln`（含 `.vcxproj`、`assaultcube.rc` 版本资源）；编译注意事项见 `source/vcpp/README_VS_compiling.txt`（XP 工具集、SafeSEH 关闭等）。
- **MinGW**：`cd source/src && mingw.bat`（内部 `mingw32-make PLATFORM=MINGW MV=copy RM=del`）。
- **安装包**：`source/vcpp/buildEnv/`
  - `build_1_exportACdev.bat` → `build_2_prepareACdirectory.bat` → `build_3_createInstaller.bat`
  - NSIS 脚本 `ac.nsi`、`ac_patch.nsi`，补丁脚本 `patch_createPatch.bat`，发布脚本 `release_Installer_Cur.bat`。

### 4.3 macOS

- `source/xcode/assaultcube.xcodeproj` + `Frameworks/`（SDL2、SDL2_image、Ogg、Vorbis、hidapi）。
- 启动器 `Launcher.m` / `main.m` / `ConsoleView.m` 负责 Finder 双击启动与控制台窗口；构建说明 `xcode/xcode_buildnotes.txt`。

### 4.4 IDE 工程与辅助

- `source/codeblocks/AssaultCube.cbp`、`AssaultCube_Linux.cbp`。
- `source/doxygen/`：API 文档配置。
- `source/dev_tools/`：`package_assaultcube.sh`（发行打包）、`packaging_guide.txt`、`releasing_guide.txt`、`documentation.txt`、`generate_md5_checksums.sh`。

### 4.5 CI

- **当前唯一工作流**：`.github/workflows/build-linux64.yml`，`workflow_dispatch` 手动触发，`ubuntu-latest` + apt 装 SDL2/vorbis/openal，`make && make install`，上传 `linux_64_client/server`。
- **旧 CI**：`.travis.yml`（bionic/clang，只跑 `make`），已过时；虽列入 `.gitignore` 但仍被跟踪。
- ⚠️ 工作流里准备生产版的步骤 `sed 's@//#define PRODUCTION@#define PRODUCTION@' source/src/cube.h` **没有 `-i`，只输出到 stdout，不会落盘**——CI 实际构建的仍是开发版（`AC_VERSION=-1302`）。详见 §12。

### 4.6 启动器、安装与校验

| 脚本 | 作用 |
| --- | --- |
| `assaultcube.sh` | 按 `uname` 选 `bin_unix/{linux_,linux_64_,native_}client`；默认 `--home=$HOME/.assaultcube/v1.3 --init` |
| `assaultcube.bat` | 启动 `bin_win32\ac_client.exe`，`--home=%MYDOCUMENTS%\My Games\AssaultCube\v1.3`（参数透传 `%1..%5`） |
| `server.sh` | 选 `native_server` 并追加 `-Cconfig/servercmdline.txt` |
| `server_wizard.sh` / `.bat` | 调 `ac_server --wizard`，生成 `server_autogenerated.sh` / `server_autoconfigured.bat` |
| `check_install.sh` | `ldconfig` 检查依赖 + `md5sum -c packages/misc/checksums_md5.txt` |
| `install_or_remove_menuitem.sh` | 安装/移除 Linux 桌面菜单项 |
| `install_connectprotocol.sh` | 注册 `assaultcube://` 协议处理器（`.desktop`） |

---

## 5. 运行时架构

### 5.1 三个可执行产物

| 产物 | 入口 | 编译方式 | 作用 |
| --- | --- | --- | --- |
| `ac_client` | `main.cpp:1208` `main()` | 客户端对象集 | 图形客户端；**内含本地服务器**，单机/联机统一 |
| `ac_server` | `server.cpp:5020` `main()` | `-DSTANDALONE` | 专用服务器；控制台程序，可注册为 Windows 服务 |
| `ac_master` | `master.cpp:701` `main()` | `-DSTANDALONE` | 主服务器：服务器列表注册/查询/封禁 |

```text
┌──────────────────────────── ac_client ────────────────────────────────┐
│  main.cpp 主循环                                                      │
│   ├─ CubeScript 控制台/菜单  command.cpp + menus.cpp + config/*.cfg    │
│   ├─ 客户端逻辑 clientgame.cpp ─→ 渲染 render*.cpp / 音频 audiomanager │
│   ├─ 网络客户端 client.cpp / clients2c.cpp ◄── ENet/UDP 28763 ──► 远端 │
│   └─ 内置服务器 server.cpp（单机时由 serverslice() 每帧驱动）          │
└───────────────────────────────────────────────────────────────────────┘
             │ 注册心跳（serverms.cpp）              │ HTTP（自动下载/列表）
             ▼                                       ▼
     ┌────────────────┐                    ┌───────────────────────┐
     │ ac_master      │◄── 服务器列表 ─────│ 资源源站 / 主服务器    │
     │ master.cpp     │                    │ ms.cubers.net:28760   │
     └────────────────┘                    └───────────────────────┘
```

### 5.2 客户端启动流程（`main.cpp:1208-1605`）

1. **命令行解析**：`-d` 专用服务器、`-t/-w/-h/-z/-s/-a/-v` 显示参数、`--home`、`--mod=`、`--init`、`--loadmap=`、`--loaddemo=`、`--version`、`--protocol`、`assaultcube://` 直连链接；服务端参数由 `servercommandline::checkarg` 处理。
2. `createconfigtemplates()` 从 `config/configtemplates.zip` 补齐缺失配置（`main.cpp:1067`）。
3. `initclientlog()` 初始化日志；`entropy_init()` 播种随机数。
4. `SDL_Init(TIMER|VIDEO)` → `enet_initialize()`。
5. `initclient()`（`clientgame.cpp:1066`）初始化客户端状态。
6. `initserver(dedicated)`（`server.cpp:4899`）——**专用服务器在此不返回**。
7. `empty_world()`、建窗口 `setupscreen()`、`gl_checkextensions()` + `gl_init()`。
8. 字体/控制台/菜单注册、`audiomgr.initsound()`。
9. **执行配置链**（见 §9.1）：keymap → menus → scripts → sounds → admin → servers → pcksources → authkeys → `saved.cfg`（或 `defaults.cfg`）→ autoexec。
10. 预加载模型（玩家/HUD 枪/实体）→ 执行 `config/docs.cfg`（CubeScript 命令文档）。
11. `localconnect()`（`server.cpp:4852`）连到内置服务器，加载初始地图。
12. 进入 `for(;;)` 主循环。

### 5.3 主循环（`main.cpp:1522`）

```text
for(;;)
 ├─ 时间/限帧：SDL_GetTicks → limitfps() → curtime（单机受 gamespeed 缩放）
 ├─ checkinput()                    main.cpp:846   SDL 事件 → 控制台/菜单/按键
 ├─ updateworld(curtime, lastmillis) clientgame.cpp:663  客户端预测、视角、特效
 ├─ serverslice(0)                  server.cpp:4528  推进本地/收包处理（本地服务器）
 ├─ audiomgr.updateaudio()          音频混音与流更新
 ├─ computeraytable() + gl_drawframe()  rendergl.cpp:1019  渲染一帧并 SwapWindow
 └─ pollautodownloadresponse()      自动下载回调
```

要点：**没有独立渲染线程**；逻辑、渲染、网络轮询都在主线程串行执行；`serverslice` 在专用服务器里有自己的无限循环（`server.cpp:5020` → `initserver(true)`）。

### 5.4 线程模型

| 线程 | 位置 | 职责 |
| --- | --- | --- |
| 主线程 | `main.cpp` / `server.cpp` | 输入、游戏逻辑、渲染、网络收发（客户端）；服务器主循环 |
| 服务器文件线程 | `poll_serverthreads()` `server.cpp:165` | 异步读取服务端配置/地图，主线程消费结果（`readmapsthread_sem`） |
| Demo 写盘线程 | `demoworkerthread()` `server.cpp:874` | 压缩并写 demo，避免卡主循环 |
| HTTP 下载线程 | `autodownload.cpp`、`http.cpp` | 缺失媒体下载（HEAD/GET） |
| 服务器列表线程 | `serverbrowser.cpp` | 拉取/刷新主服务器列表 |

### 5.5 专用服务器与服务模式

- `server.cpp:5020` 是 `#ifdef STANDALONE` 的 `main()`：解析 `-C` 配置、`--wizard`、`-s` 服务名，然后 `enet_initialize()` + `initserver(true)`。
- Windows 服务支持：`servercontroller.h`（`servercontroller` 抽象 / `winservice` 实现）+ `winserviceinstaller.h`；`scl.service` 存在时由 `svcctrl->start()` 接管，`serverslice` 中定期 `keepalive()`。
- 服务器日志默认写 `logs/`，可通过 `-H` 改路径；`xlog(ACLOG_*)` 分级。

---

## 6. 源码模块地图

> 目录：`source/src`，90 个文件、约 5.9 万行。下表按职责分组，标注“入口/核心”文件。

### 6.1 框架与基础设施

| 文件 | 职责 |
| --- | --- |
| `main.cpp` | `main()`、窗口/分辨率/全屏、输入分发、截图/PNG/JPEG、主循环（54 KB） |
| `command.cpp` / `command.h` | CubeScript 解释器：变量/别名/命令注册（`VAR/VARP/SVAR/COMMAND`）、钩子、执行栈 |
| `console.cpp` / `console.h` | 控制台渲染、历史、补全、粘贴处理 |
| `tools.cpp` / `tools.h` | 字符串、文件/目录、时间、随机、`vector`/`hashtable`/`ringbuf` 等基础设施 |
| `stream.cpp` | 文件流、gzip 流、内存流（地图/配置/demo 读写的基础） |
| `zip.cpp` | 自研 zip 解析（自动下载、config 模板） |
| `log.cpp` | 客户端/服务器日志滚动、分级（`ACLOG_*`） |
| `docs.cpp` | 从命令注册表生成 CubeScript 参考（`reference.xml`）与游戏内文档菜单 |
| `protos.h` | 全局外部函数/类型声明（55 KB）；`authkey`、`cert` 等证书类型 |
| `varray.h` | 顶点数组（渲染批处理） |
| `platform.h` | 平台差异宏（Windows/macOS/Linux 路径、编译器） |

### 6.2 世界与地图

| 文件 | 职责 |
| --- | --- |
| `world.cpp` / `world.h` | 世界状态、`sqr` cube 数据、世界快照/回滚、`worldpos` 等全局量 |
| `worldio.cpp` | **地图二进制格式读写**（`.cgz`）、地图头/实体/地图元信息（65 KB） |
| `worldlight.cpp` | 顶点光照计算/烘焙 |
| `worldocull.cpp` | 遮挡剔除 |
| `worldrender.cpp` | 世界几何渲染（可见面组装） |
| `rendercubes.cpp` | cube 面生成、纹理坐标/顶点 |
| `rndmap.cpp` | 随机/空地图生成（`newmap` 等） |
| `editing.cpp` | 内置地图编辑器：选择、斜面/楼梯、纹理编辑、实体放置（50 KB） |
| `physics.cpp` | 碰撞检测、移动、重力、实体物理（39 KB） |
| `entities.cpp` / `entity.h` | 地图实体（拾取物、旗帜、粒子、模型）逻辑与结构定义 |
| `geom.h` | `vec`/矩阵/几何工具 |

### 6.3 渲染

| 文件 | 职责 |
| --- | --- |
| `rendergl.cpp` | GL 初始化、扩展探测、相机、`gl_drawframe()` 一帧渲染（36 KB） |
| `rendermodel.cpp` | MD2/MD3 模型渲染、动画、皮肤（37 KB） |
| `renderhud.cpp` | HUD、准星、血条、计分板元素（51 KB） |
| `rendertext.cpp` | 字体加载/排版/绘制 |
| `renderparticles.cpp` | 粒子系统 |
| `shadow.cpp` | 阴影体/模板阴影 |
| `water.cpp` | 水面反射/折射 |
| `texture.cpp` | 纹理加载、压缩、缩放、mipmap |
| `model.h` / `vertmodel.h` / `md2.h` / `md3.h` / `modelcache.h` / `tristrip.h` / `scale.h` | 模型格式与渲染辅助 |

### 6.4 客户端

| 文件 | 职责 |
| --- | --- |
| `client.cpp` | 连接/断开、`addmsg`/`toserver`、消息缓冲、密码/角色（23 KB） |
| `clients2c.cpp` | **解析服务器下发消息**（SV_*）：声音、动画、伤害、旗帜、demo 等（58 KB） |
| `clientgame.cpp` | 客户端游戏逻辑：`initclient()`、`updateworld()`、本地预测、视角、武器（59 KB） |
| `serverbrowser.cpp` | 服务器列表、收藏、刷新、ping、扩展信息（53 KB） |
| `autodownload.cpp` + `http.cpp` | 缺失媒体（地图/模型/音效）自动下载；轻量 HTTP 客户端 |
| `menus.cpp` | 菜单系统原语（`addmenu`/`menuitem`），具体菜单在 `.cfg` |
| `scoreboard.cpp` | 计分板布局与绘制 |
| `weapon.cpp` / `hudgun.h` | 武器逻辑、弹道、后坐力、视图模型动画（59 KB） |
| `wizard.cpp` | 服务器配置向导（`ac_server --wizard`） |
| `editing.cpp` | 编辑器（同时服务客户端） |
| `audiomanager.cpp` / `openal.cpp` / `oggstream.cpp` / `soundscheduler.cpp` / `soundlocation.cpp` / `sound.h` | 音频管理与 3D 音源、音效调度、音乐流 |

### 6.5 服务器与网络

| 文件 | 职责 |
| --- | --- |
| `server.cpp` | **服务端核心（197 KB / 5063 行）**：客户端管理、游戏规则、地图轮换、事件结算、demo、封禁、计分 |
| `server.h` | `client`、`gamestate`、`servercommandline` 等结构；`SERVER_PROTOCOL_VERSION` |
| `serveractions.h` | 管理员动作（踢/封/换图/暂停…）与权限模型 `roleconf()`、`scl.voteperm` |
| `serverevents.h` | **事件校验**：`processevents()`、命中/爆炸/自杀的合法性判定（`processevents()` 在 :164） |
| `serverchecks.h` | 位置越界/穿墙计数、延迟判定、自动踢封；可选 `ACAC` 反作弊 |
| `serverfiles.h` | 服务端文件/配置/管理命令实现、地图与配置下发（86 KB） |
| `servercontroller.h` / `winserviceinstaller.h` | 守护进程/Windows 服务封装 |
| `serverms.cpp` | 向主服务器注册/心跳（`serverms()`） |
| `master.cpp` | **主服务器程序**（`ac_master`）：服务器列表、封禁、认证、限流（701 行 main） |
| `protocol.cpp` / `protocol.h` | 消息序列化（`putint/getint`）、消息枚举、游戏模式/权限位、协议常量（25 KB + 15 KB） |
| `crypto.cpp` / `crypto_tools.h` | Tiger、ed25519/ge25519、证书/密钥、密码哈希（59 KB） |
| `packetqueue.cpp` | 发包队列（按通道/优先级） |

### 6.6 Bot

| 文件 | 职责 |
| --- | --- |
| `bot/bot.cpp` / `bot.h` | Bot 基类、状态机接口 |
| `bot/bot_ai.cpp` | AI 主循环：感知、寻路、战斗、目标选择（59 KB） |
| `bot/botmanager.cpp` | Bot 生命周期：`addbot`/`kickbot`/技能、队伍管理（33 KB） |
| `bot/bot_util.cpp` / `bot_util.h` | 工具函数 |
| `bot/bot_waypoint.cpp` | **路径点系统**（91 KB）：`.wpt` 加载、导航图、路径计算 |
| `bot/ac_bot.cpp` / `ac_bot_ai.cpp` | AssaultCube 专用 Bot 适配（武器/目标/地图行为） |

---

## 7. 关键调用链

### 7.1 启动

```text
main()                          source/src/main.cpp:1208
├─ createconfigtemplates()      main.cpp:1067     解压模板补齐配置
├─ SDL_Init / enet_initialize   main.cpp:1344
├─ initclient()                 clientgame.cpp:1066
├─ initserver(dedicated)        server.cpp:4899   （专用服务器在此接管）
├─ empty_world / setupscreen / gl_init
├─ 执行配置链（§9.1）
├─ preload_*models / docs.cfg
└─ localconnect()               server.cpp:4852   连内置服务器
```

### 7.2 一帧

```text
for(;;)                         main.cpp:1522
├─ limitfps() + curtime 计算
├─ checkinput()                 main.cpp:846
├─ updateworld()                clientgame.cpp:663
├─ serverslice(0)               server.cpp:4528
├─ audiomgr.updateaudio()
├─ computeraytable()
└─ gl_drawframe()               rendergl.cpp:1019
```

### 7.3 开一枪（客户端计算 → 服务器校验）

```text
weapon::attack()                weapon.cpp:1376   （gun::attack / shotgun::attack / grenades::attack）
├─ 本地弹道/命中计算 → hits
├─ addmsg(SV_SHOOT, ...)        weapon.cpp:948    → client.cpp:317 入队
└─ 下一帧 serverslice 发往服务器（单机即发往内置 server）
        │ ENet/UDP（或本地直调）
        ▼
server.cpp:3681  case SV_SHOOT  组装 gameevent（GE_SHOT / GE_HIT）
processevents()                 serverevents.h:164
├─ 校验 lifesequence / 距离 / 队伍 / 弹道 / 冷却
└─ serverdamage()               server.cpp:1886   → SV_DAMAGE / SV_DIED
        │
        ▼
clients2c.cpp:714 case SV_DAMAGE  → 本地伤害表现
```

---

## 8. 网络与协议

### 8.1 传输与端口

| 项 | 值 |
| --- | --- |
| 传输层 | ENet 1.3.6（可靠 UDP，多通道，单 peer 多 channel） |
| 游戏端口 | `CUBE_DEFAULT_SERVER_PORT 28763`（`protocol.h:5`） |
| LAN 信息端口 | 28762（`CUBE_SERVINFO_PORT_LAN`） |
| 主服务器端口 | 生产 28760 / 开发 28758（`cube.h:72/75`） |
| 主服务器地址 | `AC_MASTER_URI "ms.cubers.net"`（`cube.h:65`） |
| 客户端上限 | `MAXCLIENTS 256`，实际玩家 `MAXPLAYERS 32`，默认 6 |

### 8.2 消息与通道

- 消息码枚举在 `protocol.h:27-55`（`SV_SERVINFO` … `SV_NUM`），**c2s / s2c 共用一张表**，靠方向与上下文区分。
- 通道：`sendf(cn, chan, fmt, ...)`（`server.cpp:678`）按通道发送；demo 录制（`recordpacket`）单独记录。
- 管理动作：`SA_*`（`protocol.h:65`）+ `serveractions.h` 中的 `serveraction` 子类。
- 断开原因：`DISC_*`（`protocol.h:85-89`）分“协议错误 / 拒绝连接 / 被移除 / 踢封”四段编号。
- 服务器查询扩展：`EXT_*`（`protocol.h:92-103`，`EXT_VERSION 104`）。
- 文本过滤：`FTXT_*` 位掩码（`protocol.h:199+`）统一校验昵称/聊天/地图名等。

### 8.3 连接与握手

1. 客户端 `connectserv()`（`client.cpp:56`）→ `SV_CONNECT`（`client.cpp:516`）：协议版本、构建类型、昵称、密码、语言、期望角色、主武器、皮肤、FOV。
2. 服务端 `server.cpp:3188` 处理：版本/构建校验、昵称过滤与黑/白名单、封禁判定、密码校验（`passwords.check`）、满员/私有/比赛模式判定。
3. 服务端回 `SV_WELCOME`（`server.cpp:2927`）→ 地图标识校验（`SV_MAPIDENT`，`server.cpp:3498`）→ `SV_INITCLIENT` → 进入 `SV_POS` 同步。
4. 失败按 `DISC_*` 返回原因（协议不符、被 ban、密码错、满员、私有等）。

### 8.4 权威模型与反作弊

- **客户端计算、服务器校验结算**：射击命中由客户端上报（目标 + `lifesequence` + 方向），服务器在 `processevents()` 中校验生命序号、距离、队伍、冷却后再 `serverdamage()`。
- **位置校验**：`serverchecks.h` 的 `outside_border()` / `checkclientpos()` 统计越界与地图碰撞次数，异常累积触发自动踢/封。
- **反作弊可选**：`serverchecks.h` 中 `#ifdef ACAC` 引入 `anticheat.h`（本仓库未包含该文件，属外部扩展）。
- **服务器密钥/认证**：`crypto.cpp` 的 ed25519 证书体系；`authkeys.cfg` / `authprivate.cfg` 管理密钥；服务器启动要求 `-Y` 私钥（默认示例值会告警，见 `protos.h:1202`）。

### 8.5 主服务器与服务器列表

- **注册**：专用服务器每帧 `serverms()`（`server.cpp:4607`）向主服务器发心跳（模式、人数、剩余时间、地图名、协议版本）。
- **主服务器实现**：`master.cpp`（`ac_master`），处理注册、列表查询、封禁、认证、限流；配置落 `master.cfg`。
- **客户端拉列表**：`serverbrowser.cpp` 的 `updatefrommaster()`，`mastertype=0` 走 TCP 直连，`mastertype=1` 走 HTTP 代理（`serverbrowser.cpp:1320`）。
- 服务器列表默认每小时刷新（`masterupdatefrequency`），失败提示 `masterserver.cubers.net`。

### 8.6 自动下载

- `autodownload.cpp` 根据 `config/pcksources.cfg` 中的源站，对缺失的地图/模型/音效发起 HTTP 请求；`http.cpp` 是自研轻量 HTTP 客户端（支持重定向、超时、HEAD 测速）。
- 安全上限：`MAXMEDIADOWNLOADFILESIZE 1 MB`、`MAXMODDOWNLOADSIZE 1 MB`、`MAXFILESINADZIP 21`（`protocol.h:19-21`），防 zip 炸弹。
- 下载不阻塞主循环：独立线程 + 主循环 `pollautodownloadresponse()`。

### 8.7 Demo 录制与回放

- 服务端录制：`recordpacket()` / `writedemo()`（`server.cpp:953`）+ 写盘线程 `demoworkerthread()`（`server.cpp:874`）。
- 文件含魔数 `ASSAULTCUBE_DEMO`、版本 2，并支持校验和/签名（`SV_DEMOCHECKSUM` / `SV_DEMOSIGNATURE`）。
- 回放：`setupdemoplayback()` / `readdemo()`（`server.cpp:1217/1256`），客户端通过 `SV_GETDEMO` 下载服务器 demo。

---

## 9. 配置与脚本体系

### 9.1 启动时执行顺序（`main.cpp:1396-1489`）

```text
config/font.cfg                       字体（再 exec font_default/mono/serif）
config/scontext.cfg                   绑定/上下文
config/keymap.cfg                     按键映射
config/mapmodelattributes.cfg         （生成/可缺省）
config/menus.cfg                      → exec menus_bot/edit/licenses/settings/auth/multiplayer/voicecom + favourites
config/scripts.cfg                    工具函数库（const/条件/循环等）
config/prefabs.cfg                    预制建筑
config/sounds.cfg                     音效注册
config/securemaps.cfg                 可信地图
config/admin.cfg                      管理员配置
config/servers.cfg                    （生成/可缺省）
config/pcksources.cfg                 自动下载源
config/authkeys.cfg / authprivate.cfg （生成/可缺省）
config/autostart/_beforesaved_*.cfg   → config/saved.cfg（缺失则 config/defaults.cfg）
config/autostart/_aftersaved_*.cfg    → afterinit 钩子 → 其余 autostart → config/autoexec.cfg
config/docs.cfg                       命令文档（最后执行）
```

### 9.2 配置文件分工

| 文件/目录 | 作用 |
| --- | --- |
| `config/menus*.cfg` | 全部 UI 菜单（`menus_edit.cfg` 71 KB、`menus_settings.cfg` 44 KB） |
| `config/scripts.cfg` | CubeScript 工具库（`++`/`--`/`?`、编辑辅助、投票等，28 KB） |
| `config/keymap.cfg` / `resetbinds.cfg` | 按键绑定与重置 |
| `config/sounds.cfg` | 音效别名 → `packages/audio` 文件 |
| `config/servercmdline.txt` | 服务端命令行参数示例（非 CubeScript，一行一个参数） |
| `config/serverparameters.cfg` | 服务端参数说明/默认值（37 KB） |
| `config/maprot.cfg` | 地图轮换规则（地图 × 模式 × weight/repeat/time） |
| `config/serverpwd.cfg` / `admin.cfg` | 服务器管理员密码、权限 |
| `config/forbidden.cfg` / `serverblacklist.cfg` / `nicknameblacklist.cfg` | 黑名单 |
| `config/geoip.cfg` | 国家/地区映射 |
| `config/autostart/` | 分阶段自动执行的用户脚本 |
| `config/opt/` | 可选脚本（兼容性、自动保存、FAQ、替代编辑键位） |

### 9.3 玩家配置目录

- `--home` 指向用户目录（Linux 默认 `~/.assaultcube/v1.3`，Windows `%MYDOCUMENTS%\My Games\AssaultCube\v1.3`）。
- `config/saved.cfg` 保存玩家设置，保留最近 5 份（`CONFIGROTATEMAX`）；`init.cfg` 由 `--init` 加载。
- `createconfigtemplates()` 只在文件缺失/为空时从 `config/configtemplates.zip` 释放模板；该 zip 被 `.gitignore` 忽略，发行包由打包脚本生成。

### 9.4 CubeScript 注册机制

- 宏：`VAR(name,min,def,max)`、`VARP`、`SVAR`、`FVAR`、`COMMAND(name,"argtypes")`、`ICOMMAND`、`COMMANDF`。
- 解释器在 `command.cpp`：标识符表 `idents`（`ID_VAR/FVAR/SVAR/COMMAND/ALIAS`），支持别名、变量插值、参数展开、`if/loop/while` 等控制结构。
- **C++ 只提供原语**：菜单、HUD 排版、管理命令的大量组合逻辑都在 `.cfg` 中，改 UI 通常不需要改 C++。

---

## 10. 资源与数据格式

| 格式 | 路径 | 说明 | 读写代码 |
| --- | --- | --- | --- |
| `.cgz` | `packages/maps/official/` | gzip 压缩的地图二进制（头 + cube + 实体） | `worldio.cpp` |
| `.jpg`（预览） | `packages/maps/official/preview/` | 地图小地图/预览图 | `main.cpp` 截图、`serverbrowser` |
| `.cfg`（地图元信息） | `packages/maps/` | 地图名/作者/模式/消息 | `worldio.cpp`、`serverfiles.h` |
| `.md2` / `.md3` | `packages/models/` | 玩家/武器/实体/地图模型 | `rendermodel.cpp`、`md2.h`、`md3.h` |
| `.jpg` / `.png` | `packages/textures/`、`misc/` | 纹理、图标、准星 | `texture.cpp`、SDL_image |
| `.ogg` | `packages/audio/` | 音乐/音效 | `oggstream.cpp`、`openal.cpp` |
| `.wpt` | `bot/waypoints/` | Bot 路径点（44 张地图） | `bot/bot_waypoint.cpp` |
| `.dmo` | `demos/` | 录像（demo） | `server.cpp` demo 相关 |
| `.zip` | `mods/`、运行时下载 | mod 包/自动下载包 | `zip.cpp`、`autodownload.cpp` |
| `font*.cfg` | `config/` | 位图字体定义 | `rendertext.cpp` |
| `reference.xml` | `docs/` | CubeScript 参考（由 `docs.cpp` 生成） | `docs.cpp` + `docs/xml/*.xslt` |

---

## 11. 玩法数据

### 11.1 游戏模式（`protocol.h:105-172`）

共 **22 个正式模式**（`GMODE_TEAMDEATHMATCH` … `GMODE_BOTTEAMONESHOTONKILL`，编号 0–21），另有 `GMODE_DEMO=-1` 表示 demo 回放：

| 脚本名 | 枚举 | 说明 |
| --- | --- | --- |
| `tdm` | `GMODE_TEAMDEATHMATCH` | 团队死斗 |
| `coop` | `GMODE_COOPEDIT` | 合作编辑 |
| `dm` | `GMODE_DEATHMATCH` | 死斗 |
| `surv` / `tsurv` | `GMODE_SURVIVOR` / `GMODE_TEAMSURVIVOR` | 生存 / 团队生存 |
| `ctf` | `GMODE_CTF` | 夺旗 |
| `pf` / `tpf` | `GMODE_PISTOLFRENZY` / `GMODE_TEAMPF` | 手枪狂潮（个人/团队） |
| `btdm` / `bdm` | `GMODE_BOTTEAMDEATHMATCH` / `GMODE_BOTDEATHMATCH` | Bot 团队死斗 / Bot 死斗 |
| `lss` / `tlss` | `GMODE_LASTSWISSSTANDING` / `GMODE_TEAMLSS` | 最后瑞士人（个人/团队） |
| `osok` / `tosok` / `bosok` | `GMODE_ONESHOTONEKILL` / `GMODE_TEAMONESHOTONEKILL` / `GMODE_BOTONESHOTONEKILL` | 一枪一杀（个人/团队/Bot） |
| `htf` | `GMODE_HUNTTHEFLAG` | 猎旗 |
| `ktf` / `tktf` | `GMODE_KEEPTHEFLAG` / `GMODE_TEAMKEEPTHEFLAG` | 持旗（个人/团队） |
| `bpf` / `blss` / `btsurv` / `btosok` | 对应 Bot 模式 | Bot 专用变体 |

模式相关宏集中在 `protocol.h:174-197`（`m_ctf`、`m_teammode`、`m_arena`、`m_botmode`、`m_mp(mode)` 等），服务端与客户端共用。

### 11.2 实体类型（`entity.h:1-19`）

`LIGHT`、`PLAYERSTART`、`I_CLIPS`、`I_AMMO`、`I_GRENADE`、`I_HEALTH`、`I_HELMET`、`I_ARMOUR`、`I_AKIMBO`、`MAPMODEL`、`CARROT`（脚本触发器）、`LADDER`、`CTF_FLAG`、`SOUND`、`CLIP`、`PLCLIP`、`DUMMYENT`。

### 11.3 武器与音效

- 武器枚举：`GUN_KNIFE`、`GUN_PISTOL`、`GUN_CARBINE`、`GUN_SHOTGUN`、`GUN_SUBGUN`、`GUN_SNIPER`、`GUN_ASSAULT`、`GUN_GRENADE`、`GUN_AKIMBO`（`entity.h:59`）。
- 数值表：`struct guninfo`（伤害、射速、弹匣、后坐力、穿透、弹速等）在 `entity.h:84` 附近，实例 `guns[NUMGUNS]`。
- 硬编码音效枚举在 `sound.h`（顺序即协议），音频文件由 `config/sounds.cfg` 注册到 `packages/audio/`。

### 11.4 计分与 Vita

- 技能评分：`calcscoresvita()`（`server.cpp:2130`）与 `calcscoresmatch()`（`server.cpp:2146`）计算 Vita/比赛评分。
- 服务器可把评分写入 `config/servervita*`（`-U` 指定前缀），用于白名单/封禁判定。

---

## 12. 工程现状与风险

| 级别 | 问题 | 位置 | 说明/建议 |
| --- | --- | --- | --- |
| 高 | **CI 生产构建未生效** | `.github/workflows/build-linux64.yml:18` | `sed` 无 `-i` 只打印不落盘，构建出的仍是 `AC_VERSION=-1302`；改为 `sed -i` 或传 `-DPRODUCTION` |
| 高 | 版本号多源硬编码 | `cube.h:70-76`、`protocol.h:10-13` | 发布需手工同步 `AC_VERSION`/`PROTOCOL_VERSION`/`DEMO_VERSION`/安装脚本；建议抽到单一版本头 |
| 中 | 构建工程四套并存 | Makefile / `vcpp` / `xcode` / `codeblocks` | 对象清单与依赖手工维护（`Makefile:236-437` 是 makedepend 结果），新增源文件要改多处 |
| 中 | 无自动化测试/无编译矩阵 | 全仓 | CI 仅手动 linux64；建议加“起 dedicated server + 加载地图 + 退出”的 smoke test |
| 中 | 全局状态 + 宏注册 | `command.cpp`、各 `VAR`/`COMMAND` | 无命名空间、符号易冲突；新代码应尽量局部化 |
| 低 | `.travis.yml` 陈旧 | 根目录 | bionic 时代配置（已列入 `.gitignore` 但仍被跟踪）；`check_install.sh` 仍检查 `libSDL-1.2`，与实际 SDL2 不符 |
| 低 | `source/src/vote.h` 为 0 字节 | `cube.h:17` include、Makefile 依赖 | 空文件残留，可删除并同步依赖 |
| 低 | `config/configtemplates.zip` 不在仓库 | `.gitignore`、`main.cpp:1067` | 干净 checkout 下模板补齐静默跳过，由发行打包生成 |
| 低 | 二进制/资源混入仓库 | `bin_win32/*.dll`、`mods/*.zip` | 体积与授权分散（各 `LICENSE.*.txt` 有说明）；可考虑 LFS 或独立资源包 |
| 提示 | 默认服务器私钥是公开示例 | `config/servercmdline.txt`、`protos.h:1202` | 开服必须替换 `-Y`，否则有安全风险 |
| 提示 | 提交历史反复 revert | `git log` | 同一 “editor camera bugfix” 多次提交/回滚，建议用分支/rebase 收敛 |

---

## 13. 扩展点速查

| 想做什么 | 改哪里 | 参考 |
| --- | --- | --- |
| 新增控制台变量 | 任意 `.cpp` 顶部 `VAR/VARP/SVAR/FVAR` 宏 | `main.cpp` 顶部、`command.h` |
| 新增控制台命令 | `COMMAND(name, "args")` + 实现函数 | `command.cpp` 注册表 |
| 新增管理动作/权限 | `serveractions.h` 的 `serveraction` 子类 + `roleconf()` 权限字符 | `SA_*`（`protocol.h:65`）、`scl.voteperm` |
| 新增游戏模式 | `protocol.h` 的 `GMODE_*`/`GMMASK_*`/`m_*` 宏；`server.cpp` 的 `startgame`/`arenacheck`/`autospawncheck`；`config/scripts.cfg` 的 `MODES` | 以 `GMODE_CTF` 全链路为模板 |
| 新增武器 | `entity.h` 的 `guninfo`/`guns`；`weapon.cpp` 子类（`gun`/`shotgun`/`grenades`）；模型与音效 | `gun::attack()`（`weapon.cpp:1376`） |
| 新增地图实体 | `entity.h` 枚举 + `editing.cpp` 放置 + `serverfiles.h` 保存/同步 | `CARROT`、`LADDER` |
| 新增网络消息 | `protocol.h` 加 `SV_*`；`server.cpp` 编码/解码；`clients2c.cpp` 消费 | `SV_SHOOT` 链路（§7.3） |
| 新增 UI 菜单 | `config/menus*.cfg`（CubeScript），必要时加 `menus.cpp` 原语 | `config/menus.cfg:207-214` |
| 新增 HUD 元素 | `renderhud.cpp` / `config/scripts.cfg` | `hudgun.h`、`renderhud.cpp` |
| 新增自动下载资源 | `packages/` 放资源 + `config/pcksources.cfg` 配源 | `autodownload.cpp` |
| 新增 Bot 地图支持 | `bot/waypoints/<map>.wpt` | 用编辑器 `waypoint` 命令生成 |

---

## 14. 后续工作建议

**P0（先止血）**

1. 修复 CI 的 `PRODUCTION` 注入（`sed -i` 或 `-D`），让 Linux 产物是正式版本号。
2. 加一条最小 smoke test：启动 `ac_server -C...` → 加载 `ac_complex` → 正常退出，纳入 CI。
3. 统一版本号来源（一个 `version.h` 或构建注入），避免发布时漏改。

**P1（可维护性）**

4. 引入 CMake（或至少脚本生成 VS/Xcode 工程），消除四套对象清单漂移。
5. 更新/删除 `.travis.yml` 与 `check_install.sh` 的 SDL1.2 检查。
6. 清理空文件 `vote.h`、无用依赖，补充 `docs/` 下的架构文档（本文可作为起点）。

**P2（工程化）**

7. 资源与代码分仓/分包（Git LFS 或独立资源 zip），缩短 clone 时间。
8. 把 `releasing_guide.txt` 的步骤脚本化，形成可复现的发布流程。
9. 为服务器管理/协议消息补一份面向运维的接口说明（`servercmdline.txt` 已覆盖大部分）。

---

## 附录 A：源码规模 TOP 15（`source/src`）

| 文件 | 大小 | 角色 |
| --- | --- | --- |
| `server.cpp` | 197 KB | 服务端核心 |
| `bot/bot_waypoint.cpp` | 91 KB | Bot 路径点 |
| `serverfiles.h` | 84 KB | 服务端文件/配置/命令 |
| `worldio.cpp` | 65 KB | 地图读写 |
| `command.cpp` | 63 KB | CubeScript 解释器 |
| `bot/bot_ai.cpp` | 59 KB | Bot AI |
| `clientgame.cpp` | 59 KB | 客户端游戏逻辑 |
| `crypto.cpp` | 59 KB | 加密/证书 |
| `weapon.cpp` | 58 KB | 武器逻辑 |
| `clients2c.cpp` | 57 KB | 服务器消息解析 |
| `main.cpp` | 54 KB | 入口/主循环 |
| `protos.h` | 54 KB | 全局声明 |
| `menus.cpp` | 52 KB | 菜单原语 |
| `serverbrowser.cpp` | 52 KB | 服务器浏览器 |
| `renderhud.cpp` | 50 KB | HUD 渲染 |

## 附录 B：快速上手

```bash
# Linux：编译客户端 + 服务器
cd source/src
make                 # 生成 ac_client / ac_server
make install         # 安装为 bin_unix/native_client、native_server

# 运行客户端（从仓库根目录）
cd ../..
./assaultcube.sh

# 运行专用服务器（默认读取 config/servercmdline.txt）
./server.sh
```

```bat
:: Windows（MSVC）
::   打开 source\vcpp\assaultcube.sln 编译，产物放 bin_win32\
:: Windows（MinGW）
cd source\src
mingw.bat

:: 启动
assaultcube.bat
server.bat
```

> 当前开发机 PATH 中未发现 `clang++`/`g++`/`cl`/`make`（已安装 VS 2022，但需在 “Developer Command Prompt” 中调用）。编译前请先确认工具链环境。

## 附录 C：已有文档索引

| 文档 | 内容 |
| --- | --- |
| `README.md` | 项目介绍、特性、下载/贡献入口 |
| `CONTRIBUTING.md` | 提交流程（先 issue、保持风格、PR） |
| `GOVERNANCE.md` | 治理结构 |
| `SECURITY.md` | 漏洞报告流程 |
| `source/README_CUBEENGINE.txt` | Cube 引擎来源与许可 |
| `source/README.txt` | AC 源码许可与作者 |
| `docs/cube_bot-readme.txt` | Bot 系统命令与用法 |
| `docs/reference.xml` + `docs/xml/` | CubeScript 参考与 XSLT 工具 |
| `docs/NETWORK_TRANSPORT.md` | 网络传输层技术版（ENet、三通道、40 ms 世界态、代码行号） |
| `docs/NETWORK_TRANSPORT_PLAIN.md` | 网络传输层大白话版（位置包的一生、三个误解） |
| `docs/HIT_DETECTION_PLAIN.md` | 命中判定：AC 客户端权威 vs CS 服务端倒带 |
| `docs/延迟补偿时间轴.md` | 64 tick 逐帧拆解“服务器把世界倒回开枪那一刻” |
| `docs/玩家动作网络同步.md` | 玩家动作的三类同步（状态/事件/请求）与延迟账 |
| `source/dev_tools/packaging_guide.txt` | 打包说明 |
| `source/dev_tools/releasing_guide.txt` | 发布说明 |
| `source/vcpp/README_VS_compiling.txt` | VS 编译注意事项 |
| `source/xcode/xcode_buildnotes.txt` | macOS 构建注意事项 |

---

*本文由源码逐文件核对整理；若代码结构变动（新增模块、构建方式、协议版本），请同步更新对应章节与行号引用。*
