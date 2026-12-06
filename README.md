# 标镜

标镜安装包下载与版本说明，公开下载在本仓库提供。

## 按电脑选下载

| 你的电脑 | 建议下载 | 下载包 | 使用说明 | 校验值 |
| --- | --- | --- | --- | --- |
| Mac（Apple 芯片），日常使用 | [0.1.50 可用版](https://github.com/fahaxiki67/biao/releases/tag/v0.1.50)（2026-12-04 转为可用版） | [macOS 下载包](https://github.com/fahaxiki67/biao/releases/download/v0.1.50/biaojing-desktop-0.1.50-macos-arm64.zip) | [Word](https://github.com/fahaxiki67/biao/releases/download/v0.1.50/biaojing-guide-0.1.50.docx) | [SHA256](https://github.com/fahaxiki67/biao/releases/download/v0.1.50/SHA256SUMS.txt) |
| Mac（Apple 芯片），想先试新功能 | [0.1.53 试用版](https://github.com/fahaxiki67/biao/releases/tag/v0.1.53)（2026-12-05，含 0.1.51、0.1.52 全部改动） | [macOS 下载包](https://github.com/fahaxiki67/biao/releases/download/v0.1.53/biaojing-desktop-0.1.53-macos-arm64.zip) | [Word](https://github.com/fahaxiki67/biao/releases/download/v0.1.53/biaojing-guide-0.1.53.docx) | [SHA256](https://github.com/fahaxiki67/biao/releases/download/v0.1.53/SHA256SUMS.txt) |
| Windows（64 位） | [0.1.44 Windows 版](https://github.com/fahaxiki67/biao/releases/tag/v0.1.44-windows)（2026-11-19） | [Windows 下载包](https://github.com/fahaxiki67/biao/releases/download/v0.1.44-windows/biaojing-development-0.1.44-windows-amd64.zip) | [Word](https://github.com/fahaxiki67/biao/releases/download/v0.1.44-windows/biaojing-guide-0.1.44-windows.docx) | [SHA256](https://github.com/fahaxiki67/biao/releases/download/v0.1.44-windows/SHA256SUMS.txt) |

- Mac 包只适用于 Apple 芯片（M 系列），不适用于 Intel Mac。Windows 包不能在 Mac 上用。
- 下载后请先核对校验值，再解压。使用说明（一页 Word）包括安装、第一次打开、导入授权文件和基本操作。
- 每个版本能做什么、不能做什么，见该版本的发布说明（点上表“建议下载”一栏的链接）。

### 第一次打开

- **Mac**：只有临时签名（ad hoc），没有 Apple Developer ID 签名，未经公证。首次打开受 macOS 限制时，到“系统设置 → 隐私与安全性”点“仍要打开”。
- **Windows**：没有代码签名。首次运行若提示“Windows 已保护你的电脑”，点“更多信息”→“仍要运行”。解压后运行 `biaojing\biaojing.exe`，不需要另装 Python。
- 不要为此关闭系统整体安全保护。

### 0.1.53 试用版比 0.1.52 多了什么

- 筛查不再超时：文件多、单位名称多的项目，上一版筛查可能跑几个小时后超时失败；项目三（4 个标段、118 份文件）由约 3.5 小时超时失败变为 9 分钟完成，项目一、项目二对照结果不变。
- 减少误报：扫描清单里被拆开的项目编码不再当成“相同联系电话”；已认出是网站页脚、银行或担保机构的地址，在其他页面出现也按公共信息处理。
- 和人工检查结论对照（项目三，测量前冻结对照答案）：人工报告 5 项中程序有对应检查的 1 项已检出，另 4 项是招标程序问题、程序没有对应检查；线索由 136 条减为 64 条。

### 0.1.52 试用版比 0.1.51 多了什么

- 新增“投标保函相近”线索：同一标段几家的投标保函同日开立且保证期相同、编号前后相连，或写有本项目其他保函和招标文件里都没有的同一句话时列出。编号相连为较强；同日且保证期相同、或同日且措辞相同为中等；其余为较弱。银行地址、电话仍按银行信息处理。
- 和人工核查结论对照：项目二审计底稿列出的 3 项保函问题全部检出，底稿 12 项中检出 10 项（0.1.51 为 7 项）；项目一 8 项仍全部检出。

### 0.1.51 试用版比 0.1.50 多了什么

- 用两个已有人工核查结论的真实项目逐项对照：项目一人工检查报告列出的 8 项全部检出（改前 6 项）；项目二审计底稿列出、程序有对应检查的 9 项检出 7 项，线索由 31 条减为 25 条（去掉 5 条重复、1 条误报）。
- 补上漏报：一家投标函写着另一家的统一社会信用代码；竞争性谈判“谈判要点比对表”的金额与开标记录不一致。
- 减少误报：电话、账号写在业绩合同发包人、保函银行等另一家公司名下时降为较弱；主管部门咨询电话、网站页脚地址列为公共信息。
- 另外三个真实项目各类线索的条数和强弱与改前相同，只有 1 条网站页脚地址改为单列的较弱说明。

### 0.1.50 比 0.1.49 多了什么

- 领导报告生成更快：每份投标 PDF 的文件属性读一次后记住，再次生成不用重读。165 份投标文件的真实项目实测，再次生成由约 5.0 秒降到约 3.6 秒，报告内容不变。
- 原图页打开更稳：很大的扫描版 PDF 第一次打开某页超过 10 秒时，自动再试一次。
- 转为可用版前，用 0.1.48 和 0.1.49 读取三个真实项目的同一份资料，各类线索的条数和强弱完全相同；0.1.50 只改读取速度和页面重试，三个项目线索条数不变。
- 上一版可用版 [0.1.48](https://github.com/fahaxiki67/biao/releases/tag/v0.1.48) 仍可下载。

### 0.1.49 比 0.1.48 多了什么

- 新线索“文件标识码相同”：同一标段两家投标人的 PDF 文件编号（生成文件时写入、另存通常不变）相同，说明出自同一个原始 PDF，列为较强；本标段每家都相同或招标方文件也是这个编号时降为较弱。
- 检查完成后，页面每次刷新要下载的数据明显减少（20 份合成文件实测约 26 MB 降到约 7 MB）。

### 0.1.48 比 0.1.46 多了什么

- 0.1.47：能读出文字乱码的报价汇总页上的费用名称，金额仍取原文件；读不全或金额有冲突时提示回原图核对。
- 0.1.48：汇总表文字解码失败且没有独立总价可对照时，保留“无法判断是否读全”的提示，方便回到原页核对。
- 从 0.1.46 或更早版本升级时，程序会重读旧的报价数据，第一次打开报价页会慢一些。
- 转为可用版前，用 0.1.46 和 0.1.48 读取三个真实项目的同一份资料，领导报告中各类线索的条数和强弱完全相同。

### 怎么确认手上是哪个包

同事反馈问题时，报平台、版本号和下表校验值的前 8 位，即可定位到具体构建。校验值与下表不一致的包不要使用。

| 平台 | 标签 | 文件 | SHA-256 前 16 位 | 签名 |
| --- | --- | --- | --- | --- |
| macOS（Apple 芯片） | v0.1.46 | `biaojing-development-0.1.46-macos-arm64.zip` | `8f653dcec89a36ff…` | 临时签名（ad hoc），无 Developer ID、未公证 |
| macOS（Apple 芯片） | v0.1.47 | `biaojing-desktop-0.1.47-macos-arm64.zip` | `00188a86938077d6…` | 同上 |
| macOS（Apple 芯片） | v0.1.48 | `biaojing-desktop-0.1.48-macos-arm64.zip` | `8e4db5c1d9ebae5b…` | 同上 |
| macOS（Apple 芯片） | v0.1.49 | `biaojing-desktop-0.1.49-macos-arm64.zip` | `d9a721addc7d6ed2…` | 同上 |
| macOS（Apple 芯片） | v0.1.50 | `biaojing-desktop-0.1.50-macos-arm64.zip` | `bf8fd7ab5c2a2604…` | 同上 |
| macOS（Apple 芯片） | v0.1.51 | `biaojing-desktop-0.1.51-macos-arm64.zip` | `df291a4fdf4336d1…` | 同上 |
| macOS（Apple 芯片） | v0.1.52 | `biaojing-desktop-0.1.52-macos-arm64.zip` | `6ebf07b34abe7bfe…` | 同上 |
| macOS（Apple 芯片） | v0.1.53 | `biaojing-desktop-0.1.53-macos-arm64.zip` | `e703716d46cca178…` | 同上 |
| Windows（64 位） | v0.1.44-windows | `biaojing-development-0.1.44-windows-amd64.zip` | `87437bb51389d02c…` | 无代码签名 |

Windows 0.1.44 的下载包在 2026-11-19 前后共上传过五次，同名文件内容不同；只有校验值为 `87437bb5…` 的是第五次（当前）版本，带单页重新识别、PDF 续读和本页 OCR。之前下载的包请按此核对，不一致就重新下载。今后安装包有任何改动都换新版本号、新标签发布，不再在原标签下替换附件。

### 反馈问题

到本仓库 [Issues](https://github.com/fahaxiki67/biao/issues/new/choose) 选“使用问题反馈”，按表填写。不要上传招投标原件、授权文件或含个人信息的截图。

## 开通方式

使用**本机授权文件**即可，不需要登录、不需要联网（账号登录方式仍保留）。本机授权文件由签发人发放，在“账号与会员 → 本机授权文件 → 导入授权文件…”导入一次后，不用登录、不用联网，到文件写明的到期日为止。不绑电脑的授权文件可以被转发使用，程序无法阻止；需要限制时可签发只限某台电脑的文件。

## Windows

0.1.44 有 Windows 版（见上方“当前下载”），功能与 Mac 0.1.44 相同，已在一台 Windows 10 实体机上从源码独立构建并验证（Mac 0.1.45 起带上了其中两边共用的改进，如刷新提速，检出功能不变）；Windows 版与 Mac 版的不同（人工侧库重置不可用等）见[该版本的发布说明](https://github.com/fahaxiki67/biao/releases/tag/v0.1.44-windows)。[0.1.0](https://github.com/fahaxiki67/biao/releases/tag/v0.1.0-development.20261010) 附带的 Windows 包是旧的作者会员版，请改用 0.1.44 Windows 版。

## 开发状态

0.1.50（Mac）和 0.1.44（Windows）是可用版，供本人和同事日常使用；程序给出的是需要核实的线索，不是结论。之前的开发预发布版用于受控试用，不代表全部业务流程或检测方法已通过验收。保留已有业务模块、会员机制和待完善功能；正式会员服务尚未全面开通；没有登录、也没有有效授权文件时，受保护的业务入口保持不可用。

PDF 运行依赖为 PDFium、pypdf、pdfplumber 和 PDFminer。公开包保留对应第三方许可与声明。

Mac 包没有 Apple Developer ID 签名或公证，首次打开可能受到 macOS 限制。Windows 包没有代码签名，首次运行可能被 SmartScreen 拦截。不要关闭系统整体安全保护。

各版本记录见 [Releases](https://github.com/fahaxiki67/biao/releases)，以各版本的附件、支持系统、校验值和已知问题说明为准。

## 源码与资料

源码在私有仓库维护。本公开仓库只用于二进制包和说明，不上传源码、源码补丁、真实用户资料、测试样本、历史验收底稿或凭据。用户业务资料保存在自己的本地工作区。
