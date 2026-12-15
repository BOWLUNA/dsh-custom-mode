# 当前兼容性检查

[English](CURRENT_COMPATIBILITY.md) | 中文

<a id="234-validation"></a>
<a id="当前源码兼容性"></a>

## 2.3.4 兼容性

本分支保留法语界面，并在 host 与 peer 范围中加入 DSH `0.3.0-rc.2`。在 Windows / Node `26.13.1` 上，注册套件对本地夹具通过 20 个套件 / 1334 项检查、零失败。浏览器闸门与 Electon 渲染检查另行记录；真实模型回复与 GPU 执行尚未验证。官方方案校验器未在此 Windows 宿主上运行，因为所需的 no-follow/nonblocking 原语不可用。

下方记录的 `2.3.3` 验证证据仍然只描述那个包。

<a id="233-validation"></a>

## 2.3.3 兼容性

本分支基于 `2.3.2`，保留法语界面，并把 DSH `0.3.0-rc.1` 加入声明的宿主范围。`2.3.3` 同时包含 [PR 26](https://github.com/BOWLUNA/dsh-custom-mode/pull/26) 与 [PR 27](https://github.com/BOWLUNA/dsh-custom-mode/pull/27) 的宿主兼容改动。

在 Windows 上以 DSH `0.3.0-rc.1` 实测时，注册套件对已安装宿主通过 20 个套件 / 1333 项检查、零失败；打包后的插件也完成安装并启动了 Web 配置。该启动结果只证明注册与启动，不是渲染页面的检查。本版本未运行浏览器闸门。Electron、真实模型回复与 GPU 执行仍未单独验证。

下文记录的 `2.3.2` 验证证据仍描述那个包。

<a id="232-validation"></a>

## 2.3.2 兼容性与分发

2026-11-30，npm 的 `latest` 和 `next` 均指向 DSH `0.2.2-rc.5`，`alpha` 指向 `0.2.3-alpha.3`。CI 在 Node 24 上覆盖这两个精确版本，并保留旧宿主回归。[DSH 0.2.2-rc.5](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.2-rc.5) · [DSH 0.2.3-alpha.3](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.3-alpha.3)

当前宿主的出厂组成声明了改名后的 Office 和 PTC 模块时，插件使用新模块名挂载和显示已有助手，保留助手的开关设置，加载时保持磁盘上的组成文件原样。保存助手或应用组成修复时写入当前出厂行名。

版本 `2.3.2` 包含 [PR 26](https://github.com/BOWLUNA/dsh-custom-mode/pull/26) 的宿主兼容性更新。[精确宿主实测记录](MEASUREMENTS.zh.md#current-hosts-20261130)列出了相应的测试源码和归档。

这些实测覆盖 Web profile。Electron、真实模型响应和 GPU 执行需分别验证。

版本 `2.3.2` 已在 npm 和 GitHub Releases 发布。标签 `v2.3.2`、npm 精确版本与 `latest` 的 `gitHead` 均指向 `d0b4a128daa3d87bcddb70533daca275793f2b01`。13 项兼容性与浏览器任务及发布任务均成功。[npm](https://www.npmjs.com/package/dsh-custom-mode/v/2.3.2) · [GitHub Releases](https://github.com/BOWLUNA/dsh-custom-mode/releases/tag/v2.3.2) · [发布工作流](https://github.com/BOWLUNA/dsh-custom-mode/actions/runs/46472896805)

在 Linux 和 Node `24.22.3` 上，两个目标宿主均通过 20 个套件的 1327 项检查和 28 项完整运行检查。两边的浏览器草稿流程均通过 49 项断言。

两个渠道的公开插件下载均返回 HTTP 200，归档与本地实测包逐字节一致。插件包的 32 个文件和 GitHub 预设包的五个预设文件均与标签吻合。预设 manifest 与标签对应的模板吻合，下载的校验文件验证了两个归档。

| 下载资产 | 字节数 | SHA256 |
| --- | --- | --- |
| npm / GitHub `dsh-custom-mode-2.3.2.tgz` | 185455 | `2e88d8718df0e2c4fda80ddbbd0efee08edeea9721fb9ca6d7cec4f0dfcc187d` |
| GitHub `dsh-custom-mode.dshpreset` | 16672 | `dfe5842b2ed4835554f75f79527329766b29b603a7ff6afe6c213acb0ebc2a3a` |
| GitHub `SHA256SUMS` | 184 | `28f51424dd011b4124847e3079406fb9c3c9a99c368d174808aa4751c89adcfc` |

<a id="231-validation"></a>

## 2.3.1 发布与验收

版本`2.3.1`已在[GitHub Release](https://github.com/BOWLUNA/dsh-custom-mode/releases/tag/v2.3.1)与[npm](https://www.npmjs.com/package/dsh-custom-mode/v/2.3.1)可用；GitHub Release发布时间为2026-11-04 20:47:01 UTC。标签`v2.3.1`及npm exact/latest的`gitHead`均指向`78a72481dbb7a9af344ae455f6933d8d395cbcdb`。[PR 23](https://github.com/BOWLUNA/dsh-custom-mode/pull/23)在`6abaad98743026cd5f40d77c7c038c549256e4b6`上全部15项必需检查通过（[test 10/10](https://github.com/BOWLUNA/dsh-custom-mode/actions/runs/41905432683)、[browser/native 5/5](https://github.com/BOWLUNA/dsh-custom-mode/actions/runs/41905432847)），合并/标签树相同；[发布工作流](https://github.com/BOWLUNA/dsh-custom-mode/actions/runs/41906432486)随后16项全过，包括10兼容、5浏览器/原生及发布。

公开读回31/0（`PUBLIC-DISTRIBUTION-02.json`）：npm exact/latest均为`2.3.1`，gitHead/SRI/SHA1相符，npm与GitHub插件归档逐字节相同。实际下载资产的独立检查111/0：npm全部32项输入吻合最终标签，预设ZIP六项内容吻合最终标签manifest与五个源码文件。

| 公开资产 | 字节数 | SHA256 |
| --- | --- | --- |
| npm / GitHub `dsh-custom-mode-2.3.1.tgz` | 184539 | `b5945b4462fca82e8da97856a357afc666c20eccc3bcc1b87c914f021b2a3a24` |
| GitHub `dsh-custom-mode.dshpreset` | 16672 | `dc982f92fc2bbb102e269539353714cca5d8d5b166ebd6cceab557a395bde294` |
| GitHub `SHA256SUMS` | 184 | `f1b56bc025f82a49354373610352763339261b017b22aa7319f7d4cf1f25bbc7` |

公开预设ZIP与16881字节的Windows构建ZIP并非整包同字节：六项解压载荷、manifest和时间戳一致，DEFLATE压缩长度解释全部209字节差异，另有平台`create_system`及派生偏移不同。校验以上实际公开散列；首次预期归档不符保留于`PUBLIC-DISTRIBUTION-01.json`，源码/内容诊断与未放宽公开校验器的第二次成功读回分别留证。发布散列文件是实际184字节LF资产，不是此前Windows CRLF预期。

运行文件与已验证源码`d93bb765a5f422743d881655a997937af708f740`相同，下方本地证据仍绑定其`2.3.0`元数据/归档；新`2.3.1`打包与远端发布检查由上方单独验证。下方保留历史`2.3.0`发布记录。

2026-11-04公开宿主通道为`latest=0.2.1-rc.5`、`next=0.2.2-rc.1`、`alpha=0.2.2-alpha.3`。源码CI矩阵以这些精确宿主为目标，保留`0.1.7-rc.2`与`0.2.0-rc.2`回归；编辑工作流配置不等于已完成远端CI。

### 已验证运行快照d93bb76

| 本地检查 | 已完成结果 | 边界 |
| --- | --- | --- |
| 已登记套件，Windows / Node `24.21.0` | 20个套件 / 1315项检查 / 零失败 | 已验证`d93bb76`/元数据`2.3.0`，fixture不能替代浏览器验收 |
| 真实提示词注册表/工作目录组件合约 | 三个当前精确宿主分别通过 | 会话/文件系统投影为合成，未运行完整agent loop、模型或GPU |
| 原生禁用表达式合约 | 三个当前宿主及`0.1.7-rc.2`、`0.2.0-rc.2`分别70/0 | 实际宿主YAML/Loader/注册/激活/inventory对比，不等于页面渲染检查 |
| 打包安装/单元/文档/启动门禁 | 三个当前精确宿主分别8/8，均含20个套件/1315项检查 | 新隔离运行`verified-rc1-01`、`verified-latest-01`、`verified-alpha-01` |
| 已验证基线包的原生管理器API | `0.2.2-rc.1`、`0.2.2-alpha.3`分别24/0 | observer驱动严格官方API检查；Plugins UI和同文档前端HMR另计 |
| 设置页渲染/选择器/市场 | 三个当前宿主分别74/0，选择器与原生市场操作通过 | 隔离Chrome中的真实打包插件，不声称Electron或模型验收 |
| 草稿与新建浏览器流程 | 三个当前宿主分别49/0，各有8张截图 | DOM组合输入/keyCode-229事件及可信普通Enter，不是操作系统输入法实测 |
| 完整生命周期与observer清理 | 三个当前宿主分别28/0，浏览器模式`full` | API、五基础模式、重启、移除/重装、数据保留与删除，任务运行均成功退出 |

已验证基线包（元数据`2.3.0`）SHA256为`28046e7728613d7ed7654cab6b08d5590a31516c50252b96f050cd0ec3967fa9`。三个兼容归档及`verified-native-rc1-01`/`verified-native-alpha-01`的输入归档逐字节一致；32项打包文件均吻合`d93bb76`源码快照（`package-source-comparison.json`）。三个基线运行报告、三份草稿报告与两个基线原生报告均绑定该`2.3.0`包身份；已发布`2.3.1`的版本/README字节不同，已按上方记录与最终标签单独对比。

后期视觉QA发现YAML引用的context条件可能误报，并错误关闭默认插件管理工具。修复后的源码解码YAML引用，将已知条件保留给原生Loader，对不支持的context条件真正关闭，并按请求隔离编辑器不可变布尔能力快照。编译diff比较解码后的源，不因YAML引用方式不同制造用户开关覆盖。五个精确宿主70/0合约日志为`final-disabled-contract-rc1.log`及`final-disabled-contract-<other-exact-host>.log`，最终单元日志为`predicate-integration-unit.log`。

持久化用例包括历史写失败、元数据/模式/开关过期保存、精确保存版本及持有草稿时经校验的修复/排序。真实Bash卸载脚本以合成CLI和临时文件检查（30/0）；POSIX换行文件名执行探针在本机Windows跳过，保留在Linux CI。复现命令及边界见[MEASUREMENTS.zh.md §38](MEASUREMENTS.zh.md#38-未发布审阅修复2026-11-04)。证据在包外`DSH-FIX-20261104-01`保留。

基线渲染运行沿用`verified-rc1-01`、`verified-latest-01`、`verified-alpha-01`目录，各`runtime-report.json`有28项通过、未跳过浏览器；各`drafts-report.json`有49项通过和八张截图，覆盖中英文、宿主真实明暗主题及1440/480像素宽度。流程包含新建聚焦/Enter、两向脏草稿替换、明确复制已保存配置且保留原稿、设置导航重挂、真实刷新/关闭的beforeunload取消，以及放弃草稿后的干净刷新。组合输入事件属于合成DOM输入，不等于操作系统输入法实测。

主审视觉QA逐张查看RC1八图及其他宿主各两图，条件表达式误报已经消失。经鉴权的独立observer核对原生inventory与UI一致：RC1/alpha的`profileContext=true`使出厂管理器条件启用，latest保留字面`disabled:true`出厂态（`enabled=false`）。480像素下，较旧latest宿主保留原生侧栏与约432像素对话框，较新RC1采用更宽原生布局；检查的控件没有横向溢出或遮挡。

基线原生API运行`verified-native-rc1-01`与`verified-native-alpha-01`各24/0，脚本成功退出。真实公开`2.2.6`迁移报告`applied`且观察到的用户文件保留，实际重启宿主后运行候选且保存通过。受控修复旧版`2.2.7`fixture中，目标tar真实503产生`failed`/`restore: applied`，磁盘和运行恢复旧版本、用户文件散列不变且不重启可保存；健康更新后再通过宿主HMR应用并保存。无HMR fixture报告`restart-required`，核对磁盘新/运行旧，实际重启进程后版本/数据/保存均通过。该降版fixture不是公开`2.2.6`，不把Windows终止声称为优雅关闭。

非作者审计了有限最终原生报告及修订源码，没有独立重跑宿主。这是observer API测试，不是Plugins UI点击或严格同文档前端HMR证明；Electron、真实模型/GPU及本机实际执行POSIX换行文件名探针不在这些本地运行范围；发布CI在上方单独记录。

### 前一诊断检查点

较早的`7fc9a88de71726e73969af8b9c7db999c83b066fac9ca58ea06dcaf54d8251b2`包通过20/1265、三个8/8兼容运行，以及`native-rc1-03`/`native-alpha-01`两个24/0 API运行；这些结果发生在发现条件表达式缺陷之前，不是变更后源码的最终验收。旧包对比保留为`package-source-comparison.pre-predicate.json`；有限API结果与94/0对抗探针继续作为§38中的诊断证据。独立审阅在当时API运行前关闭宽松结果谓词和未观察503的缺口，但未独立重跑宿主。

发布与必需远端CI已按上方记录完成；Plugins UI更新验收、严格同文档前端HMR、操作系统输入法、Electron及真实模型/GPU仍不在已完成范围，本机Windows未实际执行POSIX文件名探针。

## 2.3.0 发布与验收

版本`2.3.0`已于2026-10-28发布：[GitHub Release](https://github.com/BOWLUNA/dsh-custom-mode/releases/tag/v2.3.0)与[npm](https://www.npmjs.com/package/dsh-custom-mode/v/2.3.0)。发布标签`v2.3.0`与npm `gitHead`均指向`2f76c206e156a9950f00f4cefc50ad85d22bdfd6`。[发布工作流](https://github.com/BOWLUNA/dsh-custom-mode/actions/runs/40681712038)在该源码commit上完成全部10项兼容性/测试任务、3项浏览器/生命周期任务及发布，均成功。npm读回的版本与`latest`均为`2.3.0`。

下述本地/原生结果绑定32文件原始候选包，SHA256 `c7e05adac7e00a43dfad333cb6ce7bde1a786c8f72170df64365a3073a8862a7`，客户端SHA256 `e922be58056f5b7a75fb7048b9d0756b16e7b87982779468011b103040d1bffb`。代码/组件、文档与包证据均经非作者审阅；[PR 21](https://github.com/BOWLUNA/dsh-custom-mode/pull/21)保留合并前精确head的CI记录。下载的npm与GitHub插件包同该原始包逐字节一致，32项包文件均吻合发布Git blob；下载的`SHA256SUMS`与两项载荷资产散列一致。这些分发检查保留下述本地/原生验收边界。

| 下载资产 | 字节数 | SHA256 |
| --- | --- | --- |
| npm / GitHub `dsh-custom-mode-2.3.0.tgz` | 179035 | `c7e05adac7e00a43dfad333cb6ce7bde1a786c8f72170df64365a3073a8862a7` |
| GitHub `dsh-custom-mode.dshpreset` | 16672 | `6852641b26246bfa918f35139394d4f0a5a002c3b83fbb523c04392c273cdbd2` |
| GitHub `SHA256SUMS` | 184 | `388c14c0e854010e4c71ec61282417256f1fcdd15249a3986367efe7c4638913` |

在隔离Windows/Node `24.21.0`和精确DSH `0.2.1-rc.2`上，新源码快照与任务私有物理依赖副本通过 **19套件/1187项检查**。最终守卫核对计数、双语配对、版本一致性与浏览器文案；随后仅README措辞修改完成配对并重打包，运行代码/测试未变。32项包输入已逐文件比对冻结源码，后续非打包文档增量不改变这些字节。这不把早前的三宿主或浏览器结果扩大为本候选的新完整矩阵。

三次隔离DSH Web `0.2.2-alpha.2`测试使用官方Plugins确认与受控回环registry，各有独立home/store及合成助手数据。alpha要求Node `>=24.9`。

| 运行与起始包 | 已完成证据 | 边界 |
| --- | --- | --- |
| A：真实公开版`2.2.6`→最终候选 | 官方更新报告新版本已运行；测试助手完整目录的5项用户内容与2项受管代码均无增删、hash一致。旧注册触发中英类型化重启建议，无误导的Fix按钮；480像素告警区域无溢出。对应宿主重启一次后，两位助手注册及保存均恢复（2/2），无Duplicate错误。 | 已发布2.2.6无法被追补旧清理，首次迁移需要这次重启。窄窗只覆盖告警区域，不是完整响应式矩阵。 |
| B：修复代码低版本fixture→最终候选 | 目标tar三次HTTP503后官方恢复旧fixture；目录7项hash保持，未重启即可编辑保存。恢复健康下载后，官方更新在同一宿主PID/启动时间下成功，随后编辑保存仍健康。恢复、保存、更新及再次保存均注册2/2，无Duplicate或cleanup错误。两次转换各有独立的7文件不变基线，有意编辑另存对账。 | 低版是候选代码仅改版本并加无视觉旧CSS标记，不是公开2.2.6实现。 |
| C：关闭HMR的修复代码低版本fixture→最终候选 | 配置转储明确HMR关闭。官方UI提示仅启动时应用、需要重启；磁盘已2.3.0，页面仍运行2.2.6。真实重启后运行2.3.0，目录7项hash保持，助手可选择与保存，注册2/2且无Duplicate错误。 | 未采集manager原始结果字段；结论来自UI、磁盘/运行版本差异、配置及重启证据，不扩大到其他宿主版本。 |

最终style唯一，8120字符，SHA256 `2ae646455b806c9c79f09f941281b95dd85f56cec97ad8fe108e1099d2122ee7`，B中旧合成标记消失。工具无法取得独立的前端Document身份，因此**严格同Document替换未证实**。同宿主PID/启动时间、官方新版本运行结果与健康注册/保存支持本测宿主HMR行为；同tab或CSS正确本身不证明Document身份。任务标签与进程身份均已关闭/读回；Windows强制结束不记为优雅退出。

已核旧宿主`0.2.1-rc.2`/`rc.4`缺少alpha原生版本查询/更新API，保留官方详情/指引降级。早前picker/74项及明暗/窄窗结果绑定其记录的旧客户端，不是最后e922客户端的新结果。现有CI保留精确当前宿主矩阵及旧`0.1.7-rc.2`/`0.2.0-rc.2`回归腿，上述发布工作流已在发布源码上通过该矩阵。能力与查询/更新独立权限从实际服务检测，file/link/tarball原来源保持；不新增独立更新器或凭据访问。

本轮三次运行未执行真实模型请求、GPU、Electron桌面验收或生产部署。hover与完整整页适配不在本轮新增浏览器范围内。本地测试、原生更新、最终远端CI与发布是不同结果。下方2.2.6章节原样保留为历史证据。

## 2.2.6 验证范围

结果绑定精确安装与生成的源码快照。2.2.6集成检查在 Windows、Node `24.21.0`、DSH `0.2.1-rc.2` 上通过 **18套件/1139检查**。安装器覆盖部分写入、独占发布、并发文件、回滚失败与填模板前恢复，非作者复核重现了发布文件的失败边界。这些是本地/组件检查，不是完整桌面对话。

最终生产UI代码还在隔离Windows `0.2.1-rc.2` 宿主上通过Linux Chrome检查：模式选择器与74项浏览器检查通过。中文/英文配合真实明/暗主题在1440、720、480像素下通过，包含长助手名/历史标签与可见原生菜单。独立交互探针注入了延迟POST、后续GET失败和应用失败响应；重试读取不重复保存，重试生效发送真实sync请求。这些注入响应不代表生产中自然发生的故障。宿主toolbar按钮与专用Language选择器的背景不同；插件保留原生原子，不宣称二者外观完全相同。

2026-10-27 公开 npm 宿主标签为 `latest=0.2.1-rc.2`、`next=0.2.1-rc.4`、`alpha=0.2.2-alpha.2`。这三个精确宿主已完成集成单元、打包安装和启动检查；rc.4与alpha.2还各通过真实市场行10项检查，包含开启/保存/关闭/保存且预设健康。alpha要求Node `>=24.9`。

检查点 `b064fc1a136a22d0975c46589c3a9e1eb3934f74` 的三个当前宿主均完成74项渲染浏览器检查和22项运行生命周期检查（安装、重复保存、重启、卸载/重装与用户数据保留）。这是[已记录CI运行](https://github.com/BOWLUNA/dsh-custom-mode/actions/runs/40605525597)的步骤级结果；同一运行也暴露了独立的轨迹读取器和探针白名单故障。发布仍须最终commit的两个完整可复用工作流通过，旧步骤成功不等于发布门禁全绿。

| 精确宿主 | 已完成的2.2.6证据 | 验收边界 |
| --- | --- | --- |
| `0.1.7-rc.2` | 真实提示词注册表组件合约 | CI保留单元/启动回归；不宣称新原生浏览器验收 |
| `0.2.0-rc.2` | 真实提示词注册表组件合约 | CI保留单元/启动回归；不宣称新原生浏览器验收 |
| `0.2.1-rc.2` | 真实提示词/工作目录组件合约；Windows Node24集成18/1139；打包安装/启动、生命周期与上述细化浏览器检查 | 下述合成首次会话范围；不代表Electron/商业模型/GPU验收 |
| `0.2.1-rc.4` | 真实提示词/工作目录组件合约；集成单元/打包/启动、浏览器74/生命周期22与市场10 | 4语境/窄窗细查和首次会话在rc.2执行 |
| `0.2.2-alpha.2` | 真实提示词/工作目录组件合约；集成单元/打包/启动、浏览器74/生命周期22与市场10；执行器行元数据已独立核对 | Node >=24.9；细化首次会话在rc.2执行 |

真实组件门禁使用 Cordis/SystemPrompt，以及存在时官方 WorkingDirectoryService 的构造、生命周期与ensure行为，只有会话/文件系统投影为合成。它检查旧默认文本、自定义suffix、目录变化/修复与含花括号路径，不改写用户文件：

```sh
node tools/prompt-contract-check.mjs --host-install /path/to/exact-host
```

这个组件命令不启动agent loop或模型服务。另一次真实 `0.2.1-rc.2` Web会话完成了新建助手→保存提示词→新会话选择→发送首条消息，界面显示 `CUSTOM_MODE_READY`。本机回环合成SSE provider验证了自定义提示词标记和展开后的cwd/model。该会话使用最后纯布局修改之前的修复UI（`client.js` SHA256 `6f7d01b6…`），其提示词/后端运行核心与最终UI一致。最终布局（`ccacb21f…`）有上文独立浏览器检查，没有再完整重跑一次首次会话。响应来自合成provider，不是商业模型；第二次请求被fixture的标记规则拒绝，不计作另一次成功首轮。测试宿主由人工终止，不记为优雅退出0。

Electron桌面端、商业模型和GPU执行不在这些证据内。当前通道CI使用Node24；旧宿主保留Node20单元腿和Node24运行门禁。发布门禁必须绑定最终commit；发布和资产读回与这些实测范围分别记录。

## 2.2.5 历史发布记录

下面2026-10-17的文字描述旧发布，保留为历史证据，不是2.2.6的新验收。后续审阅在真实 `0.2.1-rc.2` 提示词组件上复现cwd组装失败，尽管旧页面/生命周期检查曾全绿；它与 [issue 19](https://github.com/BOWLUNA/dsh-custom-mode/issues/19) 和[精确上游合约](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/core/system-prompt/README.md#L78)一致。组件/单元成功不能扩大为真实模型或桌面结果。原记录见[已审源码commit](https://github.com/BOWLUNA/dsh-custom-mode/blob/91720a3264825ed5a4d8ca389181c1dfd5797b1e/docs/CURRENT_COMPATIBILITY.zh.md)。

`2.2.5` 于 2026-10-17 新增精确官方 DSH `0.2.1-rc.2` 覆盖，并保留之前两个宿主门禁。下面三个宿主都是预发布版本，不宣称 DSH 已有无预发布后缀的正式稳定版。

| 精确官方 npm 宿主 | 打包与单元检查 | 真实浏览器检查 | 运行检查 |
| --- | --- | --- | --- |
| `0.2.0-rc.2` | 15 个套件、935 项检查；打包与启动 | 74 项检查；模式选择器 | 22 项生命周期检查；不新增不存在的市场行 |
| `0.2.1-alpha.5` | 15 个套件、935 项检查；打包与启动 | 74 项检查；模式选择器 | 22 项生命周期检查；原生市场行开启/保存/关闭/保存 |
| `0.2.1-rc.2` | 15 个套件、935 项检查；打包与启动 | 74 项检查；模式选择器 | 22 项生命周期检查；原生市场行开启/保存/关闭/保存 |

覆盖范围是 Node 24 与 Chromium 上的隔离 Linux x64 Web profile，使用精确官方宿主安装与全新测试目录。运行检查覆盖鉴权路由、五档基础模式、重复保存与安装、重启、卸载、重装、用户数据保留，以及真实删除合成助手。市场行继承自宿主，保留出厂默认关闭状态。没有调用模型，也未尝试真实 GPU 执行。

Windows/Electron 桌面端、真实模型/工具执行、真实 GPU 行为尚未验证。保留旧版 `0.1.7-rc.2` 单元/启动 CI 回归腿；上述新原生浏览器结果不代表本轮重新覆盖旧线。市场上架审批仍属发布以外的外部事项；[MARKETPLACES.zh.md](MARKETPLACES.zh.md) 中 2026-10-09 的上架结果属于历史记录。

官方 `dsh-v0.2.1-rc.2` 标签为 `687f282e8625c6b8d11ff58211a90524be2e4317`。与 alpha.5 比较，预设注册表、受鉴权的 Connection API、原生设置页接口及四份预设声明均未变化。新增 DeepSeek 搜索/抓取服务与模型标签由宿主管理，本插件不调用这些服务。现有 peer/engine 范围已接纳 rc.2，无需迁移用户数据或增加运行时适配层。CI 钉定三个通道；市场探针区分 `0.2.0-rc.2`（无该行）与 `0.2.1-rc.2`（继承该行）。

之前两个宿主复用 v2.2.4 已验证的原生验收证据，本任务仅对 `0.2.1-rc.2` 重新执行本地原生验收。发布必经 CI 仍运行三个精确宿主。

## 发布门禁与复现

现有发布工作流要求两个可复用的兼容性与浏览器工作流先通过，然后发布；另要求标签与包版本精确匹配，以及已有 npm 发布者配置。本地测试成功不能证明远端 CI、注册表发布或 GitHub Release 已完成。缺失的 npm 审批或凭据必须通过正常发布者流程处理。

使用精确官方宿主，并在源码树外新建证据目录：

```sh
node tools/compat-check.mjs --host-install /path/to/exact-host --out /path/to/new-evidence --port 32110
node tools/runtime-check.mjs --host-install /path/to/exact-host --out /path/to/new-evidence --browser /path/to/chrome --port 32110 --cdp-port 9229 --network-guard ./tools/loopback-test-guard.mjs
```

工具使用独立目录与合成提示词。不要对当前用户正在使用的 profile 运行，也不要把凭据、提示词或历史复制到证据中。可选Node回环守卫作用于测试进程中被覆盖的net/fetch路径，不是系统级网络隔离，也不约束外部程序。依赖预先从官方注册表安装。保持单个浏览器页面，并按机器资源执行内存预算。

发布附件只包含白名单插件包、仅供预设导入的归档与 `SHA256SUMS`，不包含宿主安装、用户状态或验收环境。安装前核对下载附件的哈希。`.dshpreset` 附件不能替代设置页插件的安装。
