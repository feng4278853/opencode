# mycode-v2 版本更新流程（opencode v2 专用）

本文档说明如何在官方 opencode **v2**（`packages/cli` 2.0.x 架构）发布新版本时，把 mycode-v2 的私有化改动同步过去。
**创建于 2026-09-22，基于 v2.0.12 首次私有化改造的实战全过程**，所有坑都踩过并写进了对应章节。
v1（1.18.x 架构）的升级流程在 `../../opencode/docs/superpowers/update-procedure.md`，两份文档不通用。

## 背景

| 项 | 值 |
|---|---|
| 仓库 | `F:\Git\my-open-code\opencode-v2`，分支 `my-opencode-v2` |
| remote | `origin` = feng4278853/opencode（fork）、`upstream` = anomalyco/opencode |
| 基线 | **v2.7.0**（上游 tag `v2.7.0`，commit `0bca64a0`，于 2026-12-30 完成第十二次 rebase 升级，692 个上游提交；此前 2026-12-22 到 v2.6.7、2026-12-19 到 v2.6.3、2026-12-14 到 v2.5.1、2026-12-07 到 v2.4.5、2026-12-02 到 v2.4.3、2026-11-24 到 v2.4.1、2026-11-18 到 v2.3.2、2026-11-16 到 v2.3.0、2026-11-02 到 v2.2.5、2026-10-30 到 v2.2.2、2026-10-25 到 v2.0.26） |
| 私有化提交（35 个，见 `git log --oneline v2.7.0..HEAD`；私有化改动文件 61 个） | ① 主体改造（改名/云摘除/更新禁用）② 构建验证+wrapper ③ sparkline+弹窗移植 ④⑤⑥ TUI 品牌化+渲染修复+wordmark ⑦⑧ 升级文档+pre-push 裁剪 ⑨⑩⑪ PWA/图标/标题品牌化（⑩ 标题与 ⑨ 的大部分文件已随上游删除旧网页版而丢弃，⑨ 仅剩一个落在改名目录里的 art-512.png）⑫ bun.exe gitignore ⑬⑭ 文档基点×2 ⑮ experimental.todo 文档 ⑯ check-greys 裁剪 ⑰ Windows symlink 修复及其后续两条（⑳⑳'）——上游已在 v2.6.3 重构中删除 packages/app/src/custom-elements.d.ts，这三条提交全部变空丢弃 ⑱ 删除上游新增的依赖已删插件的测试×2 ⑲ 取消注册内置的 OpenCode 和 Report 技能 ㉑㉒㉓ 升级文档基点×2 + logo 导入修正。注：升级流程中若某私有化提交在目标版本上变空会被自动 drop（内容已在 delta 中核验，无损失） |
| runtime | **bun 1.4.4**（v2.3.2 packageManager 锁定 bun@1.4.4；typecheck 用 `bun check --no-script -b`，勿降级） |

## ⚠️ 官方 v2 的版本渠道（2026-10-11 查证，升级前先复核）

**上游 v2 的开发主线是专门的 `v2` 分支（`refs/heads/v2`），不是 `dev`！** `dev` 分支仍承载 v1（1.18.x/1.19.x），GitHub Releases 页面发布的也全是 v1 版本号——**不要**用 v1 的 release/tag 渠道判断 v2 的更新。

| 渠道 | 现状（查证时点） | 用途 |
|---|---|---|
| `upstream` 的 **`v2` 分支** | `4617210822`（2026-10-01+） | **升级目标首选**：最新最全 |
| npm `@opencode-ai/cli` 的 `beta` tag | `0.0.0-beta-19271`（2026-09-07） | 发布滞后于分支（分支 10 月初已到 v2.0.21，beta tag 停在 9/7），只作参考 |
| GitHub Releases | 全是 v1 版本号 | **与 v2 无关，忽略** |

基线之后官方 v2 的增量（截至 2026-10-11，约 10 天）：**发布 v2.0.21**；ACP 协议重构（Zed 集成，不用 Zed 无感）；插件 API 扩展（父会话创建、compaction/会话删除暴露）；provider 错误分类完善（**含 Z.ai 错误分类，与 GLM 同源相关**）；MCP 错误自描述；models.dev 快照刷新。无破坏性变更。

## v2 与 v1 的结构差异（升级时最容易踩的认知坑）

1. **包 scope 是 `@opencode/*`**（29 个包，非 v1 的 `@opencode-ai/*`）——内部标识，**有意保留不改**
2. **XDG 根/遥测在 `packages/util/src/`**（不是 v1 的 `core/src/global.ts`）：`global.ts:12` `const app`、`observability.ts:27` client、`logging.ts` 日志名
3. **OTLP 默认关闭**（需 `OTEL_EXPORTER_OTLP_ENDPOINT` 才启用）——v2 无 posthog/sentry
4. **share 功能已死**；云端登录收缩为单个插件 `packages/core/src/plugin/provider/opencode.ts`（已删除 + `provider.ts` 与 `plugin/internal.ts` 的注册/guarded 引用同步摘除）
5. **配置文件**：全局 `~/.config/mycode/cli.json`（不是 tui.json；v1 的 tui.json 会被自动迁移）；项目级 `mycode.json(c)`（`core/src/config/discovery.ts:11`）
6. **DB 文件名**：`packages/cli/src/database-path.ts`（`mycode.db` / `mycode-<channel>.db`）
7. **模型目录**：`core/src/models-dev.ts:282` 默认源——上游用 `models.opencode.ai`，**已改回 `models.dev`**，升级后必须复查此行
8. **事件名变了**：`session.error` → `session.execution.failed`；`question.asked` → `form.created`（fields 用 `title` 不是 question）；`permission.asked` 不变但字段是 `action`+`resources`（不是 v1 的 permission/patterns）

## 硬约束（与 v1 相同）

1. 私有化改动 100% 保留（见下方 marker 清单）
2. 运行时网络白名单：仅模型端点（bigmodel）+ 插件源（npm/GitHub）+ localhost + models.dev（模型目录）。**opencode 官方域（opencode.ai 全部子域、opncd.ai）交互必须为 0**

## 升级流程（9 步）

### Step 1：备份

```powershell
git tag backup-v2-$(Get-Date -Format "yyyyMMdd"); git push origin backup-v2-$(Get-Date -Format "yyyyMMdd")
```

### Step 2：拉取上游 v2 分支

```powershell
# 网络不通先开 dev-sidecar（系统代理 127.0.0.1:31181）
# 只拉 v2 分支（dev 是 v1，tags 是 v1 release，都与我们无关）。
# 大仓库 fetch 易中断（early EOF / invalid index-pack / 代理 500），多试几次或换网络。
git fetch upstream v2
# 备用：先 ls-remote 拿分支头 hash，确认网络可达
git ls-remote upstream refs/heads/v2
```

**升级目标 = upstream `v2` 分支顶端**（`upstream/v2`）。不追 dev（那是 v1），不看 GitHub Releases（那是 v1）。npm beta tag 发布滞后于分支，仅供参考。

### Step 3：差距评估

```powershell
git log --oneline 098aa7fd6e..upstream/v2
git rev-list --count 098aa7fd6e..upstream/v2   # 新提交数
# 高危文件（私有化触碰过、上游也常改的）：
git diff --stat 098aa7fd6e..upstream/v2 -- packages/util/src/global.ts packages/core/src/config/discovery.ts packages/cli/src/database-path.ts packages/core/src/plugin/provider.ts packages/core/src/plugin/internal.ts packages/core/src/models-dev.ts packages/cli/src/services/updater.ts packages/core/src/app.ts packages/tui/src/attention.ts packages/tui/src/feature-plugins/system/notifications.ts packages/tui/src/feature-plugins/sidebar/context.tsx packages/cli/script/build.ts packages/cli/src/commands/commands.ts
# 上游新增 opencode 官方域（网络审计输入）：
git diff 098aa7fd6e..upstream/v2 | Select-String "^\+.*(opencode\.ai|opncd\.ai)"
# 版本号变化（确认新版本号，写进基点记录）
git show upstream/v2:packages/cli/package.json | Select-String '"version"'
```

### Step 4：rebase 或重放

私有化提交少（9 个）且集中，两种方式任选：

- **rebase**：`git rebase --onto upstream/v2 098aa7fd6e my-opencode-v2`（注意 rebase 中 ours=上游、theirs=自己）
- **重放**：新建分支到 `upstream/v2`，按下面 marker 清单逐项重做（v2 改动点集中，重放约 1-2 小时）

冲突处理原则：
- `global.ts` / `app.ts` / `database-path.ts` / `discovery.ts`：保留 mycode 字样，合入上游新逻辑
- `provider.ts` / `internal.ts`：保留 OpencodePlugin 的删除（上游大概率仍在演进这个插件）
- `updater.ts`：保留 `release()` 的短路失败 + `if (true)` 前置守卫写法（**不要**改成提前 return——Effect 的类型收窄会炸出 2 个下游 never 错误）
- `attention.ts` / `notifications.ts` / `context.tsx`：保留我方版本，上游新事件/新面板手工合并
- `models-dev.ts`：保留 `models.dev` 默认源

### Step 5：安装依赖 ⚠️ 本次升级最大坑，按此顺序操作

```powershell
# 0. 清理残留 bun 进程（互抢文件锁会互卡）
Get-Process bun -ErrorAction SilentlyContinue | Where-Object Id -ne <其他用途的PID> | Stop-Process -Force

# 1. 必须带 --frozen-lockfile！普通 install 会陷入解析死循环（CPU 空转数小时无输出）
bun install --ignore-scripts --frozen-lockfile
```

- 上游 tag 自带配套 `bun.lock`，frozen 直接照抄安装，**跳过解析泥潭**
- 若上游 lockfile 与 bunfig 冲突：bunfig.toml 的 `minimumReleaseAge` 已注释掉（# 私有化：禁用），保持注释状态
- **npmmirror 镜像有坏包**（`@kobalte/core` tarball 404/损坏）。卡住时的解法：
  ```powershell
  # 临时全局切官方源（装完可切回）
  bun config set registry https://registry.npmjs.org
  ```
- **装完必查空壳包**：frozen 安装会留空目录（本次 541 个！），typecheck 报 MODULE_NOT_FOUND 就是它：
  ```powershell
  # 删空壳后补装
  cmd /c "for /d /r %i in (*) do @if @%~zi==0 echo %i"   # 或用 git bash: find packages/*/node_modules node_modules -maxdepth 3 -type d -empty
  find packages/*/node_modules node_modules -maxdepth 3 -type d -empty -delete
  bun install --ignore-scripts   # 普通模式此时能秒过（lock 已满足，只补空壳）
  ```

### Step 6：typecheck

```powershell
cd packages\cli
bun run typecheck        # 基线：0 错误
```

新增错误的三个惯犯：
1. `updater.ts` 短路写法被破坏 → 恢复 `if (true)` 守卫 + `data.metadata!.package!` 断言（见 Step 4 冲突原则）
2. 摘除的 OpencodePlugin 有新引用 → 全库 grep `OpencodePlugin|provider/opencode` 清零
3. 空壳包 MODULE_NOT_FOUND → 回 Step 5 补装

### Step 7：重新审计上游增量（每次必做）

```powershell
# A. opencode 官方域新增点
git diff 9d531435b4..HEAD -- packages/core/src packages/cli/src packages/tui/src | Select-String "^\+.*opencode\.ai"
# B. 品牌残留（用户可见面）
git grep -inE "OpenCode|opencode\.(json|local|ai)" packages/cli/src packages/tui/src --include="*.tsx" --include="*.ts" | Select-String -NotMatch "@opencode/|OPENCODE_|opencode-ai|opencode\.(settings|status|update|debug|default|mode)|keybind"
# C. 新增回传路径：对照官方域清单逐个确认无运行时可达（被 stub/未注册不算可达）
```

上游 6 周增量里的已知模式：新 provider 插件（带 `opencode.ai` 文档链接，改链接或留着——仅文档字符串）、新 UI 文案（sed 替换）、新事件（notifications.ts 考虑要不要订阅）。

### Step 8：构建 + 冒烟

```powershell
cd packages\cli
# 1. 先关掉所有运行中的 mycode.exe（否则 dist 被占用 EPERM 删不掉）
Get-Process mycode -ErrorAction SilentlyContinue | Stop-Process -Force
# 2. 构建（--skip-web-ui 必带：Web UI 内嵌构建在 Windows 上因依赖空壳/体积问题不可靠，CLI-only 不需要它）
$env:OPENCODE_VERSION = "1.0.0"
bun run script/build.ts --single --skip-install --skip-web-ui
# 预期：退出码 0，输出里出现 building cli-windows-x64，产物 dist/cli-windows-x64/bin/mycode.exe（v2.4.5 实测约 236MB）
# v2.4.5 实测：输出只有 building cli-windows-x64，没有 Smoke test passed 这一行，以退出码 0 和产物存在为准。
# 构建第一步要从 GitHub 下载 ripgrep，经本机代理可能一直收不到数据（进程 CPU 不涨、日志停在开头的配置打印）。
# 届时用镜像站下载同名压缩包，核对 sha256 与 packages/core/src/ripgrep/release.ts 里锁定的值一致，
# 解压到 packages/cli/.cache/ripgrep/<版本>-<平台>/ripgrep-<版本>-<平台>/rg.exe（该目录已被 git 忽略），停掉卡住的构建后重新构建。
.\dist\cli-windows-x64\bin\mycode.exe --version      # mycode v1.0.0
.\dist\cli-windows-x64\bin\mycode.exe --help         # 首屏零 opencode 残留
```

### Step 9：运行时验证

```powershell
# 仓库根目录（mycode-v2.bat 已含全部保护：遥测禁用+模型禁拉+INIT_CWD+段错误重试+stderr捕获）
mycode-v2 run "reply with exactly: OK-UPGRADE"
# 预期：GLM 正常响应
```

**网络验证**（另开终端，运行期间采样）：
```powershell
netstat -ano | findstr "ESTABLISHED" | findstr <mycode.exe 的 PID>
# 预期：仅 open.bigmodel.cn 的 IP（可用 Resolve-DnsName open.bigmodel.cn 比对）
# 若出现 models.dev IP（104.26.x / 172.67.x）：说明没走 mycode-v2.bat（缺 OPENCODE_DISABLE_MODELS_FETCH=1）
```

## 私有化 marker 清单（升级后逐条核验）

```powershell
# 数据层
Select-String -Path "packages\util\src\global.ts" -Pattern 'const app = "mycode"'
Select-String -Path "packages\core\src\config\discovery.ts" -Pattern '"mycode.json", "mycode.jsonc"'
Select-String -Path "packages\cli\src\database-path.ts" -Pattern "mycode.db"
Select-String -Path "packages\util\src\observability\logging.ts" -Pattern "mycode.log"
# 云摘除
Test-Path "packages\core\src\plugin\provider\opencode.ts"          # 预期 False
Select-String -Path "packages\core\src\plugin\provider.ts" -Pattern "OpencodePlugin"  # 预期无匹配
Select-String -Path "packages\core\src\plugin\internal.ts" -Pattern "OpencodePlugin"  # 预期无匹配
Select-String -Path "packages\core\src\plugin\internal.ts" -Pattern 'import \{ SkillPlugin \}|^\s*SkillPlugin\.Plugin,?\s*$'  # 预期无匹配（内置 OpenCode/Report 技能不得注册；文件里有一行解释原因的注释，不含这两种写法）
# 模型目录 & 更新
Select-String -Path "packages\core\src\models-dev.ts" -Pattern "models\.dev"          # 预期有
Select-String -Path "packages\core\models-dev.ts" -Pattern "models\.opencode\.ai"      # 预期无
Select-String -Path "packages\cli\src\services\updater.ts" -Pattern "Updates are disabled in this build"  # 预期有
# 身份
Select-String -Path "packages\core\src\app.ts" -Pattern "mycode/`$\{app.channel\}"
Select-String -Path "packages\cli\script\build.ts" -Pattern 'const binary = "mycode"'
Select-String -Path "packages\cli\script\build.ts" -Pattern "OPENCODE_CLI_NAME: ""'mycode'"""
# TUI 品牌 & 自研
Select-String -Path "packages\tui\src\attention.ts" -Pattern "windowsToast"            # 预期有
Select-String -Path "packages\tui\src\attention.ts" -Pattern 'DEFAULT_TITLE = "mycode"'
Select-String -Path "packages\tui\src\feature-plugins\sidebar\context.tsx" -Pattern "sparkColor"  # sparkline
Select-String -Path "packages\tui\src\logo.ts" -Pattern "█▀▀█ █__█ █▀▀▀"              # MYC 像素字形
# 网络白名单最终确认
rtk git grep -nE "models\.opencode\.ai|https?://console\.opencode\.ai" -- packages/core/src packages/cli/src  # 预期无匹配（不带 https?:// 前缀会误中 console-access.ts 里的一行注释，那处只是改写旧凭证里的历史地址，没有凭证时不可达）
```

## 运行时配置（每台机器）

- `~/.config/mycode/cli.json`：`{ "attention": { "notifications": true, "sound": true, "volume": 0.4 } }`（弹窗+声音开关，v2 读 cli.json 不读 tui.json）
- `~/.config/mycode/mycode.jsonc`：provider/插件（v1/v2 共用，v2 自动兼容 v1 格式）；**agent 功能开关也在这里**——如待办列表：顶层加 `"experimental": { "todo": true }`（默认关；开启后 agent 有 `todowrite` 工具，TUI 侧栏显示待办面板）。注意 cli.json 是 TUI 偏好存储、不解析 experimental，写错文件开关不生效
- 入口：`mycode-v2.bat`（勿直接跑 exe——模型禁拉、段错误重试、stderr 捕获都在 wrapper 里）
- 点击弹窗聚焦依赖 `mycode://` 协议 + `~/.cache/mycode/notify/` 产物——首次弹窗自动生成/注册，无需配置
- **共享目录说明**：v1（源码模式，DB=`mycode-local.db`）与 v2（exe，DB=`mycode.db`）共用 `~/.config|local|cache/mycode` 但数据库天然错开；**不要**让两边交换运行模式（v2 别用源码跑、v1 别编译成 latest channel），否则 DB 迁移可能互相污染

## 2026-12-30 升级到 v2.7.0 的新增经验（第十二轮，692 提交）

1. **平稳的一轮**：34 个私有化提交全部保留、零丢弃；3 处冲突——云服务插件文件和它的测试文件上游又改，modify/delete 照旧 rm；另外就是 `theme.tsx`（见第 2 条）。61 个私有化文件清单完全一致，58 个逐字一致，2 个差异是两个已删文件上游加了内容，唯一非删除类的内容差异是 `theme.tsx`（按主题合并逻辑处理）。
2. **`theme.tsx` 合并要点（上游改成按实例建 store）**：上游把主题状态改成在每个 `ThemeProvider` 内部 `const [store, setStore] = createStore<State>({...})`，不再用模块级 store + `setStore(produce(...))`。解法是保留上游新结构，只把默认主题 `active: config.theme?.name || "mycode"`，删掉我们旧的模块级 store 残留块。**注意 `theme.tsx` 里的 `"opencode"` 字样不都是默认主题**：还有上游主题资产键名和 `"opencode2"` 别名映射（如 `name || "opencode"`、`name === "opencode2" ? ...`）。判断标准：与升级前 HEAD 里的残留位置对照，升级前就该保留的不要动。
3. **`updater.ts` 上游本轮改动自动合并且守卫保住**：上游改了安装方式检测（识别 `opencode-server` 二进制、多个 curl 路径），我们的改动在 `release()` 开头，位置不重叠，自动合并后守卫仍在（清单 19/19）。运行时网络验证也能佐证（opencode 域解析 0）。
4. **推理接口定义的新端点照旧判不可达**：上游在 `packages/ai/src/providers/opencode.ts` 增加/调整了推理端点写法（Meta Video、minimax、openrouter 经 opencode.ai 转发）。与第四、六轮一致：`opencode` 提供方的注册入口在被我们删除的云插件里，这些 baseURL 属于定义数据，选用该提供方才会连，正常配置下不可达。
5. **PowerShell 的 `Clear-DnsClientCache` 在本机可能崩（不必清缓存）**：本轮执行 `powershell -Command "Clear-DnsClientCache"` 时，PowerShell 在 `WTGetSignatureInfo`（签名校验）函数里抛 AccessViolation（退出码 139），导致后面的验证脚本根本没运行。排查 DNS 时**不需要清缓存**：直接对比运行前后 `Get-DnsClientCache` 中 opencode/opncd 的记录，同时采样 `Get-NetTCPConnection` 的全部外部连接（本次前后 DNS 均为 0，外部连接只有 bigmodel 两个 IP）。不要给含清缓存步骤的验证脚本加这条命令。

## 2026-12-22 升级到 v2.6.7 的新增经验（第十一轮，1487 提交，其中性能优化 794）

1. **大重构后的下一轮冲突面极小**：上一轮重构删掉了旧网页版后，本轮只有 6 个重叠文件，实际仅 **2 处冲突**、零提交丢弃。61 个私有化文件清单完全一致，60 个逐字一致（唯一不同的 `package.json` 是上游 lint 新增了 `packages/ai` 提供方校验，保留校验、继续去 check-greys）。另外 `updater.ts` 本轮上游未动，更新禁用守卫自动保留。
2. **两处冲突的具体解法**：`internal.ts` 导入区——上游新增的 `ClaudeWebSearch` 导入紧挨被我们删掉的 `OpencodePlugin` 导入，合并结果是只保留 `ClaudeWebSearch` 一行。`package.json` lint——上游 lint 新增 `bun run --cwd packages/ai script/providers.ts --check`，合并保留两个提供方校验（ai + core），只去掉 `bun script/check-greys.ts`。
3. **下载线路再次轮换**：ghproxy.icu 镜像站 `ls-remote` 失败（退出码 128）；dev-sidecar 代理工作正常，批量方式约 30 个/秒，9798 个对象 8 分钟下完零失败。经验固化：**先测 dev-sidecar 代理直连（最快），不通时退到用户提供的镜像前缀 `gh.qfmc0721.cc.cd` 直连（约 9 个/秒）**；`fetch-batch` 脚本里的 `-c remote.upstream.url=...` 和 `-c http.proxy=` 两个参数就是切换开关。推送备份标签也要带 `LINT_BASE=<旧基线>`（带保护强推同理用新基线）。
4. **模型运行时验证直接用 `--model` 指定 GLM，最省事**：默认模型可能指向未运行的 UMS 网关，改用 `mycode run --model "GLM-Plan/GLM-5.3-Flash" "..."`（包在 `mycode-v2.bat` 里调用）后 11 秒返回 `OK-UPGRADE`。清 DNS 缓存后采样连接，外部连接仅 `open.bigmodel.cn` 的 IP。运行时残留后台服务进程属正常行为，不是泄漏。
5. **定时进度播报的稳妥做法**：下载在后台跑（输出到 progress.log 和 .done 分块文件），用每分钟一次的定时任务读这些文件播报（用户要求多少间隔就设多少），**下载完成由主任务直接删除定时任务**（比等它自停更干净，避免多播报一次）。前台的 `sleep` 超过 25 秒会被工具拦截，不要在前台等待。

## 2026-12-19 升级到 v2.6.3 的新增经验（第十轮，6062 提交跨 minor，规模最大的一轮）

1. **大版本重构：上游删掉了 SolidJS 网页版和 Electron 图标目录**（提交 29e0256eb0"clean up Electron/SolidJS packages, wire Rune Web"）。我方 10 个品牌化文件（网页入口、PWA 清单、favicon、桌面 dev 图标）被上游删除，相关私有化提交按"跟随上游删除"处理：网页标题提交变空丢弃；PWA/图标提交只剩一个落在上游改名目录（packages/desktop/apps/desktop/assets/icon-dev/）里的 art-512.png（终端版不使用，暂保留）；custom-elements.d.ts 被上游整个删除，⑰⑳ 系的三条私有化提交全部变空丢弃。私有化改动文件从 71 个减为 61 个，提交从 35 个减为 31 个（+2 条本轮新增）。后续轮次遇到"改动的文件在上游已不存在"，一律 rm 跟随上游。
2. **中间版本核查沿用第九轮的 GitHub API 父提交法**：v2.6.0、v2.6.1 的父提交都在 v2.6.3 历史里；v2.6.2 没有发布标签。规律确认：官方每个版本的 release 提交都挂在主干外，本地 git 碰它们的完整历史会触发巨量 lazy fetch。
3. **本批下载走了新线路**：dev-sidecar 在监听但拒绝转发（对 CONNECT 瞬间拒绝），改用用户提供的镜像前缀 `gh.qfmc0721.cc.cd` 直连（不走本机代理），`-c http.proxy= -c remote.upstream.url=https://gh.qfmc0721.cc.cd/https://github.com/anomalyco/opencode`，约 9 个/秒（慢于 dev-sidecar 最好的 25-33 个/秒，但稳定零失败）。**镜像前缀直连可作为 dev-sidecar 不可用时的常规备选**。线路优先级实测记录：dev-sidecar 转发 > 镜像直连 > 直连 github.com（本轮直连也能通，HTTP 200 但 10 秒才建连，未采用）。
4. **lint 链上游又重组了**：v2.6.3 的 lint = `oxlint && ast-grep dialog-size && bun script/check-greys.ts && bun run --cwd packages/core script/provider-packages.ts --check`（去掉了 gui-plugins sgconfig 和 sdk-docs）。我方裁剪 = 上游新链去掉 check-greys 一段。provider-packages 校验是上游新增的，保留并通过。
5. **bun check 现在把未使用的导入当错误（TS6133）**：logo.tsx 冲突合并时保留了 `type JSX` 导入，但合并后的函数体不再有返回类型标注，全量检查才报出来。教训：**导入区冲突合并后，对照函数体实际用到的符号逐个清点**，多余导入直接删；本轮已作为小提交修正（fix(tui): drop unused JSX import）。
6. **检查中断失败的两类判别（再次验证）**：`data-app#typecheck` 退出码 116 且**零输出** = EDR 偶发注入崩溃，单独重跑立即通过；`tui#typecheck` 退出码 1 且**带文件行号的 TS 错误** = 真问题。先看有无诊断输出再决定重跑还是修代码。上游的 oxlint 警告从 402 条降到 68 条（上游自己清理了），完整检查任务数从 40 涨到 35→35（data/merman/latex 等新包纳入，总数按上游为准）。
7. **运行时验证再次被环境挡住，后用 GLM 闭环**：默认模型这次解析到 UMS 网关的 DeepSeek（`http://127.0.0.1:8787/v1`），ECONNREFUSED（本地网关未运行，重试 11 次放弃，wrapper stderr.log 有记录）。后经用户指定改用 `--model "GLM-Plan/GLM-5.3-Flash"` 验证成功：两次运行均返回 `OK-UPGRADE`（4 秒/3 秒），其中一次在 DNS 缓存清空后进行，全程仅解析和连接 open.bigmodel.cn，opencode/opncd 域名解析 0 条。经验：**默认模型可能是 UMS 网关的 DeepSeek，网关没开时验证会卡在连接拒绝；验证前先看 `mycode models` 里有哪些可用提供方，用 `--model` 显式指定确定可用的那个**。模型列表是本地目录，列出动作本身不联网。

## 2026-12-14 升级到 v2.5.1 的新增经验（第九轮，389 提交跨 minor）

1. **中间版本 tag（v2.4.6、v2.5.0）的发布提交不在主干上，碰到它的历史会触发巨量 lazy fetch**：官方的 `release: vX.Y.Z` 提交挂在主干某个提交旁边（父提交在主干上，发布提交本身不在 v2.5.1 的历史里）。任何 `rev-list`/`diff` 碰到 v2.4.6/v2.5.0 自身的历史，git 都会自动去拉它们独占的约 23 万个提交和目录记录，实测约 30 KB/s，半小时以上且对升级无用。判断"升到最新版会不会漏掉中间版本的修复"，不走本地 git：用 GitHub API 查发布提交的父提交（`/repos/<owner>/<repo>/commits/<sha>` 取 `parents`），再确认父提交在目标 tag 的历史里（本地 `git rev-list <tag>` 后 grep 父提交 hash）。本轮实测 v2.5.0 和 v2.4.6 的父提交都在 v2.5.1 历史里，直接升 v2.5.1 无遗漏。另外 12-08 已发现 v2.4.4 同样是线外发布提交——这是官方的固定发布模式，每轮都会遇到。
2. **本轮 5 处冲突的解法**：`models-dev.ts`——上游把 `Cache` 定义改成多行并移出冲突区，我方旧的单行 `Cache` 行直接丢弃，冲突区只保留 `const defaultSource = "https://models.dev"`；`notifications.ts`——上游在免打扰名单新增 `provider.go-access`，取上游新列表 + 我方 `⚠️` 前缀文案；`app.tsx`——上游在 PluginProvider 外新包一层 MediaProvider，取上游结构 + 我方 `App` 的 `pair` 参数（username: "mycode"）；两个已删测试（provider-opencode / provider-opencode-artifacts）上游又改，modify/delete 一律重删。`provider.ts`、`internal.ts`、`git.ts` 本轮全部自动合并。
3. **"采用上游 custom-elements.d.ts"那条提交不是空提交，rebase 后仍然需要**：私有化第 ① 个提交在重放时会把该文件恢复成"只有 reference 指令、没有 `export {}`"的旧写法，⑳ 号提交随后把它补齐到与上游一致。两步是配对的，逐个提交重放时都保留。核对该文件升级后与上游零 diff。
4. **`internal.ts` 的 `guarded` 集合**：上游 v2.5.1 把它写成 `new Set([OpencodePlugin.id, ConfigPolicyPlugin.Plugin.id])`，我方删除 OpencodePlugin 后自动合并为 `new Set([ConfigPolicyPlugin.Plugin.id])`，无需手工处理。
5. **依赖与检查**：本轮 bun.lock 仅 95 行增量，`bun install --frozen-lockfile` 6 秒完成；完整检查的任务数从 37 涨到 40（上游新增 3 个包的 typecheck），402 条警告全部在上游文件。ripgrep 版本未变（16.0.0），构建缓存继续有效，构建 22 秒。
6. **运行时验证被模型账户余额挡住（与升级无关）**：`mycode-v2.bat run` 的请求正常到达模型服务并收到 `Insufficient Balance`（带 request_id，wrapper 的 stderr.log 有记录），agent 无回复。网络证据齐备：运行期间对外连接仅 open.bigmodel.cn 与 UMS 网关出口（腾讯云段 119.96.x，用户确认为本地 UMS 配置的出口，不用考虑），本机内部连接若干；系统 DNS 缓存中 opencode/opncd 相关解析为 0；无残留进程。下次升级前先确认模型账户有余额，否则第九步的"GLM 实际调用成功"无法闭环。

## 2026-12-07 升级到 v2.4.5 的新增经验（第八轮，436 提交）

1. **缺失对象改用"一次请求带一批对象"的方式下载，速度约为上一轮的 7 倍**：把缺失对象编号每 32 个放进一次请求，同时开 16 路并行，实测每秒 25–33 个（5318 个对象不到 4 分钟下完，git 复核剩余缺失数为 0）。上一轮逐个下载、32 路并行只有每秒 3.6 个；把并行数提高到 64 或 96 反而更慢（每秒 1.1 和 1.0 个）。原因是每下载一个对象，git 要连续启动多个进程，本机安全软件会拖慢每次进程启动，并行越多争抢越严重；批量方式把进程启动次数减少到原来的三十二分之一。做法：先列出缺失清单（`git rev-list --objects --missing=print <旧基线>..<新tag> | grep '^?' | cut -c2-`，每行一个编号），再执行：
   ```bash
   # 缺失清单每 32 个编号送进一次请求，16 路并行；关闭自动整理（不关闭时，本轮每批下载要等约 2 分钟）
   tr '\n' '\0' < missing.txt | xargs -0 -P 16 -n 32 bash -c 'printf "%s\n" "$@" | git -c gc.auto=0 -c maintenance.auto=false -c fetch.negotiationAlgorithm=noop fetch upstream --no-tags --no-write-fetch-head --recurse-submodules=no --filter=blob:none --stdin' _
   ```
   如果不带这两个关闭参数、直接让 git 自动批量下载，日志里会出现 "Auto packing the repository"，数据包数量在 9、37、7 之间反复变化，每批要等约 2 分钟，推测是每次下载结束都触发了重新打包；关闭后速度恢复正常。下载完成后仓库里会留下近千个小数据包，执行一次 `git gc`（本轮实测 15–23 秒）把它们合并。
2. **线路每轮都要实测，不要沿用上一轮的结论**：本轮官方地址（经本机代理 127.0.0.1:31181）比镜像站 ghproxy.icu 快一倍（逐个下载每秒 3.6 个对 1.8 个），与第四轮的结论相反。另外，按需下载固定使用 `upstream` 这个远端名称，`-c promisor.remote=mxw` 不起作用；要走镜像站，在命令里加 `-c remote.upstream.url=<镜像地址>` 临时改写，只对这一条命令生效。
3. **统计命令必须带 `--missing=print`**：`git rev-list --objects <范围>` 不带这个参数时，git 会自动开始按需批量下载，并且每批下载后触发仓库整理，表现像卡死。要确认某个版本的代码树是否完整，用 `git rev-list --objects --missing=print --max-count=1 <tag>`，结果为 0 表示检出这个版本不会触发下载。比较文件清单的 `git diff --name-only` 要加 `--no-renames`，否则改名检测会逐个读取文件内容。
4. **实际冲突比预估少**：上游改动与私有化改动重叠 16 个文件，真正冲突的只有 2 个提交、5 个文件。`provider.ts` 的冲突是相邻行冲突：上游在原来 OpenRouterPlugin 导入的位置放了 OpencodePlugin 的导入，而上游已经在别处按字母序放了一份 OpenRouterPlugin 导入，所以整段删除冲突块即可。处理完冲突后，用脚本逐文件比较升级前后的私有化改动内容（忽略行号）：72 个文件里 69 个完全一致，其余 3 个（`bunfig.toml`、云服务插件文件及其测试）的差异都有明确原因。这个比对步骤建议每轮保留。
5. **`custom-elements.d.ts` 不再冲突**：上游在提交 c02e6ecc1a（2026-11-27，"fix a batch of Windows tooling and test harness issues"）里自己把这个符号链接改成了普通文件，内容是 reference 指令加一行 `export {}`。我们的私有化版本现在只比上游少一行 `export {}`，这条私有化改动已经没有存在的必要。经用户确认，这条私有化改动已在 2026-12-07 删除（提交 44dfb2b4db），该文件改为与上游完全一致，私有化改动文件从 72 个减为 71 个。
6. **内置技能会指向官方服务器（更正第三轮的判断）**：`packages/core/src/plugin/skill.ts` 无条件注册两个内置技能。"OpenCode" 技能的说明是"凡关于 OpenCode 自身的问题都用它"，内容要求 agent 在回答之前先访问 `https://opencode.ai/docs/`；"Report" 技能的内容是先读官网文档，再用 `gh` 命令在上游公开仓库 anomalyco/opencode 里查找并发布问题，同时附带版本、系统、插件列表和日志目录。这两条路径从第一版私有化起就存在，不是本轮新增的。核对技能类引用时要看它是否被 `skill.ts` 这类代码注册，不能只看到它是文档就判定不可达。处理：经用户确认，在 `internal.ts` 里去掉了 `SkillPlugin` 的导入和注册，并在原位置留了一行注释说明原因（提交 c842a200b2）；`skill.ts` 模块、技能文档和它的测试文件都保持不动，这样上游以后修改技能文档时不会产生冲突。验证办法有两个：一是在新构建的 exe 里搜索技能描述和路径文字，结果应为 0 处（取消注册前的 exe 里 Report 技能描述有 2 处）；二是实际运行，让 agent 报告当前可用的技能，结果里不应有 OpenCode 和 Report。
7. **官方域名引用的前后对比方法**：分别在旧 tag 和新 tag 上执行 `git grep -n -F "opencode.ai" <tag> -- <运行时目录>`，去掉行号后比较两个集合。本轮运行时目录下的引用从 89 处变为 91 处，差异全部来自上游调整写法（第三方平台的归因请求头合并进了 `attribution.ts`，推理接口定义文件重新排版），没有新增联网路径。上游还删除了推送中转地址（`push/list.ts` 里的 `notify.dev.opencode.ai` 和一个 workers.dev 地址）。另外把运行时目录里出现的全部主机名做成两个集合对比，本轮只新增了 Google AI 套餐的 OAuth 地址（不配置这个提供方就不会访问）和 standardschema.dev 文档链接。
8. **代码规范检查的警告**：本轮 `bun run check` 结果是 403 条警告、0 条错误，403 条全部在上游自己的文件里（网页界面、浏览器插件等目录），没有一条在私有化改动的文件里。判断时以汇总行为准（`Found N warnings and M errors`），不要只凭输出里出现 `error` 字样下结论。
9. **推送前多了一项 `lint:changed` 检查，必须指定基准点才能通过**：上游在 v2.4.5 给推送前钩子（`.husky/pre-push`）加了一步 `bun run lint:changed --committed`，它对"本分支改动过的界面类源码文件"运行代码规范检查，警告也算问题。脚本（`script/lint-changed.ts`）默认用本地保存的 `upstream/dev` 和当前分支求共同祖先作为基准，而本仓库不同步 `upstream/dev`，共同祖先停在 2026-08-23，结果上游这几百个文件里的原有警告全被算成本分支的问题（本轮报 374 个问题、79 个文件），推送被拦下。处理办法是用脚本自带的 `LINT_BASE` 环境变量把基准指定为当前基线 tag，检查照常运行，只检查我们相对基线改动过的文件：
   ```bash
   LINT_BASE=v2.4.5 git push --force-with-lease=my-opencode-v2:<远端旧提交> origin my-opencode-v2
   ```
   本轮以 v2.4.5 为基准时，私有化改动在界面类目录里没有任何 TypeScript 源码文件，检查直接通过。不要用 `--no-verify` 跳过钩子。

## 2026-12-02 升级到 v2.4.3 的新增经验（第七轮，391 提交跨 minor）

1. **model-resolver.ts 新增 isOpencodeHost()**：判断 baseURL 是否 opencode.ai 域以决定 gzip 压缩策略——**纯字符串判断，不发起请求**；用户 provider 指向其他域时返回 false 零影响。判定要点：新代码含官方域名 ≠ 回传路径，看它是否产生网络出口。
2. **symlink 文件的 distinct types 冲突**：我方 100644 vs 上游 120000 会让 git 双写文件（`xxx~HEAD` 副本）。解法：`git rm xxx~HEAD && git add xxx` 保留我方 reference 指令版；**mode 会回落 120000**（Windows add 沿用 index 旧 mode），收尾后再跑一次 rm --cached + add 修正为 100644（第六轮的方法）。
3. **中断的 rebase 会留下大批 untracked 残影**（上游树新文件）：下一轮 rebase 报 could not detach HEAD。清理：`git clean -fd -e .zcode`（排除 zcode 工作目录）。
4. **每轮验证提醒**：run 的 --model 参数在 run 子命令后（`mycode run --model provider/model "..."`）；ECONNRESET 为线路抖动，重试即成功，与升级无关。

## 2026-11-24 升级到 v2.4.1 的新增经验（第六轮，354 提交跨 minor）

1. **主题体系改名冲突**：上游把 opencode2.json 改名为 opencode-classic.json，并新增 available() 作为 themeSources signal 的别名（两套 API 并存等价）。合并原则：上游新主题资产保留 + 我方 mycode.json 保持 `import opencode` 导出名（下游引用零改动）+ 默认主题值改为 mycode。注意去重冲突两侧的同名 import。
2. **models-dev.ts 大改（+275 行）**：上游重构模型目录解码。defaultSource 行重新定位后植入，结构变了但 `const defaultSource = "https://models.dev"` 形态不变，marker 直接命中。
3. **网络验证方法论修正**：GLM Flash 非流式请求仅 1-2 秒，netstat/Get-NetTCPConnection 的 ESTABLISHED 采样大概率错过短连接窗口。**权威证据改用 DNS 缓存**（Get-DnsClientCache 查 opencode/opncd 解析为零——任何公网请求必先解析域名，TTL 数分钟），连接采样降级为辅助手段。
4. **上游 run 的 --model flag 位置**：v2.4.1 中 `--model` 是 run 子命令参数（`mycode run --model "provider/model" "..."`），放全局位置会报 Unrecognized flag。

## 2026-11-18 升级到 v2.3.2 的新增经验（第五轮，193 提交小版本）

流程基本零波折：并行预拉 2539 对象 ~12 分钟收敛 → rebase 仅 5 处冲突（opencode.ts 惯例重删、package.json 取上游新版+lint 合并上游新规则）→ marker 21/21 → 上游新增官方域为 0。新坑两个：**上游 symlink 文件在 Windows 上**（checkout 成纯文本，typecheck TS1128——修复为等价  指令）；**上游会新增依赖已删插件的测试文件**（artifacts/watches 两个，遇 modify/delete 一律重删）。经验固化：**小版本升级直接复用第四轮的并行预拉方法论即可，无需新手段**；lint 冲突的合并原则 = 上游新增规则保留 + 我方的裁剪（check-greys）保持。

## 2026-11-16 升级到 v2.3.0 的新增经验（第四轮，890 提交大版本）

1. **弱网/镜像受限时的对象补齐方法论（本次核心突破）**：partial clone 的 lazy fetch 在弱网下"用到谁拉谁"且每轮断线前功尽弃。有效打法：① `git rev-list --objects --missing=print <基线>..<目标>` 列出缺失全集；② **`xargs -P 32 -I {}` 并行 `git cat-file` 逐对象触发 lazy fetch**（每对象几 KB，延迟是唯一瓶颈，并行摊平后 ~9 个/秒，8866 个约 40 分钟收敛）；③ 镜像测速看**小文件延迟**而非带宽（curl 单发 package.json 计时，<1s 为优）。本轮实测：ghproxy.icu 延迟 0.81s 最优（gh.acmsz 22s/带宽 745KB/s 适合大流，eogh.719831 慢，down.mxw.xx.kg 一般）。备选镜像轮换配置在 `remote.mxw.url`，运行中切换即刻生效。
2. **v2.3.0 是 890 提交大版本但冲突面温和**：1594 个改动文件里砸中私有化 delta（68 文件）的仅 7 个。教训：**评估冲突面用"上游改动 ∩ 私有化文件"，不要被总提交数吓住**；也不要因为 minor 版本号而跳过中间 tag（v2.2.7 含 v2.3.0 的 79% 变更，跳过它直上 v2.3.0 冲突面几乎相同）。
3. **updater.ts 上游接口演进**：`latest(method?)` 加参、新增 `managed()` 方法、`release()` 依旧直连 `opencode.ai/update/api`。冲突解法不变：取上游整版 → release() 开头注入 env 守卫（`MYCODE_DISABLE_UPDATE`，保留注释说明防类型折叠）。本次 typecheck 一次过。
4. **bun 拦截的 postinstall 复核**：`bun install --ignore-scripts` 会拦 `@ibm/plex`（ibmtelemetry，**拦得对**）、`@ast-grep/cli`（二进制已随包分发，lint 不受影响，无需 trust）、`@parcel/watcher`/`sharp`（CLI-only 构建不需要）。`bun pm untrusted` 逐个确认后保持拦截。
5. **第三方启动的 Toast 弹窗**：上游 TUI 新增 `toast` 通知能力（`opentui-notifications`），与本方 windowsToast 并存不冲突。

## 2026-11-02 升级到 v2.2.5 的新增经验（第三轮）

1. **上游新增 usage-limits/console-access（新的官方域消费方）**：v2.2.5 引入 `core/src/usage-limits.ts` + `console-access.ts`（`defaultServer = "https://opencode.ai/console"`，查 Console 工作区用量），TUI 侧栏/dialog-model 都接了。**判定不可达，无需摘除**：`UsageLimits.get` 先查 `integrations.connection.active("opencode")`，无 opencode 云凭证直接 `return undefined`；而凭证的**唯一来源**（云登录方法注册）在 `plugin/provider/opencode.ts`——该文件私有化时已删。后续升级遇到"新消费方 + 老凭证源"模式，用同一招判定：**追凭证链是否断供**，而不是删新消费方。
2. **上游新增官方域均为字符串字面量**：`"$schema": "https://opencode.ai/config.json"`（JSON Schema `$id` 标识符）、theme tool 文档链接、`plugin/skill/opencode.md` 文档——无运行时可达路径，保留即可。
   **更正（2026-12-07）**：上面关于 `plugin/skill/opencode.md` 的判断有误。`plugin/skill.ts` 把这份文档注册成了内置技能，agent 在回答 OpenCode 用法或配置问题时会按它的要求访问 opencode.ai，属于可触发的路径。详见第八轮经验第 6 条。
3. **`.zcode/` 工作目录会混入 git**：zcode 桌面把 plan 文件写进仓库 `.zcode/plans/`，曾意外被 staged 进 rebase 提交。已在 .gitignore 加 `/.zcode/`；rebase 时若 status 出现 `A .zcode/...` 先 `git restore --staged`。
4. **EDR 运行期网络挂起（偶发）**：wrapper 启动 run 后卡在模型请求发出（stderr 停在 `> build · glm-x`），进程**无任何 ESTABLISHED 连接**且 CPU 空转，十几分钟不超时。前台裸跑 exe 立即成功。判定：启动期段错误的姊妹形态（hook 挂住网络调用而非崩溃），裸跑复现正常即可放行，无需回滚升级。
5. **bun.lock 冲突处理照旧**：两处冲突均 `git checkout --ours bun.lock`（rebase 中 ours=上游）取 v2.2.5 版，rebase 完成后它自然与上游零 diff，`bun install --frozen-lockfile` 一次通过（88 包，无空壳目录）。
6. **内部插件数组迁移**：上游把 `DynamicProviderPlugin` 从 `plugin/provider.ts` 数组挪到 `internal.ts` 的 `post` 数组，并在 `internal.ts` 引入 `Artifact`/`ArtifactTools`/`ClaudeAgentPlugin`。冲突解法：**上游新插件全保留，只删 OpencodePlugin 的 import**（使用处早已删净，不会产生未使用 import）。

## 2026-10-30 升级到 v2.2.2 的新增经验（第二轮升级踩的坑）

1. **升级目标必须用 tag，不能用分支引用**：代理会缓存 `ls-remote` 的分支响应——本次拿到的是 10 月 1 日的旧 `v2` 分支头，误以为"官方没更新"，而实际官方已到 v2.2.2。**正确做法**：`git ls-remote --tags upstream | grep "refs/tags/v2\."` 取最新 tag，再用 tag 对象做 hash 校验（`git rev-parse v2.2.2` 必须等于官方 ls-remote 的值）。
2. **必须先升级 bun 到 1.4.4**：v2.2.2 的 typecheck 改用 `bun check --no-script -b`（bun 内置 TS 检查器），bun 1.4.2 没有该命令。升级：`cd D:
pm-toolsun && npm install bun@latest`，再把 bun.exe 复制到两个仓库根目录（v1/v2 各一份）。
3. **`bun.exe` 绝不能进 git**：110MB 超过 GitHub 100MB 硬限制，会被 pre-receive 拒绝（`GH001: Large files detected`）。v2 仓库的 .gitignore 原本没有这条，补 `/bun.exe`。若已误提交，用 `git filter-branch -f --index-filter "git rm --cached --ignore-unmatch bun.exe" <commit>^..HEAD` 从历史里抹掉（注意：仅从最新提交移除索引不够，历史里的 blob 仍会被推送并被拒）。
4. **install 前先恢复上游三件套**：rebase 后 bun.lock/package.json/bunfig.toml 可能是新旧拼接产物，`--frozen-lockfile` 会报 "lockfile had changes, but lockfile is frozen"。做法：`git checkout v2.2.2 -- bun.lock package.json bunfig.toml`，再重放私有化修改（package.json 的 check 裁剪、bunfig 的 minimumReleaseAge 注释），然后 `bun install --ignore-scripts --frozen-lockfile`。
5. **rebase 冲突处理要点（v2.2.2 的 API 变化）**：
   - `updater.ts`：`release()` 短路用**环境变量守卫**（`process.env.MYCODE_DISABLE_UPDATE !== "0"`）而不是 `if (true)`——后者会让 TS 把成功分支折叠成 never，下游十几处类型报错。先 `git checkout v2.2.2 -- <file>` 取上游整版，再打 env 守卫补丁。
   - `dialog-update.tsx`：上游整体重写成 DialogLayout 结构，取上游版再替换 "Updating OpenCode" 等文案。
   - `theme/index.ts`：上游新增了第二个主题 `opencode2.json`，与我们的 `mycode.json` 并存保留两个导入。
   - `theme.tsx`：`available()` 改名 `themeSources()`，`loadTheme` 多了 `newDesigns()` 参数，合并时用上游新结构 + our 键名。
   - `app.tsx` / `runtime.lifecycle.ts`：`setTerminalTitle(renderer, ...)` 改成了带 renderer 参数的新签名，用上游签名 + our 文案。
   - `presentation.ts`：上游新增 updatedVersion 行与 Session 行，取上游结构 + our 文案。
   - `models-dev.ts`：取上游新结构后把 `defaultSource` 改回 `https://models.dev`。
   - `notifications.ts`：上游新增了配额类错误（provider.free-limit / go-limit）不弹窗的抑制逻辑，与我们的 ⚠️ 前缀合并保留。

## 已知遗留（下次升级顺带检查）

1. 子命令 handler 内约 47 行 "OpenCode" 次级文案（`--help` 首屏已干净，子命令 help 仍有）
2. `mini/theme.ts` 的 `getOpenCodeTheme` 等内部函数名（不显示，低优先）
3. 上游若恢复 share 功能或新增云端功能，需按 v1 模式重新摘除
4. Web UI 内嵌（`--skip-web-ui` 跳过的部分）从未在私有化分支验证过；要启用需先修 dagre-d3-es 空壳依赖并做独立网络审计
5. 桌面端（Electron）：**明确不支持**——EDR 白名单不含其进程名，品牌/更新器/网络均未审计

## 回滚

```powershell
git reset --hard backup-v2-<日期>
git push --force-with-lease origin my-opencode-v2
```

## 文档索引

- `../../opencode/docs/superpowers/update-procedure.md` —— v1 升级流程（ Bun 升级解决 EDR 竞态崩溃的经验在那里）
- `../../opencode/docs/superpowers/deployment-guide.md` —— v1 部署指南
- `../../opencode/docs/superpowers/upgrade-v1.18.21.md` —— v1 存量升级指南
