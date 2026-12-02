# GitHub 收藏 · 按分类整理

整理时间：2026-12-02，共 43 个。收藏序号不变，括号里是原来的批次 / 来源，方便对照。每个链接单独占一行，前后留空行，方便复制。

---

## 一、游戏逆向与安全（29 个）

**收藏 4（原项目 16）· morluto/rea**（TypeScript，421k+ star，2026-11-02/03）

https://github.com/morluto/rea

10 月最火的一个，让你的 Agent 去“逆向”任何一个应用：不管是网站、桌面软件还是没有源码的原生程序，它都能帮你搞清楚这个软件每个功能是怎么实现的，而且每一条结论都会附上证据和它的局限，不会瞎猜。适合做逆向、做竞品分析，或者想搞懂一个黑盒软件内部逻辑的人。

**收藏 7（第二批 7）· NationalSecurityAgency/ghidra**（约 79k–97k star）

https://github.com/NationalSecurityAgency/ghidra

美国 NSA 开源的老牌逆向工程框架，拿来分析二进制程序、看汇编、做反编译。适合做逆向、恶意软件分析、安全研究的人，功能很全，就是上手要花点时间学。

**收藏 8（第二批 8）· SnailSploit/Claude-Red**（8,649 star，2026-10-24）

https://github.com/SnailSploit/Claude-Red

给 Claude skill 系统整理的一套进攻性安全 skill 库，按不同的攻击面分门别类，帮 Agent 建立一套进攻测试的方法论。只适合在已经获得授权的学习和测试场景里了解思路，不展开具体利用步骤。

**收藏 9（第二批 10）· zhaoxuya520/reverse-skill**（33,396 star，2026-09-01）

https://github.com/zhaoxuya520/reverse-skill

逆向工程和已获授权渗透测试的 skill 路由器，Agent 接到一个逆向任务时，它帮你按任务选合适的逆向方法，而不是上来就乱试。适合做逆向、安全测试，又想让 AI 按套路来的人。

**收藏 10（2026-11-03 游戏逆向 skill 批 3）· rehan-remade/universal-modder**（10 月 30 日第三方报道约 9,220 star）

https://github.com/rehan-remade/universal-modder/blob/main/skills/mod-any-game/SKILL.md

一个更大的 Mod 工具箱，一共 12 个 skill，包括逆向、侦察游戏、做素材、发布 Mod 等。它先帮你认游戏、认引擎和版本、看有没有反作弊、看存档在哪儿，再决定从哪条路下手，覆盖 Unity、Unreal、Godot、Source、Bethesda、Minecraft 等很多引擎。只限自有、单机、离线或已获授权的游戏，不碰带反作弊的联机游戏。

**收藏 11（2026-11-03 游戏逆向 skill 批 8）· OpenAisec/Miko 的 game-hacking skill**

https://github.com/OpenAisec/Miko/blob/main/data/skills/game-hacking/SKILL.md

Miko 大合集里的一个 game-hacking skill，描述是已授权的游戏安全、逆向、协议分析、内存分析、Hook 和自动化工作流指南。说白了，就是把游戏辅助开发当成逆向的一个分支：先理解游戏是怎么跑的，再在它的基础上扩展或改行为。只适合在自己拥有、单机、已获授权的场景里按流程走。

**收藏 12（2026-11-03 游戏逆向 skill 批 9）· leisdat/lethica 的 game-hacking-collection skill**

https://github.com/leisdat/lethica/blob/HEAD/skills/game-hacking-collection/SKILL.md

不是一个单一 skill，而是一份整理好的工具和 skill 索引，按平台分：安卓免 Root、Windows / Linux 桌面、Unity / IL2CPP、Unreal，还列了训练器、内存编辑器、C++ Mod 库、速查表，里面还引用了带 10 多个 skill 的大合集。适合不知道从哪儿下手、想先看一张“地图”再挑工具的人，挑的时候同样只选单机、离线方向。

**收藏 13（用户单发链接，2026-11-03）· 1llu50ry/mcp-gamehacking**（页面标题为 mcp-reverse，531 star，2026-10-05 创建，MIT）

https://github.com/1llu50ry/mcp-gamehacking

给 AI 助手用的逆向工程总插头，专业叫 MCP 服务器。平时逆向一个游戏要来回换 Ghidra、IDA、Cheat Engine、Frida 等很多工具，这个项目把它们收到一个口子后面，让 Claude、Codex、Cursor 一次接上就能像逆向团队一样干活。它自己带 100 多个原生工具，能解析 PE、ELF、Mach-O、DEX、WASM 等格式，还带 4200 多个 skill 的资料库，覆盖反作弊、注入、Hook、UE / Unity / Source 引擎等。项目自己定位是安全研究、作弊检测、防御工程、游戏保存和逆向教育，只限自己拥有或已获授权的程序，不往游戏里写代码、不自动帮你玩游戏。

**收藏 14（2026-11-03 说明批 2）· gede-cahya/cheat-engine-mcp**（4 star，2026-07-04 创建，MIT）

https://github.com/gede-cahya/cheat-engine-mcp

把内存扫描和改数值这套操作做成能让 AI 助手直接调用的 MCP 服务器，用 Rust 写，Linux 上基于 scanmem，Windows 上走 Win32 API。一共 78 个工具，包括内存扫描、读内存、带确认的写内存和冻结数值、Unity IL2CPP 类和方法搜索、作弊表保存等。适合在自己拥有、单机、离线的游戏里学习内存是怎么存数值的，或者做已获授权的逆向研究。星数很小，项目还很早期，用之前要自己多验证。

**收藏 18（2026-11-07，用户选“收整个仓库”）· gmh5225/awesome-game-security**（3,702 star、17,763 次提交，2026-11-07 仓库页核实，2022-04-04 创建，MIT）

https://github.com/gmh5225/awesome-game-security

一份很大的游戏安全资料索引，本身不是一个能直接跑的工具，而是把几千个相关的 GitHub 项目按主题分好类、列成清单，欢迎别人提 PR 补充。里面有游戏引擎、数学、渲染器、3D 图形、DirectX / OpenGL / Vulkan、作弊、反作弊、模拟器这些分类，根目录还有 .claude/skills，README 里有“Skills for AI Agents”一节，里面就包括 graphics-api-hooking 这个 skill。适合想先看一张“地图”、再按主题挑资料的人。只限自有、单机、离线或已获授权的场景。

**收藏 20（用户单发链接，2026-11-08）· HUAYANG2010/il2cpp_dumper**（6 star，2026-11-08 仓库页核实，2026-11-07 创建，未见许可证，5 次提交，1 个 release）

https://github.com/HUAYANG2010/il2cpp_dumper

免 Magisk / Zygisk 模块的 Unity il2cpp 动态 dump 工具，改自 Perfare/Zygisk-Il2CppDumper。root 下运行一个可执行文件，输游戏包名或 PID，它就用 ptrace 把一个 payload .so 注入到正在跑的游戏进程里，等 il2cpp 就绪后遍历类、字段、方法，导出 dump.cs，再自动拷到 /sdcard，加 -a 还能顺带导出 libil2cpp.so 和 global-metadata.dat。适合在自己拥有、单机、离线或已获授权的 Unity 游戏上学 il2cpp 结构、做逆向学习的人。注意要 root，不用刷模块，但 32 位和 64 位的注入器、payload 必须配对，游戏有反调试时可能注不进去；星数只有 6，非常早期，用之前自己多验证。

**收藏 23（逆向 skill 按星重排 2026-11-25 第 12）· ShrugYu/game-client-to-server-reverse**（98 star，2026-11-25 晚 GitHub API 核实，2026-09-22 创建）

https://github.com/ShrugYu/game-client-to-server-reverse

游戏客户端到服务器的逆向方向：看客户端和服务器之间怎么通信、怎么校验。只做已获授权的研究。

**收藏 24（逆向 skill 按星重排 2026-11-25 第 22）· NewenergyEric/game-reverse-analyst**（1 star，2026-11-25 晚 GitHub API 核实，2026-10-10 创建）

https://github.com/NewenergyEric/game-reverse-analyst

游戏逆向分析方向的 skill，星数很小，比较冷门，用之前先读 SKILL.md 再决定。

**收藏 25（根据收藏猜你喜欢 2026-11-30 第 2）· Fragrant-miles/mobile-reverse-skill**（1 star，2026-11-30 仓库页核实，2026-08-02 创建，Apache-2.0）

https://github.com/Fragrant-miles/mobile-reverse-skill

一个 Claude Code skill，安卓逆向从包名到“已验证重建目标 API”全流程：jadx + apktool 解包、找接口、ecapture（eBPF）抓 TLS 真实流量、stackplz 追踪 native、IDA 看 .so、认加密算法、重建签名再回放验证；每一步结论都记在 honesty ledger 里，没证据不许往上认。只做自己拥有或已获授权的安卓 App 逆向。

**收藏 27（根据收藏猜你喜欢 2026-11-30 继续批 3）· ih8w1nd/ih8sn1ff**（星数未实时核实，2026-10-19 创建）

https://github.com/ih8w1nd/ih8sn1ff

面向 agent 的逆向工具箱，带原生 MCP 服务器和配套 CLI：跑起来 → 内存 dump → 重建 PE → 修剪 → 反编译，整条链都能脚本化；还懂 Delphi 程序的 RTTI。只做自己拥有或已获授权的 Windows 二进制逆向。

**收藏 28（根据收藏猜你喜欢 2026-11-30 继续批 4）· ndhn27/re-toolkit**（星数未实时核实，2026-11-04 创建）

https://github.com/ndhn27/re-toolkit

只读 Frida 工具，看 Unity + IL2CPP 应用是怎么加载配置表的：hook 目标自己的解包和查表函数，把记录导成 JSON；能 dump、重定位、验证、diff。只读配置数据，别拿去针对某个具体 App 做工具。

**收藏 29（根据收藏猜你喜欢 2026-11-30 继续批 5）· ndhn27/il2cpp-re**（星数未实时核实）

https://github.com/ndhn27/il2cpp-re

Frida 工具，从运行中的 Unity / IL2CPP 应用（iOS）里 dump 一份干净（去混淆后）的 global-metadata 头，给 Il2CppDumper 之类工具分析用。只用在自己有权分析的应用上。

**收藏 31（根据收藏猜你喜欢 2026-11-30 继续批 3 第 3）· DigiForensics/DFTK-skill**（星数未实时核实）

https://github.com/DigiForensics/DFTK-skill

取证向的 APK 逆向 skill：jadx 反编译、apktool 解包 / smali / Manifest 检查、Frida 动态 hook、native .so 分流；只读优先，先算 SHA-256、在副本上分析。只做自己拥有或已获授权的应用。

**收藏 32（根据收藏猜你喜欢 2026-11-30 继续批 4 第 1）· MyNameIsGMLi/opencode**（星数未实时核实）

https://github.com/MyNameIsGMLi/opencode

opencode 配置仓库里的 Unity 逆向全流程 skill：APK / IPA / XAPK 解包 → Il2CppDumper 提元数据 → AI 重建 C# 代码 → Roslyn 编译验证。只做自己拥有或已获授权的 Unity 游戏。

**收藏 33（根据收藏猜你喜欢 2026-11-30 继续批 4 第 2）· rotteng749-lgtm/panxcz-reversal-reversing**（星数未实时核实，2026-10-17 创建）

https://github.com/rotteng749-lgtm/panxcz-reversal-reversing

OpenCode skill，专做游戏客户端和引擎运行时的通用逆向：静态二进制分流、il2cpp / Unity 元数据、已 root 安卓设备上的 live 进程探测、自愈偏移表。只做自己拥有或已获授权的游戏。

**收藏 34（根据收藏猜你喜欢 2026-11-30 继续批 4 第 4）· 1llu50ry/Decompile**（星数未实时核实，2026-10-05 创建）

https://github.com/1llu50ry/Decompile

一个 MCP 接 60+ 逆向 / 调试后端：Ghidra、IDA、Binary Ninja、radare2 等，自动挑可用的反编译器；还带 230+ MCP 工具、6000+ skill。只做自己拥有或已获授权的目标。

**收藏 35（根据收藏猜你喜欢 2026-11-30 继续批 6 第 2）· dagoSte/reverseai**（星数未实时核实，2026-10-20 创建）

https://github.com/dagoSte/reverseai

静态逆向引擎：不运行目标文件，Ghidra、JADX、LIEF、YARA-X 等重工具全锁在离线容器里跑，每条结论都标明出自文件哪一字节、哪个工具、验没验证过。只分析自己拥有或已获授权的文件。

**收藏 36（根据收藏猜你喜欢 2026-11-30 继续批 6 第 3）· Shiyou-Qi/QNX-Agent**（星数未实时核实，2026-10-12 创建）

https://github.com/Shiyou-Qi/QNX-Agent

给 DeepSeek Harness 用的逆向 agent 工具包：4 个可选预设（二进制、安卓 APK、固件 / UEFI、团队协作），本地 MCP 服务器 + 15 个 Python 工具。只做自己拥有或已获授权的目标。

**收藏 37（根据收藏猜你喜欢 2026-12-01 第 4）· monkeywave/frida-mobile-mcp**（星数未实时核实，2026-03-30 创建）

https://github.com/monkeywave/frida-mobile-mcp

给 AI 用的手机 Frida MCP 服务器：通过 Frida 17 动态插桩安卓和 iOS 应用，71 个工具，探索 App、hook 方法、跟调用、抓 TLS 明文。只分析自己拥有或已获授权的 App。

**收藏 38（根据收藏猜你喜欢 2026-12-01 继续批 3 第 1）· laaielichter/Reverseport**（星数未实时核实，2026-10-12 创建，MIT）

https://github.com/laaielichter/Reverseport

给 AI 用的逆向 + 移植工具箱：MCP 服务器 + CLI + Claude Code 插件，读 Godot .pck、Unity IL2CPP、.NET、原生程序，比对版本、每个结论留证据，还能跨引擎移植并做一致性检查。只用自己拥有或已获授权的游戏 / 程序。

**收藏 39（用户单发链接，2026-12-01）· fuqiuluo/amice**（Rust，349 star，2026-12-01 API 核实，2025-08-02 创建，Apache-2.0）

https://github.com/fuqiuluo/amice

张雨鑫（fuqiuluo）的 Rust 版 LLVM 混淆框架：给 Android、C/C++、Rust 程序做代码混淆和指令级虚拟化（VMP），把关键代码翻译成自定义虚拟机字节码执行，支持 LLVM 11–23。适合想给自己的程序加一层防逆向保护、又不想用商业加固的人。作者 11 月 25 日突发心脏骤停后一直在 ICU，项目目前由社区关注中。

**收藏 40（根据收藏猜你喜欢 2026-12-02 第 2）· vmoranv/jshookmcp**（TypeScript，2,140 star，2026-12-02 API 核实，2026-02-21 创建，AGPL-3.0）

https://github.com/vmoranv/jshookmcp

给 AI agent 用的逆向工作台 MCP 服务器：一个服务器里塞了 735 个工具、覆盖 36 个方向——勾页面、抓网络包、给混淆过的 JS 包脱壳、反汇编 WASM、给进程插桩，都能走这一个口子。agent 按要干的事现查现调，不用把几百个工具定义全塞进上下文。只分析自己拥有或已获授权的目标。

**收藏 41（根据收藏猜你喜欢 2026-12-02 继续批 2 第 1）· ljagiello/ctf-skills**（Python，3,828 star，2026-12-02 API 核实，2026-02-01 创建，MIT）

https://github.com/ljagiello/ctf-skills

一套给 AI agent 用的 CTF 解题 skill，覆盖 web 渗透、二进制 pwn、密码学、逆向工程、取证、OSINT，好几个方向，一条命令就能装：npx skills add ljagiello/ctf-skills。它还自带一个装工具的脚本 install_ctf_tools.sh，比赛前跑一遍就把 Python、apt、brew、Go、Ruby 那几套常用工具一次性装好，还能先 --dry-run 预览、--verify 检查缺了什么。适合平时打 CTF、或者想让 agent 按正规套路自己拆题的人，逆向只是其中一块，pwn、密码、取证这几条线也能顺手补上。注意：只用在 CTF 比赛和靶场环境里，别拿去碰没授权的真网站。

**收藏 42（根据收藏猜你喜欢 2026-12-02 继续批 2 第 2）· alexgaoth/awesome-reverse-engineered**（Python，1,634 star，2026-12-02 API 核实，2026-10-11 创建，MIT）

https://github.com/alexgaoth/awesome-reverse-engineered

一个索引站 + skill：收了 17,641 个开源工具，这些工具之所以存在，都是因为有人先把某个闭源应用、API、设备、协议、文件格式、游戏或者 AI 产品逆向了一遍，再照着重做出来的。口号就是“别重复逆向两次”——想找某个东西有没有人已经逆向过、现成的开源平替在哪，直接上它的搜索站查，或者一条命令 npx skills add alexgaoth/awesome-reverse-engineered 挂给 agent，让 agent 自己去翻。每天夜间自动刷新收录。适合平时总在找“这个闭源东西有没有开源实现”的人，收藏里的 rea、craft-anything 都是干这行的，这个是反过来用的“别人已经逆向好的成果目录”。注意：它本身是个索引清单，不是工具；数据是 MIT + CC0。

---

## 二、AI 编程助手（6 个）

**收藏 1（原项目 8）· deepseek-ai/dsh-superagent-prototype**（TypeScript，11k–11.7k star，2026-11-01 单日 +6,097）

https://github.com/deepseek-ai/dsh-superagent-prototype

DeepSeek 的一个实验性 Agent 原型，专门盯着一个 GitHub 仓库。它会监听仓库和消息，你在对话里问它问题，它就自己开一个会话去干活，干完回到原来的对话里回答你，通常还会顺手提一个 PR。适合想试试“仓库管家”这种更主动的 Agent 形态的开发者。

**收藏 6（第二批 1）· milind-soni/OpenMausBot**（TypeScript，7,932 star，2026-10-30，至 11,176 star，2026-11-02，2026-08-11 创建）

https://github.com/milind-soni/OpenMausBot

开源的 Grok Bot 替代品，聊天 App 里养一队 AI 机器人，每个机器人就是本地跑的 Claude / Codex / Grok，带自己的人格、模型、电脑和应用，聊天记录、密钥都留在你自己机器上。适合已经付费在用 Claude、Codex，又想同时养好几个长期 Agent、像同事一样分工干活的人。

**收藏 15（2026-11-04 每日批 1）· storytold/craft-anything**（Rust，8,301 star，2026-11-04，2026-10-31 创建，11 月 3 日单日 +4,178）

https://github.com/storytold/craft-anything

帮你先搞懂任何一个软件是怎么工作的，再自己动手做一个。思路和 storytold 那套从零复刻的软件很像：不是直接抄代码，而是把软件的行为、结构讲清楚，让你能照着做自己的版本。适合喜欢研究软件、想从“会用”进到“会做”的人。

**收藏 17（2026-11-06 AI skill 批 11）· AlmogBaku/debug-skill**（星数未在查到的资料里给出可靠数字）

https://github.com/AlmogBaku/debug-skill

给 AI 一个真正的调试器。平时 AI 调 bug 只能靠读代码、猜，现在这个 skill 让它能像人一样下断点、一步步走、看变量、看调用栈。适合经常要 AI 帮你调那种“看着代码没问题、一跑就崩”的 bug 的人。有了它，AI 不用再瞎猜，能直接看到程序跑到哪一步出的问题。

**收藏 22（2026-11-16 每日批 5）· AI4XE/Parallax**（Python，50 star，2026-11-16 08:14–08:15 API 搜索快照核实，2026-11-15 创建，MIT）

https://github.com/AI4XE/Parallax

给 AI 编程助手加的一层“放手开发”插件，支持 Claude Code、DeepSeek Harness、VS Code Copilot：你不用把需求想得很清楚，随口说想要什么、回答几个选择题，剩下的就交给一个智能体小队——先做计划、再独立审查、换一个干净会话执行、独立验收、最后按范围提交，中间不用你盯着。适合天天用 AI 写代码、想把“随口一说”变成“交活走人”的人。注意：有中文文档；默认是单人 solo 模式。

**收藏 43（根据收藏猜你喜欢 2026-12-02 继续批 3 第 1）· sandbox-quantum/switch**（Python，5,022 star，2026-12-02 API 核实，2026-07-16 创建，许可证未显示）

https://github.com/sandbox-quantum/switch

一个开源的多 agent 编排平台：把 Claude Code、Codex、Gemini、Cursor、GitHub Copilot 或者你自己的 agent，直接变成 Slack、Teams、Discord、Telegram、Mattermost 群聊里的“AI 队友”，在群里就能指派任务、它干完回来汇报，还能接 GitHub、Jira、Notion、Linear、Google Workspace 这些工具，MCP 也能挂上去。自己搭服务器就能跑，也有云端版在做。适合想让好几个 agent 在团队群聊里并行干活、互相配合的人。注意：许可证字段在 GitHub API 里没显示，用之前自己看一眼仓库里的 LICENSE。

---

## 三、手机操控（3 个）

**收藏 2（原项目 11）· wangzan101/Mika**（Kotlin，3.7k star，2026-11-02，24 小时 +1,135）

https://github.com/wangzan101/Mika

Android 手机上的 AI 助手，能帮你自动完成手机上的任务，还带无障碍功能。适合想在安卓手机上试试 AI 自动操作、帮你点来点去干活的人。

**收藏 26（根据收藏猜你喜欢 2026-11-30 第 3）· hridaya423/phonedriver**（450 star，2026-11-30 仓库页核实，2026-11-08 创建，AGPL-3.0）

https://github.com/hridaya423/phonedriver

MCP 服务器 + CLI，让 Claude Code、Codex、Cursor 直接看屏、点按自己的安卓 / iPhone：屏幕以编号列表返回，点按只回“变了什么”，付钱前先停下来问你；跑过的操作能存成步骤文件，CI 里无模型重放。只用自己的手机和账号。

**收藏 30（根据收藏猜你喜欢 2026-11-30 继续批 2 第 5）· DIYgod/pinky**（星数未实时核实，2026-11-06 创建）

https://github.com/DIYgod/pinky

让 AI 用你的 iPhone 或安卓手机、你在中间把关：macOS / Windows / Linux 都能用，任何 MCP agent 都能接，手机上也能直接装 Pinky 自己跑任务；审批由网关强制执行，付钱、发消息默认先问你。只用自己的手机。

---

## 四、开发工具（2 个）

**收藏 16（2026-11-06 每日批 6）· govijr/terminal-mac**（Swift，1,953 star，2026-11-06 仓库页核实，2026-11-03 创建，MIT）

https://github.com/govijr/terminal-mac

给 AI 编程助手准备的一个“隔离的 Mac”：用苹果自带的虚拟化技术，在你的 Mac 里再跑一个真正的 macOS 虚拟机，然后把虚拟机的画面直接嵌进你的终端里看，Ghostty、Kitty、iTerm2 都能用。好处是 AI 在虚拟机里折腾，有自己的应用、文件和账号，不会动到你主系统里登录着的东西，相对安全。还自带 MCP 服务器和 skill，Claude Code、Cursor、Codex 都能接。适合想让 AI 放手干活、又怕它乱动你本机文件和账号的 Mac 用户。注意现在还是早期版本，发布的是未经过苹果公证的自签名版本。

**收藏 21（2026-11-09 每日批 5）· rit3zh/expo-glass-custom-menu**（Kotlin，64 star，2026-11-08 API 核实，README 已读，2026-11-08 创建，MIT）

https://github.com/rit3zh/expo-glass-custom-menu

在安卓上复刻 iOS Liquid Glass（液态玻璃）菜单效果的 Expo 原生模块：一个 Menu 组件，触发器加内容区，支持图标、分隔线、红色删除项，玻璃质感要安卓 13 以上才完整。适合用 Expo 开发安卓 App、想给菜单加上 iOS 26 那种玻璃质感的人。注意：要开发构建，Expo Go 里跑不了。

---

## 五、日常工具（3 个）

**收藏 3（原项目 12）· pengchujin/aerial-tv**（Kotlin，8.6k star，2026-11-02；到 2026-11-03 约 9k star）

https://github.com/pengchujin/aerial-tv

给国产电视的一块干净桌面：参照 Apple TV 的 tvOS 设计做的开源 Android TV 桌面，没有广告、没有推荐流，桌面上只有你的应用、壁纸和航拍屏保。它主要针对小米、TCL、创维、索尼这些国产电视和电视盒子、投影仪，支持 Android TV 5.0 以上，开机能自动接管成默认桌面，还带 114 个 Apple TV 航拍视频做 4K / 杜比视界屏保。安装不用 root，开 ADB 调试从电脑装就行，还能随时恢复原厂桌面。要注意两点：它不支持 LG webOS、三星 Tizen、华为鸿蒙，而且电视固件里自带的开机广告是去不掉的。适合家里有国产电视、受够了原厂广告桌面的人。

**收藏 5（原项目 25）· hmjz100/LinkSwift**（JavaScript，37k star，2026-11-02）

https://github.com/hmjz100/LinkSwift

一个用户脚本，专门从 9 个国内网盘里把真实下载链接抠出来，百度、阿里云、夸克、123 云盘这些都在里面，抠出来直接交给你的下载器。适合经常要从网盘下东西、又被各种跳转和限速搞得很烦的人。

**收藏 19（2026-11-07 每日批 6）· AtomIllusionistDwell/watson-username-footprint-finder**（TypeScript，410 star，2026-11-07 仓库页核实，2026-11-05 创建，MIT，当前版本 1.8.0）

https://github.com/AtomIllusionistDwell/watson-username-footprint-finder

免费 Windows 桌面人员搜索工具：输一个昵称、邮箱、电话或网址，就在 3,100 多个公开页面（社交网络、论坛、游戏平台、开发者网站）里查，约 30 秒出一份报告，分清“同一人”和“同名”，能导出 PDF、看关联图谱。README 强调免费、无账号、无订阅，并提醒合法负责任地使用。适合想查一个公开昵称在哪些平台出现过、是不是同一个人的人。
