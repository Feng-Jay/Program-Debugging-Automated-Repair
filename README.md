# Program Debugging and Automated Repair

> [!NOTE]
> 天津大学 2026 级创新实践启蒙项目，介绍程序调试（Debugging）与自动程序修复（Automated Program Repair, APR）的基本方法。

本仓库包含 5 个 C++ 缺陷案例及其修复版本，提供测试、语法树分析和自动修复的实验脚本，涵盖搜索式、模板式、约束式和大语言模型修复方法。

**导航：** [快速开始](#快速开始) · [实验案例](#实验案例) · [自动修复实验](#自动修复实验) · [实践任务](#实践任务) · [环境配置](#环境配置) · [项目结构](#项目结构)

## 快速开始

按[环境配置](#环境配置)安装 `uv` 和 C++17 编译器后，在仓库根目录运行以下命令。首次同步时，`uv` 会在需要时自动下载 Python 3.12，创建 `.venv` 并安装锁定的依赖。

```bash
# 首次配置 Python 环境
uv sync --locked

# 查看所有案例
uv run -m cases list

# 复现缺陷
uv run -m cases test cutoff cases/cutoff/cutoff.cpp

# 验证参考修复版本
uv run -m cases test cutoff cases/cutoff/cutoff.fixed.cpp

# 尝试搜索式修复
uv run lab.py search cutoff
```

以 `cutoff` 为例，程序应当在成绩达到 60 分时输出 `pass`，但缺陷版本使用了 `score > 60`，因此无法正确处理 60 分的边界情况。

## 实验案例

| 案例 | 缺陷描述 | 来源 |
| :--- | :--- | :--- |
| `median` | 计算中位数时错误地使用第二个数 | IntroClass |
| `scheme` | 将相邻元素相等误判为递减 | AtCoder ABC308 A |
| `npd` | 查询失败后解引用空指针 | 自建案例 |
| `oob` | 数组下标越界访问 | 自建案例 |
| `cutoff` | 比较运算符错误，未正确处理 60 分边界 | 自建案例 |

每个案例均包含缺陷版本（`.cpp`）、参考修复版本（`.fixed.cpp`）及对应测试。`median` 和 `scheme` 的许可信息分别见 `cases/median/INTROCLASS-LICENSE.txt` 和 `cases/scheme/CONDEFECTS-LICENSE.txt`。

<details>
<summary>查看其他案例与自定义测试命令</summary>

```bash
# Median
uv run -m cases test median cases/median/median.cpp
uv run -m cases test median cases/median/median.fixed.cpp

# Scheme
uv run -m cases test scheme cases/scheme/abc308a.cpp
uv run -m cases test scheme cases/scheme/abc308a.fixed.cpp

# Null Pointer Dereference
uv run -m cases test npd cases/npd/npd.cpp
uv run -m cases test npd cases/npd/npd.fixed.cpp

# Out-of-Bounds
uv run -m cases test oob cases/oob/oob.cpp
uv run -m cases test oob cases/oob/oob.fixed.cpp
```

测试自行修改的代码：

```bash
uv run -m cases test cutoff my_cutoff.cpp
# 或通过 lab.py 验证
uv run lab.py verify cutoff --source my_cutoff.cpp
```

使用 `--few` 只执行部分测试（可用于观察测试集不充分导致的补丁过拟合现象）：

```bash
uv run -m cases test cutoff --few my_cutoff.cpp
```

对于 `cutoff`，`--few` 测试集不包含触发缺陷的 60 分输入。`scheme`、`npd` 和 `oob` 同样支持 `--few` 参数。

</details>

## 自动修复实验

`lab.py` 提供几种 APR 方法的简化实现。各方法采用不同的候选补丁生成策略，并通过编译和测试进行验证。

| 方法 | 运行命令 | 主要功能 |
| :--- | :--- | :--- |
| AST 分析 | `uv run lab.py ast cutoff` | 解析并可视化语法树 |
| 搜索式修复 | `uv run lab.py search cutoff` | 枚举代码修改并测试候选补丁 |
| 模板式修复 | `uv run lab.py template npd` | 匹配并应用预定义修复模板 |
| 约束式修复 | `uv run lab.py synth cutoff` | 根据代码结构约束和测试期望合成补丁 |
| LLM 修复（提示词） | `uv run lab.py prompt cutoff` | 生成修复提示词，供外部 AI 工具使用 |
| LLM 修复（API） | `uv run lab.py llm cutoff` | 调用 DeepSeek API 生成补丁 |

> [!NOTE]
> 这些脚本是教学用途的简化实现，并非 GenProg、TBar、SemFix 等工具的完整复现。方法原理及研究工具对比见 [METHODS.md](METHODS.md)。

<details>
<summary>运行说明、故障定位与日志</summary>

- **案例范围**：支持 `median`、`scheme`、`npd`、`oob` 和 `cutoff`，但受各方法能力限制，不同方法不一定能成功修复所有缺陷。
- **搜索空间**：搜索式修复主要复用程序中已有的运算符、变量和语句（冗余假设），对需要新增分支或字符串的缺陷（如 `npd`）可能无法生成正确补丁。
- **故障定位（`--loc`）**：`search`、`template`、`synth`、`prompt`、`llm` 支持通过 `--loc <文件>` 指定可疑行，仅在这些位置尝试修复。文件中每行填写一个行号（越靠前优先级越高），也可在行号后附带可疑度（如 `12 0.9`）。未指定时默认尝试程序中所有可修改位置。
- **实验日志**：每次运行的过程与候选补丁均保存于 `logs/<method>-<case>.log`（如 `logs/search-cutoff.log`）。
- **AST 可视化**：在 `logs/` 下生成 `.dot` 文件；若系统已安装 Graphviz（`dot`），会同时生成 `.svg` 图像。
- **源码保护**：编译和测试均在临时目录中完成，不会修改 `cases/` 下的原始文件。

</details>

<details>
<summary>使用 DeepSeek 或其他 AI 编程助手</summary>

`prompt` 命令只生成修复提示词，不发送网络请求，可将输出结果复制到 GitHub Copilot、Cursor、TRAE、Qoder CN 等工具中使用。

`llm` 命令默认调用 DeepSeek API，运行前需配置密钥：

```bash
export DEEPSEEK_API_KEY="your-api-key"
uv run lab.py llm cutoff
```

未配置 API Key 时不会发起模型请求。其他编程助手及兼容接口的使用说明见 [TOOLS.md](TOOLS.md)。

</details>

## 实践任务

### ⚠️ 必做任务

针对提供的 5 个缺陷案例，阅读题目描述及缺陷代码，完成以下任务：

- [ ] **缺陷复现**：运行测试用例，观察失败结果并分析缺陷原因。
- [ ] **自动修复**：尝试使用不同类型的 APR 方法，记录生成的候选补丁和测试结果。
- [ ] **补丁分析**：对比生成的补丁与参考修复，检查其是否满足预期语义（警惕通过测试但语义错误的过拟合补丁）。
- [ ] **方法比较**：分析不同 APR 方法的修复能力、适用场景及局限性。

> [!IMPORTANT]
> 测试通过不代表补丁一定正确（即 Plausible Patch 未必是 Correct Patch）。除了现有测试，还应结合题目要求检查程序语义，必要时补充边界测试。

建议记录各案例的修复方法、生成的补丁、测试结果和失败原因，作为实验分析的依据。

### ✨ Bonus 任务：真实缺陷修复

选择一个自己日常编程中遇到且印象较深的 Bug，或从 [TJU-OJ 平台](https://acm.tju.edu.cn/home) 的历史提交中选择一个未通过的程序，使用 AI 编程工具辅助定位和修复缺陷。

<details>
<summary>推荐的 AI 编程工具（任选其一）</summary>

- **[TRAE](https://docs.trae.cn/ide_get-started-with-trae)**：AI 编程 IDE，支持通过自然语言分析和修改代码。
- **[Qoder CN](https://docs.qoder.cn/getting-started/qodercn-ide-get-started)**：支持代码理解、缺陷定位与 Agent 自动修复。
- **[GitHub Copilot](https://docs.github.com/zh/copilot/get-started/quickstart-for-using-github-copilot-in-your-ide)**：可集成到 VS Code 等 IDE，辅助代码分析和修改。
- **[Cursor](https://cursor.com/docs/get-started/quickstart)**：AI 代码编辑器，支持通过 Agent 完成代码修改与调试。

以上链接均为官方入门文档，可根据个人习惯任选一种工具完成 Bonus 任务。

</details>

完成以下内容：

- [ ] **缺陷分析**：描述程序的预期行为、实际错误及触发条件。
- [ ] **工具修复**：使用至少一种编程助手尝试修复，记录使用的提示词及生成的补丁。
- [ ] **结果验证**：重新运行测试或提交至 OJ 平台，检查修复结果。
- [ ] **简要总结**：分析工具是否成功定位并修复缺陷，以及修复过程中存在的问题。

## 环境配置

实验需要安装 **uv** 和一款 **C++17 编译器**（`clang++` 或 `g++`）。下方按操作系统给出安装命令，也可参考 [uv 官方安装指南](https://docs.astral.sh/uv/getting-started/installation/)。

实验脚本优先使用 `clang++`，其次使用 `g++`；也可通过环境变量 `APR_CXX` 指定编译器。

<details>
<summary>macOS</summary>

推荐安装 Xcode Command Line Tools（自带 `clang++`）：

```bash
xcode-select --install
```

安装 uv：

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

如果已安装 Xcode Command Line Tools，无需额外安装编译器。若希望使用 Homebrew 安装 GCC 或 LLVM：

```bash
brew install gcc
# 或
brew install llvm
```

Homebrew 安装的 GCC 通常带有版本号（如 `g++-15`），可通过 `APR_CXX` 指定：

```bash
export APR_CXX=g++-15
```

</details>

<details>
<summary>Linux</summary>

安装 uv：

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

按发行版安装 C++ 编译器（也可将包名替换为 `clang`）：

**Ubuntu / Debian**

```bash
sudo apt update
sudo apt install g++
```

**Fedora**

```bash
sudo dnf install gcc-c++
```

**Arch Linux**

```bash
sudo pacman -S gcc
```

</details>

<details>
<summary>Windows（WSL 或原生环境 / MinGW-w64 排查）</summary>

推荐使用 [WSL](https://learn.microsoft.com/windows/wsl/install)，安装后按照上方 Linux 步骤配置环境。

若使用原生 Windows 环境，先在 PowerShell 中安装 uv：

```powershell
winget install --id astral-sh.uv -e
```

尚未安装 C++ 编译器的同学，可以安装 [LLVM](https://releases.llvm.org/)（`winget install LLVM.LLVM`）或 [WinLibs](https://winlibs.com/)（提供 `g++`），并将编译器路径加入 `PATH`:

```powershell
// 以winget install LLVM.LLVM为例，需要在PATH中添加如下环境变量
";C:\Program Files\LLVM\bin"
clang++ --version
```

**已有 MinGW-w64 的同学**可先用现有工具链测试兼容性。在仓库根目录打开 PowerShell，检查编译器并运行验证命令：

```powershell
where.exe g++
g++ --version
$env:APR_CXX = (Get-Command g++.exe).Source
uv run lab.py verify cutoff
```

`verify cutoff` 会使用课程编译参数测试参考修复，预期 5 条测试全部通过。如果 `where.exe` 列出了多个版本，可将 `$env:APR_CXX` 设为目标 `g++.exe` 的完整路径后重试。

| 常见报错 | 原因与处理建议 |
| :--- | :--- |
| 无法识别 `-std=c++17` | 当前 `g++` 版本过旧，不支持 C++17。请升级 MinGW-w64 工具链，或指定已安装的新版 `g++.exe`。 |
| 无法识别 `-fsanitize=undefined` 或 `-fno-sanitize-recover=all` | 当前编译器不支持未定义行为检查（UBSan）。推荐改用 WSL，按 Linux 步骤配置 `uv` 和 `g++`。 |
| 链接时报 `cannot find -lubsan` 或 `undefined reference to __ubsan_...` | 链接器缺少匹配的 UBSan 运行库，建议同样改用 WSL 方案。 |

> [!NOTE]
> 请勿删除编译参数中的检查选项。`-fsanitize=undefined` 用于在 `npd` 和 `oob` 发生空指针解引用或数组越界时输出诊断信息，`-fno-sanitize-recover=all` 确保程序检测到错误后立即以非零状态码退出。详见 [GCC 运行时检查说明](https://gcc.gnu.org/onlinedocs/gcc/Instrumentation-Options.html)。

</details>

安装完成后重新打开终端，进入仓库根目录，按[快速开始](#快速开始)同步环境并运行案例。如果课程副本包含 `tests/` 目录，还可以运行完整自检验证环境与方法实现：

```bash
uv run lab.py selftest
```

## 项目结构

<details>
<summary>展开目录结构</summary>

```text
apr-course/
├── lab.py                 # APR 实验命令行入口
├── .python-version        # 课堂使用的 Python 版本 (3.12)
├── pyproject.toml         # 项目信息与 Python 依赖
├── uv.lock                # uv 锁定的依赖版本
├── cases/                 # 5 个 C++ 缺陷案例、参考修复与测试执行器
├── methods/               # APR 方法实现 (astview / search / template / synth / model)
├── utils/                 # AST 解析、测试评估、故障定位与日志工具
├── tests/                 # 项目自检与泛化单元测试
├── logs/                  # 实验运行日志与 AST 可视化输出
├── slides/
│   └── apr-intro.pptx     # 课程介绍幻灯片
├── METHODS.md             # APR 方法原理及对应学术界研究工具
└── TOOLS.md               # AI 编程助手使用说明与备课参考
```

</details>
