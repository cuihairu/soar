# 已知缺陷台账（BUGS.md）

用户报障的登记与收口记录。每条记录现象、根因、排查过程、修复与验证；
如实写，不美化。新缺陷登记在末尾，收口后补验证证据。

---

## 1. Windows nightly 包解压后运行报「缺少 DLL」（已修复）

- **现象**：用户下载 nightly `soar-windows-x64.zip`，解压双击
  `soar.exe` 报缺少多个 DLL，无法启动。
- **根因**（三层，CI 复现坐实）：
  1. libtorrent 的 `find_package(OpenSSL)` 从未命中 vcpkg——
     `vcpkg.json` manifest 没声明 openssl → CMAKE_PREFIX_PATH 空 →
     模块落到打包机现成库（Windows 是 PATH 里的系统 OpenSSL），
     exe 导入的 `libssl-3-x64.dll` / `libcrypto-3-x64.dll` 根本不在包里；
  2. MSVC 运行库（`MSVCP140` / `VCRUNTIME140` / `VCRUNTIME140_1`）
     无人捆绑；
  3. vcpkg applocal 只搬它认得的 SDL2/fmt，其余全漏。
- **修复**：`vcpkg.json` 声明 openssl；`scripts/stage-windows-dlls.sh`
  按 dumpbin 依赖闭包递归捆 DLL；CI 打包与验证共用该脚本，闭包里
  resolve 不到的名字直接失败、不出不完整的包。
- **验证**：干净目录 + PATH 只留 System32 实跑 `--version` 退出码 0
  （runner 自带的运行库会把漏捆掩盖掉，收窄 PATH 后缺一个立刻现形）；
  nightly 37145221440 的包回传验证自包含。
- **提交**：dbd3db8 → ab67dd2 → 545bfe2 → 97f37ae（含 CI 退出码修复）。

## 2. Windows 编译产物双击运行「黑框一闪而过」（已修复）

- **现象**：用户双击 soar.exe，出现一个黑色控制台窗口一闪而过，
  看不到任何界面或报错。
- **排查**（逐项过常见根因，留痕）：
  - **缺 DLL**：与缺陷 1 并案，已由闭包捆绑修复——但修完仍闪退，
    说明另有主因；
  - **启动即 panic/异常**：代码库是 error_code 风格、无异常路径，
    启动早期失败全部走 `return` + stderr 打印，排除；
  - **工作目录/配置文件缺失**：状态文件（recent 列表等）读写全是
    best-effort（失败静默跳过），缺目录不崩，排除；
  - **控制台程序被当 GUI 双击**：**确认为主因**。`soar.exe` 是控制台
    子系统程序：资源管理器双击 → Windows 为它新开一个控制台 →
    `main` 打印 Usage/错误后 `return` → 控制台随进程退出瞬间关闭。
    「黑框」就是那个短命控制台；一切只写 stdout/stderr 的启动失败
    （含无参数的 Usage）在双击场景全部不可见。
- **修复**（2026-10，与包格式批并案）：
  1. **双前端**：`soar.exe`（控制台，CLI 行为不变）+ 新增
     `soarw.exe`（GUI 子系统，`WinMain` 入口，无控制台）——mpv 的
     mpv.exe/mpv.com 双二进制先例。安装包的快捷方式指向 soarw.exe；
  2. **启动错误可见化**（`src/app/startup_report.{h,cpp}`）：任何
     启动早期失败必须留痕，不许静默闪退——
     - 失败类（源打开失败、torrent 启动失败、SDL 初始化/渲染器失败）：
       追加一行带时间戳的记录到
       `%TEMP%\soar-startup-failures.log`（`SOAR_STARTUP_LOG` 可覆盖）；
     - 对话框（仅 Windows）：无可用交互 stdout 时弹出消息框——
       GUI 子系统双击（无控制台）必弹；控制台程序独占控制台
       （资源管理器双击）必弹；终端共享控制台、管道捕获（CI）、
       重定向到文件都不弹（打印即可见，弹框反而会挂起自动化）；
       `SOAR_NO_DIALOG=1` 一律豁免（CI 保险）；
     - usage 类（无参数/未知选项/未知后端/无源）：预期行为非失败，
       只弹对话框、不写日志。
  3. **CI 防回归**：ci.yml / daily-build 的 Windows 冒烟断言
     soarw.exe 的 PE 子系统 = 2（GUI）、`--version` 经句柄重定向可捕获、
     无参数（`SOAR_NO_DIALOG=1`）退出码 2，以及安装器实装后窗口站住
     （dummy 驱动 + 存活断言）。
- **验证**：本地 10 条退出路径回归 + 3 条新增日志/对话框测试绿；
  CI Windows 腿第一次整腿实跑（run 37169343362）在编译期抓出一个真错——
  `GetConsoleProcessList(2, attached)` 参数序写反（首参应为进程数组），
  MSVC error C2664 当场拦下（该行在 `#ifdef _WIN32` 块内，Linux 构建
  永远测不到；修复 7189e1b 经 mingw 交叉编译验证 API 签名层）；CI
  覆盖率读数（同 run）行 95.1%（5659/5952）、分支 85.18%（5797/6806）
  双过门禁，`startup_report.cpp` 行 27/27 = 100%；修复后 Windows 腿
  （PE 子系统校验/重定向捕获/窗口站住断言）与 nightly 安装器静默
  装→实跑→卸载走查由后续 CI run 终证。
- **残余（如实）**：`SDL_CreateWindow` 失败点（SDL_Init 成功后建窗
  失败，实践上极罕见）只打印不弹框不落日志——该路径无测试覆盖，
  为不突破覆盖率门禁未接线，留待后续测试收编批。
- **收口（2026-10-04）**：建窗失败分支已接线——`player_window.cpp`
  的 `if (!window)` 块与 SDL_Init/CreateRenderer 同款：print →
  `reportFatalStartupError`（Windows 下弹框 + 落
  `%TEMP%\soar-startup-failures.log`）→ `SDL_Quit` → exit 1，soarw.exe
  无控制台场景不再静默死。该分支的确定性端到端触发经实证不存在
  （SDL 2.32.10 探针走查）：建窗失败须 SDL_Init 成功而
  SDL_CreateWindow 返回 NULL——dummy / offscreen / x11（常规、1x1 屏、
  8bpp PseudoColor）下建窗恒成功；令 Init 失败的杠杆（bogus 驱动、
  断连 display、无效 `SDL_VIDEO_X11_VISUALID`/`SDL_HINT_VIDEO_X11_
  WINDOW_VISUALID`）全部落在 SDL_Init 点（已有测试覆盖）；
  RLIMIT_AS 扫描的失败断点在 SDL_CreateRenderer 阶段而非建窗；
  注入 SDL 失败等于 mock 被测库，按 coverage-notes §3.2 政策不做。
  故该分支维持"已接线、未覆盖"：接线在既已未覆盖的块内**只加
  分母 +2 行、零新增分支**，门禁数学成立。本地双树全量 8/8 绿 +
  gcovr 行 95.1%/分支 84.6% 过；CI 终证（run 37191653811，35ee683）
  行 5660/5954 = 95.1%、分支 5795/6811 = 85.09% 双过门禁，
  `player_window.cpp` 缺失行 2058-2062 与预测一致。

## 3. 安装版 soarw.exe 双击启动弹错「No media source given / Usage」（已修复，待真机复测）

- **现象**：安装版双击 soarw.exe（桌面/开始菜单快捷方式、资源管理器
  直接双击），弹出对话框「soar 0.1.0 / No media source given /
  Usage: ...」——用户双击打开一个播放器，得到的却是一段命令行用法。
- **排查**：
  - 与缺陷 2 同根、是它的续集：双前端修复让黑框与启动失败可见了，
    但**没区分「双击」与「终端调用」的语义**——`soarAppMain` 无参数
    一律走 usage 退出 2，`usage 类` 启动对话框（缺陷 2 修的「可见化」）
    把这段报错原样弹了出来。「双击是启动，不是命令行」这个边界从
    没有被编码；
  - 资源管理器「打开方式」链路同查：安装器（soar.iss）原本**没有任何**
    文件关联注册（连 OpenWithProgids 都没有），`.desktop` 是
    `Exec=soar` 无参（菜单点开 = usage 退出且 Terminal=false 什么都不
    显示）——「双击媒体文件打开播放」的链路两端都没接线，argv 传文件
    的那段行为是好的（所有 CLI 测试都在跑），缺的是入口注册与空启动。
- **修复**（2026-10-05，与 #2 并案收口）：
  1. **入口语义分叉**：`soarAppMain(argc, argv, gui_entry)`——GUI 前端
     （`winmain.cpp` 的 `WinMain`，命令行经 `CommandLineToArgvW` → UTF-8）
     与显式 `--gui` 旗标置 `gui_entry=true`；无源时只有
     `!gui_entry || headless`（终端调用/headless）才打 usage 退出 2。
     `--help/-h` 照打 usage 退出 0；未知选项照打 usage 退出 2——
     「参数非法才输出 usage」的口径不变。控制台 `soar.exe` 无参行为
     逐字不变（退出 2 + Usage）；
  2. **空主界面**（`player_window.cpp`）：GUI 无源启动直接进窗口——
     `firstRunEmpty()`（当前无源且非 torrent 等待态）显示「Open a file」
     海报 + 「Drop a file here - R recent - H shortcuts」提示，HUD 正常；
     打开入口三路：**O 键** / **点海报**（Windows 下
     `GetOpenFileNameW` 真文件对话框、comdlg32 链接；其他平台降级
     toast「No file dialog in this build - drop a file to open」）/
     **拖放**（原 SDL_DROPFILE 路径）。help overlay 增 `O` 行。
     有源启动（关联双击、命令行）不受影响，走原有播放流程；
  3. **默认后端改 ffmpeg**：无显式 `--backend=` 时 `SOAR_WITH_FFMPEG`
     → ffmpeg、未编入 → null。原默认 null 对任何 URI 都「成功」假播
     10 分钟黑屏——GUI 空窗后续打开的文件（对话框/拖放/最近）会静默
     黑屏假播，必须用能真解码的后端；`--backend=` 显式指定行为不变；
  4. **文件关联接线**（收口 ③）：
     - Windows：soar.iss 注册 `Soar.Media` ProgId + 18 个媒体扩展的
       `OpenWithProgids` 候选（mp4/mkv/…/m3u8/mpd/torrent）——只作
       「打开方式」候选**不抢默认**，打开命令 `soarw.exe "%1"`，
       卸载时 ProgId 整键删、候选值逐个删（无痕）；
     - Linux：`.desktop` 改 `Exec=soar --gui`（菜单点开不再 usage
       静默退出）+ `MimeType=video/*;audio/*;application/x-bittorrent;
       x-scheme-handler/magnet;`；
  5. **CI 同步改**：ci.yml / daily-build 的 Windows 冒烟「soarw 无参
     退出 2」断言改为「无参空启动 8 秒存活」（`SOAR_NO_DIALOG=1` 下
     真退了才判——exit 2 = usage 回归，唯一豁免仍与窗口站住断言同款：
     exit 1 + SDL_ 日志的渲染器缺失干净失败）；daily-build 安装器走查
     增断言：装后 `HKLM\Software\Classes\Soar.Media\shell\open\command`
     指向 soarw.exe、`.mp4\OpenWithProgids` 有 Soar.Media 候选；
     卸载后两者必须消失。
- **验证**：
  - 本地 CLI 冒烟 8 项：无参 exit 2 + Usage；`--help`/`-h` exit 0；
    `--gui --headless` 无源 exit 2（headless 是显式命令行语义）；
    默认后端打印 `Using FFmpeg backend`；`--version` 0；`--bogus` 2；
  - 本地 Xvfb 走查（SOAR_ENABLE_IMGUI=ON 树，display :103）：空窗海报
    「Open a file / Stopped / Drop a file here - R recent - H shortcuts」
    + 完整 HUD；按 O 出 toast「No file dialog in this build - drop a
    file to open」（Toast 800ms，首拍 0.8s 恰好过期，0.3s 重拍实锤）；
    H 帮助面板第 2 行 `O / Open a file (Windows dialog)`；Esc 退出；
  - 新增测试 4 条：`--help/-h` 退出 0、`--gui --headless` 无源保持
    usage 退出 2、默认后端解析为 FFmpeg（fixture 门控）、X11 空窗端到端
    （injector `empty` 模式：O 键 → 点击 → Escape，断言 exit 0 且无
    Usage/No media source 文本）；
  - 七腿 CI 终证：run 37231910426（提交 9b1e0d0）七腿全绿，行
    95.1%（5686/5980）、支 85.2%（5829/6845）——分母较上批
    （run 37191653811：5660/5954、5795/6811）+26 行/+34 支即本批
    新代码，门禁 95.0/84.6 双过；Windows 冒烟新断言（无参空启动
    存活）与 daily-build 安装器注册表走查随该跑生效。
- **残余（如实，2026-10-15 收窄口径）**：三条链路的 **soar 侧行为 CI 已覆盖**——
  双击语义（windows-latest 冒烟「soarw 无参空启动 8 秒存活」，exit 2 判 usage
  回归）、装后文件关联注册（daily-build 安装器走查断言
  `HKLM\Software\Classes\Soar.Media\shell\open\command` 指向 soarw.exe、
  `.mp4\OpenWithProgids` 有 Soar.Media 候选，卸载后两者消失）、空窗与打开入口
  三路（X11 走查 `empty` 模式：O 键 → 点击 → Escape，断言 exit 0 且无 Usage
  文本）、argv 传播的关联播放行为（所有 CLI 用例都在跑）。**仍待真机的只有
  操作系统壳行为**：资源管理器里实际双击 /「打开方式 → Soar」由 Explorer 发起
  的那一次进程拉起（CI runner 无交互桌面；这是壳行为，soar 收到
  `soarw.exe "%1"` 后的行为已在上面覆盖）、以及 `GetOpenFileNameW` 对话框被
  真实点选（对话框可 UIA 自动化，但新增 Windows-only 用例在本机无 Windows
  环境无法迭代、只能从 CI 日志定位，flake 风险高于收益）。
  **真机复测进展（2026-10-17 Windows 真机，安装介质=nightly zip 解压直跑）**：
  Explorer 拉起半已实证——以 `explorer.exe soarw.exe`（Explorer ShellExecute
  同路径）拉起，进程 cmdline 仅 exe 路径无参数泄漏、无 usage/#32770 对话框、
  空主窗（SDL_app/「soar」）4s 内立起且存活 ≥9s，截图
  `evidence/bug3-retest-2026-10-17/explorer-launch-empty-window.jpg`；
  真文件对话框点选半**本会话未能完成**——自动化会话无法把前台焦点交给
  SDL 窗口（SetForegroundWindow/点击+AttachThreadInput/PostMessage 三法均
  无法唤出 GetOpenFileNameW 对话框，foreground 恒不为 soar 窗），属自动化
  会话注入限制而非产品缺陷，该项仍待真人桌面点选。
  **唤起半已解封锁（2026-10-24）**：`--open-dialog` 落地——进程自己首帧后
  唤起 GetOpenFileNameW，不经过键盘快捷键，也就不再需要前台焦点注入。
  剩余两步与两分钟复测配方：① `soarw.exe --open-dialog` 起进程（无源空窗
  +对话框）；② 在对话框里选任一媒体文件点「打开」（真人点选，或 UIA 驱
  动——文件名编辑框 ValuePattern 置路径 + 「打开」钮 InvokePattern，均不
  需前台）；③ 断言播放开始（窗口标题变媒体名/画面出现/`--backend=null`
  时 CLI 事件流出 media-info）。对话框本体是否在非前台会话里立起、点选后
  openSource 是否吃进路径，是仅剩的两处待观测点（真机 openclaw/imac/.5 在位，待在其上观测）。
  **真机复测（2026-11-21，双机：openclaw 10.147.19.49 + imac 192.168.5.117，安装介质=
  夜构建 `soar-windows-x64.zip` 解压直跑）**：观测点 (a) 对话框在非前台会话里是否立起
  **已证伪「立不起」——它立得起来**：以计划任务（`LogonType Interactive`，全程无人碰机器、
  无前台焦点）拉起 `soarw.exe --open-dialog --backend=null`，SDL 主窗（`SDL_app`/「soar」）
  1s 内立起，对话框「Open media file」**t=5s 立起并全程可见**（EnumWindows 逐 5s 枚举 95s
  恒在列；两张全屏实拍 `evidence/bug3-retest-2026-11-21/dialog-up-openclaw-0811.png` /
  `-0826.png` 实照出：面包屑 `Administrator > soar-nightly`、文件表列出 `sample.mp4`
  12KB、`Media files` 过滤器、文件名框空、右下「打开(O)/取消」齐全；`--open-dialog` 首帧
  唤起路径在真机成立，不依赖前台焦点）。
  观测点 (b) 点选后 openSource 是否吃进路径**本会话未闭环，属自动化会话注入限制而非产品
  缺陷**，四重交叉证据：① **对照排除 soar 侧**——同一任务会话里 PowerShell 直接
  P/Invoke 调 `GetOpenFileNameW`（同结构同标题）也挂起不返回、20s 无窗口可见，即
  comdlg 基础设施本身在该会话里不成立；② **检测面漏判**——诊断曲线（逐 5s 同时截屏 +
  窗口枚举）里 `EnumWindows` 全程见「Open media file」而 `FindWindowW(null, title)` 全程
  False（同一轮、同一进程内两法对读，非跨轮拼接），据此判存在与否一律走 EnumWindows；③ **注入不触发**——post 进
  `SDL_app` 窗的 `WM_LBUTTONDOWN/UP`（480,270）与 `WM_KEYDOWN 'O'` 共 20 轮，均不唤出
  对话框（SDL/ImGui 输入面不吃 posted 事件），imac 同形复现 3 轮（96GB 内存，排除内存
  假设）；④ **非确定**——同机同脚本，对话框只在少数轮次立起：三轮立起（两轮有全屏
  实拍，诊断轮由 EnumWindows 逐 5s 记录 95s 恒在列），其后 openclaw 6+3 轮 + 40 轮
  重试环、imac 3 轮 + 40 轮重试环全部不立起。
  故剩余半需**真人在真桌面点选**（对话框本体、过滤器、目录初值均已实拍实证，点选后
  `openSource` 的下游路径由 CLI argv / SDL drop 两条同源入口的用例覆盖）。
  Linux 文件管理器的实际打开链路（desktop MimeType 声明面已接线）未在真桌面
  环境走查；`.desktop` 已收敛单一来源 `packaging/linux/soar.desktop.in`
  （deb/rpm 与 AppImage 两脚本原本各写一份 heredoc，会漂移），打包时
  `desktop-file-validate` 在场即跑。

## 4. CLI 播放自然结束后进程偶发不退出（收尾段两处无界等待已修 c416163；挂点栈已取 38803623890：backend stop() 的 thread join，解码线程退出链已逐点审计 R1021）

- **现象**：CI 集成测试里 `soar --headless` 子进程播完流媒体后不退出，
  被 `runCli` 的 `timeout` watchdog 杀成 exit 124，断言失败。五起
  （原第六起已改判划归 #7，见下）：
  1. run 37575751946 tsan 腿（ab1cddf）：DASH case（test_cli.cpp:3998），
     44/45 过；
  2. run 37586409981 no-imgui fallback 腿（9d6ede5）：多变体 HLS case
     （test_cli.cpp:3937），有完整踪迹——事件流走到 `download 100%`、
     `event: state=3`（PlaybackState::Ended）之后进程未退出，挂到
     600s watchdog；
  3. run 37575751946 asan 腿同 run 的 `soar_p2p_tests` 600s 超时零踪迹
     （进程被杀时输出全在未 flush 的缓冲里）——是否同族（线程收尾挂死）
     无法归因，行缓冲 main 落地后下次复现有踪迹可判。
  4. run 38525153344 tsan 腿（083cebf）：RTSP live 用例（test_cli.cpp:6746）
     exit 124 挂满 600s——同族第四起、首例 RTSP；该 helper 未设
     SOAR_HANG_DUMP 故无栈。同 SHA rerun 七腿全绿=间歇性确认。已给
     runHeadlessOverRtsp 补 probe + 124 重试（镜像 HTTP 版三件套）。
  5. run 38626233481 coverage 腿（c416163）：windowed --cast 走查（
     test_cli.cpp:3294）launch 5 `--gui` 空窗 exit 124 挂满 120s。
     同形（watchdog 124）但走窗口路径、非 headless 流媒体族——该
     launch 无媒体无 cast 会话，六发里仅它挂、renderer 侧全净；仅最慢
     的 coverage 腿挂（tsan/asan 同 case 全绿）= XTEST 注入没落地族
     签名（escape_until_gone 的 Esc 风暴没关掉窗口，injector 退 4 但
     退出码当时被丢弃）。同 SHA coverage rerun 全绿 + 94.5/84.1 双门禁
     过 = 间歇确认。该走查当时未武装探针——已补：六发全部武装
     SOAR_HANG_DUMP + 六处 injector 退出码进结果行（injector≠0 ⇒ 注入
     没落地；injector=0 且 cli 124 ⇒ 窗口已关进程未退=真收尾挂死），
     下次复现自带分类与栈。
  6. ~~run 38792276031 coverage 腿（4e554bb）：library overlay 走查
     （test_cli.cpp:4678）cli 124 挂满 600s~~——**改判：非 #4 族，划归
     #7**。当时的补救（runCli 统一 `SOAR_HANG_DUMP=1` 前缀 + 本用例
     injector 退出码进结果行）落地后本地 2/2 复现成功，且证据反挂死：
     结果行 `cli exit=124 injector=7`，SIGABRT 栈停在
     `SDL_RenderSimulateVSync`（进程健康、纯空转）——124 是 injector
     判负 7 后弃窗离场，把子进程留给 watchdog 的伴生现象，不是收尾
     挂死。根因与修复见 #7。
  7. run 38803623890 tsan 腿（19a9df1）：RTSP live 用例（test_cli.cpp:7185）
     第一子进程挂死，**SOAR_HANG_DUMP 交出本缺陷首个栈**：主线程
     `Player::stop()`（player.cpp:46，实为 backend stop()）卡在
     `std::thread::join()`，调用方 soarAppMain main.cpp:546（headless
     收尾的 seek→pause→stop 序）；trail 止于 live-seek 报错后，与
     「state=3 后停在 stop()」形态一致、且坐实 join 段而非 rewind/
     背压两处已修点。探针自身在 tsan 下会引来一条 signal-unsafe
     WARNING（handler 里 backtrace 的 malloc）——warning 级不抢退出码，
     dump 完整打印，属预期噪声。该 case 的 retry 子进程干净退 1（非
     挂死）导致用例判负——exit 1 形态此前未见，疑夹具复放时序 flake，
     与 #4 独立。后续 SHA（1b9d37a，run 38816561980）的 tsan 腿全绿：
     该 flake 未复现、#4 族也未复现（一次运行不足以坐实归因，留作
     挂账观察）。
- **已知事实**：headless 路径是 open→play→seek→pause→stop 直线序，
  没有自然结束等待循环（早版记档「主循环已按 main.cpp:322 break」
  有误——现行 main.cpp 322 行在 backend 构造块内，无此循环）。EOF
  处理必发 state=3（Ended），其后 stop() 收尾必发 Stopped+position：
  incident 2 的 trail 止于 state=3，坐实主线程停在 stop() 内（收窄
  论证见下 2026-10-14 晚间续审与 2026-10-15 段）。与 sanitizer 无关
  （第 2 起在无 sanitizer 的 fallback 腿）；与本批改动无关（两 commit
  分别只动 docs、测试日志缓冲、workflow）。间歇性：同 case 在多数
  run 秒级干净退出。
- **排查**：`--log-failed` 前四起对比，第 2 起的完整事件流坐实「已 Ended
  未退出」；本地多次重放 HLS/DASH case 未复现（runner 特定时序）。
  2026-10-10 复查：headless 收尾链逐环审计（Player 薄封装、stop()/
  close() 先 join 后关 SDLAudio、SDLAudio 自带互斥、torrent_stream
  声明序先于 player 析构）未找到确定性缺陷；本地 70 次重放（hls_hi/
  master/dash，per-run server 复刻测试生命周期）零挂死。2026-10-14
  追加 36 次单核挤轧重放（taskset -c 0 覆盖构建跑 dash/master/media
  三 case 各 12 轮）依旧零挂死——runner 特定时序的假设再增强，
  仍等 SOAR_HANG_DUMP 在 CI 下一次挂死时交栈。
  2026-10-14 晚间续审（巡检）：RTSP 案补上此前缺位的本地重放——
  36 轮单核逐进程退出码复刻测试夹具（cov3 18 + tsan 12 + tsan-o0 6，
  全部 1-3s 干净退出），该 bug 本地累计 142 轮重放零复现。踪迹形态
  把挂点收窄进 stop() 本身：incident 2 的 trail 止于 state=3 且其后
  无 state=0——stop() 收尾必发 Stopped+position，故 return 0 之后的
  析构链（libtorrent 销毁、SDL 拆台）被排除，主线程停在 stop() 的
  join 或其后段。该段全等待面复核无确定性缺陷：读阻塞有中断回调
  （should_stop 即弃读，rtsp/udp 轮询环会再查）、循环顶与 pacing
  （waitForPresentationTime）谓词均含 should_stop 且 stop() 通知的
  正是同一 cv、队列满走丢弃不阻塞、EOF 后循环尾零阻塞、锁内无
  emit（stop/close 的 emit 都在锁外）；stop() 后置的 selectTrack
  （字幕）在已 join 的线程上走直接换装分支（ffmpeg_backend.cpp
  1440-1470），无二次 join。
  同族窗口路径另查出一处确定性顺序缺陷：窗口事件循环退出后
  `SDL_Quit()` 先于播放停止——解码/音频线程仍在跑时 SDL 音频子系统已拆。
  已修：`runPlayerWindow` 在循环后、SDL 拆台之前先 `player.stop()`
  （join 先于子系统拆台；空窗/无媒体两路 stop() 均有早退保护）。
  2026-10-15 收尾段缺陷定位与修复（巡检 R0233）：把 stop() 收尾段的
  全部等待面逐环过一遍后，定位到两处「无界且对中断不敏感」的等待——
  都是代码可证的缺陷，但触发条件本地都构造不出：

  1. **stop() 的 rewind seek 无界**：stop() 先把 should_stop_decoding_
     复位为 false，再做 rewind seek（seekToTimestamp(0)）。复位使中断
     回调不再 abort 这次 avio；而 stall watchdog 只在 av_read_frame 周围
     布防（network_read_started_ms_），rewind 的 seek 完全不在其覆盖内。
     若 demuxer 的 seek 会重新拉取 playlist/manifest（HLS/DASH 类），
     源已死时这次 seek 可以永久挂住，且它持着 decode_mutex_ 与调用方
     线程——正是「state=3 后主线程停在 stop()」的形态。
     修复：给 stop() 的 rewind 加 2s 预算（bounded_io_deadline_ms_ +
     kStopRewindLimit），中断回调在预算耗尽时 abort 这次 avio；seek 超时
     则失败返回，play() 另有自己的 rewind 路径，position 已清零。
  2. **playAudioFrame 的音频背压循环对中断不敏感**：
     `while (queuedBytes() > max_queued) SDL_Delay(5)` 的唯一出口是设备
     把队列排空。设备一旦停止排空（SDL 音频设备异常/被抢占），解码线程
     就停在 SDL_Delay 里，stop() 的 join 跟着挂死。
     修复：循环条件加 should_stop_decoding_ / seek_requested_ 谓词，退出
     后若队列仍满则丢弃该帧（seek 会清空设备队列，stop 不排空）。

  踪迹形态复核（修正本条此前的 trail 重建）：stderr 是逐行无缓冲
  （strace 证实每行一次 write(2)），故 incident 2 的 trail 完整有序；
  但 streaming 用例不传 --cache-dir，use_cache=false，DownloadProgress
  只从 avioReadCallback（缓存路径）发出——`download 100%` 不可能来自
  HLS master 用例，本条此前把同日志其他用例的 trail 拼进了 incident 2。
  HLS master 夹具不可 seek（media_info_.seekable=false），seek(1s) 立即
  失败；本地该 run ~0.2s 收尾，因为 main 抢在 EOF 前 stop() 杀掉解码循环。
  EOF 处理无歧义（playback_state_=Ended; emit(StateChanged); break;），
  故 state=3 坐实解码线程已退出、main 未到 pause() 的 emit——挂点确在
  stop() 内。

  复现尝试（如实）：本地累计 ~182 轮重放（142 轮既有 + 本轮 40 轮
  tsan 树三用例连跑，~2s/轮）零复现；gdb 强制竞态（main 停在 seek 行、
  解码线程跑）因 cov3 解码 ~0.15x 实时 + ALSA 开失败 ~100ms/帧，9s 内
  解码线程只到 1400ms/6037ms，未能逼出「Ended 后 seek」路径。两处缺陷
  的触发条件分别是「设备停止排空」与「rewind seek 做阻塞网络 I/O」，
  本地夹具（VOD ENDLIST，rewind 不做网络 I/O，strace 证实）都无法构造。
  结论：根因是代码可证的缺陷族，非本地可复现；SOAR_HANG_DUMP 探针
  保持布防，等下次 CI 挂死交栈以最终归因。
  2026-10-16 退出链逐点审计（巡检 R1021，无本地复现、纯代码可证）：
  把 decodeLoop 的每个阻塞点对照 stop() 的 should_stop_decoding_=true
  + decode_cv_.notify_all() 逐个核，结论是**仓内已无残留无界等待**，
  唯一条件性缺口落在 FFmpeg 内部：
  - **join 不自死锁**：stop() 持 decode_mutex_ join（ffmpeg_backend.cpp
    915-919），而解码循环全程不取该锁——设计如此，applyPendingAudioTrack
    与 applyPendingSubtitleTrack 两处注释明示「the decode thread, which
    never takes decode_mutex_ (close() joins while holding it)」
    （3874-3877、3935-3937）。循环只取 state_/video_queue_/audio_queue_/
    subtitle_frame_/video_frame_/audio_device_/pending_audio_/
    pending_subtitle_ 八把锁，与 join 无交叠。
  - **唤醒不丢**：should_stop_decoding_ 为 std::atomic<bool>
    （include/soar/core/ffmpeg_backend.h:446），两处 cv 谓词（2831 循环顶、
    3194 waitForPresentationTime）均含它，stop() 通知的正是同一 cv。
  - **逐点覆盖**：drainFrameQueues（3145）循环条件即 should_stop；队列
    推送（3101/3119）丢最旧不阻塞；renderVideoFrame（3633）/
    playAudioFrame（3668）短互斥 + 非阻塞 SDL 写；音频背压循环
    （3763-3766）已带 should_stop/seek_requested_ 谓词、满则丢帧
    （3767-3772，c416163 修复在位）；fatal()（526）两把短锁即返。
  - **唯一条件性缺口（FFmpeg 内部，仓内无对应代码）**：av_read_frame
    （2911）的中断回调（2320-2358，should_stop 即弃读）只在 avio 的
    retry 路径、即底层传输返回 EAGAIN 时被咨询。RTSP live 的传输若停在
    一次从不返回 EAGAIN 的阻塞调用里，中断回调无从触发，循环停在 2911
    行、stop() 的 join 随之挂死。这与两起已取栈（38525153344、
    38803623890，均 RTSP live + 收尾、trail 止于 live-seek 报错）形态
    一致，也解释间歇性：需要 stop() 恰落在读阻塞窗口内。
- **缓解**：watchdog 按设计把挂死转成干净断言失败（exit 124 带完整
  输出），套件不再整段超时；p2p 套件自定义 main 行缓冲 stdout
  （14226b2），下次挂死日志保底有 banner 与最后开始的 test case。
- **留栈探针（2026-10-10 落地）**：runCli 看门狗改 `timeout -s ABRT
  --kill-after=10`（timeout 仍退 124，重试逻辑不变）；soarAppMain 在
  `SOAR_HANG_DUMP=1` 时装 SIGABRT 处理器，打印当前线程 backtrace
  （带 tid 归属，进程向信号可能投递到任一线程）后按默认处置终止，
  runHeadlessOverHttpDir 为子进程设置该 env。下次 CI 挂死日志自带
  挂死线程的栈，可直接定位收尾段挂点。
  盲点补（9be541c，2026-10-14）：124 重试放行时首子的 dump 随被丢弃
  的捕获缓冲消失——单次挂死在绿腿日志里本会不可见。现两个流媒体
  helper 的重试先打印首子末 4096 字节（hangDumpTail 截尾，带单测）
  并 fflush 再重试；自此单次挂死也在绿腿日志留下栈，且即使重试子
  再挂死套件被 ctest 收割，已 flush 的尾巴不丢（p2p 行缓冲教训）。
- **残余（如实）**：两处收尾段缺陷已修（见上 2026-10-15 段），退出链
  亦已逐点审计、仓内无残留（见上 2026-10-16 段），但根因始终未经本地
  复现坐实——触发条件（设备停止排空 / rewind seek 阻塞网络 I/O / RTSP
  live 传输不返 EAGAIN）本地夹具构造不出。SOAR_HANG_DUMP 探针保持布防，
  下次 CI 挂死交栈即可最终归因；若栈落在别处，按栈再查。

## 5. macOS nightly 包解压后运行报 dyld「Library not loaded: libbrotlicommon」（已修复）

- **现象**：CI 38772332064（1e2c09a）macOS 腿在打包冒烟步挂：
  `dyld: Library not loaded: @rpath/libbrotlicommon.1.dylib，
  Referenced from: stage-verify-mac/lib/libbrotlidec.1.dylib`，
  `./stage-verify-mac/soar --version` 退 134。13 个测试全绿、brew 路径
  断言也过——死在闭包缺一个二阶依赖。
- **根因**（两层）：
  1. vcpkg registry 漂移：freetype 的 `[brotli]` 特性引入 brotli
     1.2.0，且该依赖以**共享库**形态进入链接（dylib 进了 otool 闭包，
     而非此前面板以为的静态苹果三元组）；
  2. `stage-macos-dylibs.sh` 的闭包游走把**所有** `@rpath/` 引用当作
     「无需文件」跳过——对搬进 bundle 后的 brew/vcpkg dylib，烤进二进
     制的 rpath 指回构建机，`libbrotlidec` 的
     `@rpath/libbrotlicommon` 同伴因此被漏捆，包在新机器上必死。
- **修复**：游走为每个 staged 项并行携带**原始路径**；`@rpath/` 与
  `@loader_path/` 引用按引用方原始目录解析同名同伴（brew/vcpkg 都把
  同 formula 的 dylib 放一目录），解析得到即入队捆包并把该引用
  `-change` 成 `@loader_path`；解析不到维持原跳过（`@executable_path`
  仍跳过），绝对路径引用的不可解析即失败语义不变。
- **验证**：本机假 otool/install_name_tool/codesign 探针复刻 CI 形状
  （exe → 绝对路径 libfreetype → `@rpath/`libbrotlidec →
  `@rpath/`libbrotlicommon）：旧脚本 staged 2 个（缺 brotlicommon，
  即 CI 死状），修复后 staged 3 个全闭包；真机验证看后续 CI macOS
  腿与 nightly。

## 6. CI tsan 腿 `queue positionals` 用例退 66（间歇，待复现归因）

- **现象**：run 38786141262（3ecb72f）tsan 腿 13/14，
  `test_cli.cpp:4055`（queue positionals 用例）
  `CHECK( run.exit_code == 1 )` 实得 **66**；全套其余用例与
  asan/coverage/各平台腿全绿。
- **签名判读**：66 = TSan 检出 race 后的默认退出码
  （`halt_on_error=1` 下首报即退）——与 #4 的 124（挂死超时）不同类。
  race 报告本体被 `runCli` 捕获进 `run.output`（stderr 已合并），
  但断言只打印数值，报告从未落 CI 日志——本次不可归因。
- **间歇证据**：同一 SHA 的平行 run 38784277357 tsan 全绿
  （3ecb72f 对 13c695d 零代码差：只动打包脚本与本文档）；本地
  build-tsan1016（CI 同配方 `-fsanitize=thread -g` +
  `halt_on_error=1`）27 次尝试零复现（直跑同命令 20 轮 + 带夹具
  媒体全套 2 轮——38.2s 与 CI 35.8s 同量级 + 单核 taskset 钉死
  6 轮）。判间歇，按 c416163 先例同 SHA rerun。
- **改进**：两个同形 renderer 失败用例（4035/4055）
  `CHECK` → `CHECK_MESSAGE` 携带 child output——下次命中，
  race 报告直接出现在 CI 日志，归因不再靠猜。（已落地 `4e554bb`，
  码上两处 `CHECK_MESSAGE` + 码注引本 run。）
- **复现战役续（2026-12-05，新树 build-tsan1205 = CI 同配方
  `--preset linux-system -fsanitize=thread -g`）**：目标用例全名
  `-tc` 精确匹配（1 ran | 79 skipped 口径正常）40 轮 + 带 24 变量
  夹具 env 的 `soar_cli_tests` 全套 2 轮（40.2s/轮，X11 臂按 tsan
  口径跳过）——**全零命中**；本地累计 27（build-tsan1016）+ 42
  （本轮）= **69 轮零复现**。间歇判定维持；归因不再叠本地轮数
  （边际收益趋零），等 CI 命中由 `CHECK_MESSAGE` 出报告本体。
## 7. scrape 批把库 overlay 整体抬高一行，走查坐标错位（已修复）

- **现象**：run 38792276031 coverage 腿（4e554bb）library overlay 走查
  （test_cli.cpp:4678）cli 124；本地 2/2 复现，结果行
  `cli exit=124 injector=7`——7 定义为「a2 在 Recent 行的 x 下幸存」。
- **根因**：13c695d（scrape 批）在 `drawLibraryOverlay` 头部按钮后加了
  **无条件** `ImGui::SameLine()` 再判断 `meta_ready_ && SmallButton
  ("Scrape")`——无端点的会话按钮不渲染但 SameLine 已生效，
  「Watched folders (1)」标题被拉上按钮行，overlay 内其下所有内容
  （文件夹行、分隔线、bucket 列、搜索框、条目行）整体上移一行距
  （约 19px）。走查坐标钉在 f5ab9b3（搜索框批，13c695d 之前）：
  「Recent」点击 (280,181) 落进 Resume 带（实测 177-187），Resume
  下仅 a1 一行，第二槽空 → a2 的 x 点击落空 → a2 幸存 → injector
  判 7 弃窗离场 → 子进程空转到 watchdog（SIGABRT 栈在
  `SDL_RenderSimulateVSync`，进程健康）→ cli 124 假象。
- **取证手段**（一并落地，4e554bb 后测试批）：X11 探针逐输入截图 +
  位图字体字形模板解码——bucket 标签实测 All@144/Recent@163/
  Resume@182/Finished@201（钉值 163/181/200/219，整差一行距），
  搜索框提示实测 150（钉值 ~169）、条目行 175/193（钉值 194/213）。
- **CI 为何漏过**：13c695d 之后全测试套从未完整跑绿——38784277423
  取消、38786141262 取消（4e554bb push 的 cancel-in-progress），
  38784277357「绿」是 deploy-only 轮（无测试腿）。1e2c09a 的 38772332024
  是最后一个真绿，早于 13c695d。
- **修复**：SameLine 移进 `if (meta_ready_)` 门内——无端点会话标题
  回到自己的行，overlay 恢复 13c695d 前几何（标题@119、文件夹行
  @138、bucket 163/182/201/220、搜索框 158-174、条目行 193/213，
  与钉值一致），有端点会话的 UI 不变。本地验证：走查用例修前 2/2
  红（injector=7）、修后绿；`soar_cli_tests` 全套（X11 口径）120.8s
  过、tsan 口径 5.4s 过、ui/metadata/library 三套过。
