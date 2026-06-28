# 0 A.D. 0.28.0 Mac mini M4 编译日志

记录在 Mac mini M4 (arm64, macOS Darwin 25) 上从源码编译并运行 0 A.D. 0.28.0 "Boiorix" 的全过程。每一步执行前先在此说明，经用户同意后再执行。

## 环境信息

- 机型: Mac mini M4 (arm64)
- 系统: Darwin 25.5.0 (macOS 26)
- 编译器: Apple clang 21.0.0 (Command Line Tools, `/Library/Developer/CommandLineTools`)
- Homebrew: `/opt/homebrew/bin/brew`
- Python: `/opt/miniconda3/bin/python3` (3.13.12)
- CPU 核心数: 10
- 项目路径: `/Users/astra/Documents/ai/learn/game/0ad-0.28.0`（无空格 ✅）
- 源码包来源: `~/Downloads/0ad-0.28.0-unix-build.tar.xz`（已解压为当前项目目录）
- 数据包来源: `~/Downloads/0ad-0.28.0-unix-data.tar.xz`

## 项目说明

0 A.D. 是 Wildfire Games 开发的免费开源古代战争即时战略游戏（GPL v2 代码 + CC-BY-SA 美术）。Release 28 "Boiorix" 是首个去掉 Alpha 标签的版本，含日耳曼新文明、Freetype 字体直渲、SpiderMonkey 128 等。

构建系统: Premake5 → Makefile（或 xcode4 工程）。macOS 上第三方库与捆绑库（SpiderMonkey/Premake/FCollada/NVTT）统一由 `libraries/build-macos-libs.sh` 编译（注意：`build-source-libs.sh` 在 macOS 上会主动报错退出，不要用）。

---

## 进度记录

### ✅ 步骤 0：项目识别与方案制定
- 已确认项目为 0 A.D. 0.28.0 源码树。
- 已阅读 `README.md`、`libraries/build-macos-libs.sh`、`build/workspaces/update-workspaces.sh`。
- 已确认源码树结构完整。

### ✅ 步骤 1（原计划第 2 步）：放置游戏数据
- 用户已下载 `0ad-0.28.0-unix-data.tar.xz` 并解压。
- 验证结果：
  - `binaries/data/mods/public/` 存在，含 `public.zip`（3.5GB）+ `mod.json` ✅
  - `binaries/data/mods/mod/` 存在，101M ✅
- 说明：0 A.D. 运行时直接加载打包的 `public.zip`，**无需解压**。
- 结论：游戏数据就绪。当前 `binaries/data/mods/` 下真实数据 mod（`public`、`mod`）+ 测试 mod（`_test.*`）齐全。

### ✅ 步骤 2（原计划第 1 步）：安装构建工具链
- **执行命令**：`brew install cmake pkg-config autoconf automake libtool nasm wget`
- **结果**：
  - cmake 4.3.4 ✅
  - nasm 3.01、wget 1.25.0、autoconf、automake、pkg-config ✅
  - Homebrew 的 libtool 命令带 `g` 前缀（`glibtool`/`glibtoolize`）；`/usr/bin/libtool` 为系统版本。⚠️ 若后续构建脚本调用 `libtoolize` 报错，需用 `glibtoolize`（或将 `/opt/homebrew/opt/libtool/libexec/gnubin` 加入 PATH）。

### ⏳ 步骤 3：编译第三方依赖库
- **计划命令**：
  ```bash
  cd /Users/astra/Documents/ai/learn/game/0ad-0.28.0/libraries
  ./build-macos-libs.sh -j$(sysctl -n hw.ncpu)
  ```
- **说明**：最耗时一步（约 30–60 分钟），会从网络下载多个 tarball 并编译 SDL2、boost、wxWidgets、freetype、SpiderMonkey、Premake 等。成功后生成 `libraries/macos/` 与 `libraries/source/premake-core/bin/premake5`。
- **状态**：执行中（后台运行，日志 `/tmp/0ad_macos_libs.log`）。
- **过程记录**：
  1. 首次启动：zlib 下载 URL `https://zlib.net/fossils/zlib-1.3.1.tar.gz` 返回 HTTP 415（网站改版失效）→ 第一个库即失败。
  2. 修复：从 GitHub 官方镜像 `madler/zlib/releases/download/v1.3.1/` 下载 `zlib-1.3.1.tar.gz`（1.5MB，gzip 完整，SHA256 `9a93b2b7dfdac77ceba5a558a580e74667dd6fede4585b91eefb60f03b72df23` 正确）。
  3. 路径坑：脚本第 176 行 `cd "$(dirname "$0")"` 进 `libraries/`，第 178 行 `cd macos`，**实际工作目录是 `libraries/macos/`**。`download_lib` 用相对路径 `$2`，所以 tarball 必须放在 `libraries/macos/zlib/zlib-1.3.1.tar.gz`（首次误放在 `libraries/zlib/` 导致仍触发下载）。`download_lib` 有 `if [ ! -e "$2" ]` 保护，文件存在即跳过下载。
  4. 正确放置后重新启动：zlib 跳过下载直接编译成功，已进入 libcurl 编译（`CC libcurl_la-*.lo`）。进程 RUNNING。
  5. 已成功编译（含 `.already-built` 标记）：zlib、libcurl、iconv、libxml2、sdl2（共 5 个）。
  6. boost 下载失败：`https://archives.boost.io/release/1.81.0/source/boost_1_81_0.tar.bz2` 传输中断（curl 18 partial file，下到 12MB 断开）—— 纯网络不稳，URL 本身有效。修复：用 `curl -C - --retry 8 --retry-all-errors` 带续传+重试完整下载到 /tmp（118MB，bzip2 -t 校验通过），放到 `libraries/macos/boost/boost_1_81_0.tar.bz2`，重启脚本。已编译库有 `.already-built` 自动跳过，从 boost 继续。
  7. boost 跳过下载，正在 `b2` 编译中（common.copy 头文件，正常）。进程 RUNNING。
  8. boost ✅ 完成（6 库标记）。wxWidgets 下载又失败：GitHub `SSL_ERROR_SYSCALL`（github.com:443 连接中断）—— 网络抖动。
  9. **采用代理方案（用户指定）**：代理 `http://127.0.0.1:7897`。已验证对 github.com / archives.boost.io 均 `200 Connection established`。用 `env http_proxy/https_proxy/all_proxy=http://127.0.0.1:7897` 启动脚本，curl 自动走代理，所有后续下载受益。已编译 6 库跳过。
  10. wxWidgets 经代理下载成功，正在 clang++ 编译 osx/cocoa 源码。进程 RUNNING。
  11. ✅ **21 个第三方库全部编译成功**（0 ERROR）：zlib、libcurl、iconv、libxml2、sdl2、boost、wxwidgets、libpng、freetype、libogg、vorbis、gmp、nettle、gnutls、gloox、icu、enet、miniupnpc、libsodium、fmt、openal-soft。
  12. MoltenVK 失败：`xcodebuild` 需要完整 Xcode，CLT 没有 → 用户已安装 Xcode 26.5 并 `sudo xcode-select -s /Applications/Xcode.app/Contents/Developer`，验证 xcodebuild 可用。
  13. 重启后 MoltenVK 仍失败：`You have not agreed to the Xcode license agreements. Please run 'sudo xcodebuild -license'` —— fetchDependencies 调 git 触发 Xcode 许可检查，许可未同意。
  14. **待用户执行**：`sudo xcodebuild -license accept`（需 sudo + 交互）。完成后重启脚本从 MoltenVK 继续。已编译 21 库会跳过。
  15. 用户已执行 `sudo xcodebuild -license accept`，验证 `checkFirstLaunchStatus` 通过。重启编译。
  16. MoltenVK 仍失败：`xcodebuild failed to load a required plug-in`（CoreSimulator.framework 等私有框架缺失）——Xcode 安装后未执行首次启动初始化。错误提示运行 `xcodebuild -runFirstLaunch`。
  17. **待用户执行**：`sudo xcodebuild -runFirstLaunch`（需 sudo，安装 Xcode 额外系统组件，几分钟）。完成后重启脚本从 MoltenVK 继续。
  18. 用户执行 `sudo xcodebuild -runFirstLaunch`，但 MoltenVK 仍报 CoreSimulator 插件加载错误。诊断：`xcodebuild -version`/`-list` 正常，仅完整构建时加载模拟器插件失败；MoltenVK 实际只需 macOS 平台。
  19. **手动构建 MoltenVK 绕过**：手动跑 `fetchDependencies --macos`（成功，生成 SPIRVCross/SPIRVTools XCFramework）+ 主 `xcodebuild -scheme "MoltenVK Package (macOS only)" -destination generic/platform=macOS ARCHS="arm64 x86_64"`（成功，生成 libMoltenVK.dylib 11MB）。注意产物在 `Package/Release/MoltenVK/dynamic/dylib/macOS/` 而非脚本预期的 `Package/Latest/...`。手动拷贝到 `binaries/system/libMoltenVK.dylib` 并写 `.already-built=1.3.0`。
  20. ✅ MoltenVK 跳过。cxxtest、FCollada、NVTT 编译通过。
  21. SpiderMonkey 失败：`Failed to find an adequate linker`。诊断：SM 128 `toolchain.configure` 在 Xcode 26 上，主探测 `-Wl,-ld_classic,--version`（经典 ld 不认 `--version`）失败，回退 `-Wl,-v`（无源文件，clang 因 "no input files" retcode=1）要求 `retcode2==0` 而误判失败。0 A.D. 自带 `FixMacOSBuild.diff` 已加回退但条件过严。
  22. **补丁修复链接器探测**：新增 `libraries/source/spidermonkey/patches/FixLinkerProbeXcode26.diff`，把回退判定从 `retcode2 == 0 and "@(#)PROGRAM:ld" in stderr2` 改为仅 `"@(#)PROGRAM:ld" in stderr2`（忽略 retcode）。在 `patch.sh` Darwin 段应用。首次手写补丁缩进错（16 vs 17 空格）hunk 失败，改用 `diff -u` 基于实际文件生成精确补丁，dry-run 通过。
  23. 补丁应用成功，链接器探测通过。SpiderMonkey 失败：`Rust compiler not found`。SM 128 含 jsrust，需 Rust ≥ 1.76.0。
  24. `brew install rust` → rustc/cargo 1.96.0。重启。
  25. SpiderMonkey 失败：`Cannot find cbindgen`（Rust→C 头文件工具，需 ≥ 0.26.0）。
  26. `brew install cbindgen` → cbindgen 0.29.4。重启。
  27. ✅ **SpiderMonkey 编译成功**（`.already-built=128.13.0+wfg4`，lib 产物 libmozjs128-{debug,release,rust}.a 齐全）。Premake5 编译成功（`libraries/source/premake-core/bin/premake5`）。
- **结果**：✅ **步骤 3 完成**。`build-macos-libs.sh` 全程 0 ERROR，所有第三方库 + 捆绑库（SpiderMonkey/FCollada/NVTT/cxxtest/Premake5）+ MoltenVK 全部就绪。libMoltenVK.dylib 在 `binaries/system/`。
- **额外安装的工具/补丁**：cmake/nasm/wget/autoconf/automake/libtool/pkg-config（步骤2）；rust 1.96.0、cbindgen 0.29.4（SM 需要）；补丁 `FixLinkerProbeXcode26.diff`（Xcode 26 链接器探测）。

### ✅ 步骤 4：生成构建工程（Premake）
- **执行命令**：`cd build/workspaces && ./update-workspaces.sh -j10`
- **结果**：Premake5 成功生成 `build/workspaces/gcc/Makefile` + 各模块 `.make` 文件，以及 `build/workspaces/xcode4/` 下全套 Xcode 工程（pyrogenesis/engine/graphics/gui/atlas 等）。耗时 311ms。0 错误。

### ✅ 步骤 5：编译引擎
- **执行命令**：`cd build/workspaces/gcc && make -j10 config=release`
- **问题1**：链接 AtlasUI 失败 `ld: framework 'AGL' not found`。根因：wxWidgets 3.2.8 的 `wx-config` 输出 `-framework AGL`（脚本 `libraries/macos/wxwidgets/lib/wx/config/osx_cocoa-unicode-static-3.2` 第 1028 行 `ldlibs_gl="-framework OpenGL -framework AGL"`）。AGL.framework 在 Xcode 26 SDK 已不存在（Apple 早已废弃）。AGL 冗余，OpenGL framework 已覆盖。
- **修复**：去掉 wx-config 该行的 `-framework AGL`（改为 `"-framework OpenGL"`）。重新 `update-workspaces.sh` 重新生成 makefile（验证 AtlasUI.make 0 处 AGL）。注意 wx-config 是符号链接，真实文件在 `lib/wx/config/osx_cocoa-unicode-static-3.2`。
- **结果**：✅ **引擎编译成功，0 error**。产物：
  - `binaries/system/pyrogenesis`（82MB，主程序）
  - `binaries/system/libAtlasUI.dylib`（11MB）
  - `binaries/system/ActorEditor`
  - 测试目标 `test` 也链接完成。
- **无害警告**：`ld: warning: ... libmozjs128-rust.a ... built for newer macOS version (26.0) than being linked (11.0)` —— Rust compiler_builtins 编译目标版本与链接目标不一致，仅警告不影响运行。

### ✅ 步骤 6：运行游戏
- **冒烟测试**：后台启动 `./pyrogenesis`，日志显示初始化正常（`Sound: AlcInit success, using OpenAL Soft`，硬件检测、计时统计正常，0 error）。
- **结果**：✅ **游戏成功启动并运行**。用户在自己的终端启动后游戏窗口正常弹出，可正常游玩并主动退出。
- **运行方式**（今后启动）：
  ```bash
  cd /Users/astra/Documents/ai/learn/game/0ad-0.28.0/binaries/system
  ./pyrogenesis            # 游戏
  ./pyrogenesis -editor    # Atlas 地图编辑器
  ```

---

## 已知风险 / 待处理

- `build-macos-libs.sh` 内写死库下载 URL，若失效需手动补 tarball。
- clang 21 较新，老库可能因 `-Werror` 失败；`libraries/macos-patches/` 已带补丁会自动应用，若仍失败再单独处理。
