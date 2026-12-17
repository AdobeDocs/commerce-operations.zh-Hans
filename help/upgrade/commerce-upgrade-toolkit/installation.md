---
title: 安装和设置Commerce升级工具包
description: 了解如何安装Commerce升级工具包并配置Adobe Commerce项目，以便使用GitHub Copilot或Claude Code进行AI辅助升级。
feature: Upgrade
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 2acc001f3a65ff45dc083b284e7089ee47344533
workflow-type: tm+mt
source-wordcount: '1960'
ht-degree: 0%
---

# 安装和设置

设置Commerce升级工具包，以使用GitHub Copilot或Claude Code评估、规划和执行Adobe Commerce升级。 选择主机终端或现有的Linux开发容器以安装工具包插件并配置编码代理使用的Commerce项目。

>[!NOTE]
>
>Commerce升级工具包当前提供测试版版本。 在正式发布之前，功能、命令和行为可能会发生变化。

Commerce升级工具包使用[升级兼容性工具](../upgrade-compatibility-tool/overview.md) (UCT)评估您的项目，然后指导您完成升级计划和应用。

## 先决条件

以下要求适用于安装。 [在编码代理中打开项目](#open-the-project-in-your-coding-agent)下面列出了您第一次评估的其他要求。

| 要求 | 详细信息 |
| --- | --- |
| 开发环境 | Node.js 22或更高版本和npm，安装在您的主机（macOS、Linux或通过WSL的Windows）上或项目的Linux开发容器内。 不支持本机Windows安装程序。 |
| Commerce项目 | 具有`composer.json`和`bin/magento`的现有本地或开发签出，可由普通开发用户写入。 对于主机设置，项目路径及其父目录不得包含符号链接。 |
| 编码代理 | GitHub Copilot或Claude代码，已安装并经过身份验证。 |

>[!NOTE]
>
>使用没有生产访问权限或凭据的开发环境。 请勿以根用户身份运行安装程序，或使用`sudo`安装工具包。 开始升级之前，请备份本地数据库和`app/etc/env.php`文件。

## 设置的作用

`aio commerce upgrade tools-setup`命令从npm下载工具包，并在Commerce项目中安装所选编码代理的工作流文件。 它验证安装的版本和托管文件的完整性，然后将`upgrade-workflow.md`和`upgrade-runbook.md`复制到项目的`docs/`文件夹中。 安装程序会写入工具包文件，但不会安装UCT或修改应用程序代码、项目npm依赖项或项目npm锁定文件。

当系统提示您为项目选择代理工具包时，请选择GitHub Copilot或Claude Code。 `@adobe/commerce-upgrade-toolkit`插件提供设置命令，是所需的唯一插件。 请勿替换`aio commerce extensibility tools-setup`，因为它为Commerce可扩展性配置了其他工具。

| 代理 | 已安装的文件 | 版本标记 |
| --- | --- | --- |
| GitHub Copilot | `.github/`个说明、代理、技能和帮助程序 | `.github/context/.commerce-upgrade-version` |
| Claude码 | `.claude/`工作流和帮助程序，加上`CLAUDE.md` | `.claude/context/.commerce-upgrade-version` |

仅在设置报告完成后继续。 仅下载软件包或版本标记并不能证明安装成功。 在启动工作流之前解决报告的错误。

## 选择运行安装程序的位置

选择下面的安装环境。 在任一环境中，安装Adobe I/O CLI和工具包插件，然后运行安装程序并选择[!UICONTROL GitHub Copilot]或[!UICONTROL Claude Code]。 这两个选项都会将工作流文件复制到同一个Commerce项目中。 您无需在两个位置都安装工具包。

对于选项A 、 Node.js 、 Adobe I/O CLI和工具包插件，均在主机上运行。 您无需将它们安装在Commerce容器中。

- **选项A：主机终端** — 通过WSL使用macOS、Linux或Windows。 如果您使用macOS或开发容器无法访问npm注册表，请选择此选项。
- **选项B： Linux开发容器** — 如果要在容器中安装CLI和插件，请使用此选项。 容器必须具有Node.js 22或更高版本并且有权访问npm注册表。

| 组件 | 运行位置 |
| --- | --- |
| Adobe I/O CLI、工具包插件和设置 | 选项A的主机上，或选项B的开发容器中。 |
| 编码代理 | 在主机上，可以访问相同的Commerce签出和已安装的工作流文件。 |
| Magento、“编辑器”和UCT命令 | 在项目的现有开发环境中，通过工作流检测到的命令包装器，或者直接在Linux shell中实现。 |

完成所选选项后，继续[在编码代理中打开项目](#open-the-project-in-your-coding-agent)。

## 选项A：从主机终端设置

在主机终端中运行以下步骤。 在Windows上，使用WSL而不是本机Windows shell。 您的Commerce容器保持不变。

1. 检查Node.js和npm：

   ```bash
   node --version
   npm --version
   ```

   在继续之前，请确认Node.js的版本为22或更高版本。 如果Node.js缺失或版本低于22，请安装或更新它。

1. 安装Adobe I/O CLI并进行验证：

   ```bash
   npm install --global @adobe/aio-cli
   aio --version
   ```

   如果已安装`aio`，请跳过安装并运行`aio --version`。 如果npm报告`EACCES`，请使用[用户主页安装步骤](#install-adobe-io-cli)，而不是`sudo`。 这些步骤也可在主机上使用。

1. 安装工具包插件并验证安装程序是否可用：

   ```bash
   aio plugins:install @adobe/commerce-upgrade-toolkit
   ```

   如果已安装该插件，请使用`aio plugins:update`更新它，然后验证安装程序帮助。 低于1.0.9的插件版本会拒绝macOS主机。

1. 转到主机上的Commerce项目根目录并运行安装程序：

   ```bash
   cd /path/to/commerce/project
   ls composer.json bin/magento
   aio commerce upgrade tools-setup
   ```

   使用项目或其父目录中不含符号链接的主机路径。 使用`cd -P /path/to/commerce/project`可在运行安装程序之前解析链接路径。 出现提示时选择&#x200B;**[!UICONTROL GitHub Copilot]**&#x200B;或&#x200B;**[!UICONTROL Claude Code]**。 请参阅[示例设置输出](#example-setup-output)。

如果项目的文件系统无法提供安装程序所需的受保护写入，请使用本地卷或工具包的[临时Linux容器回退](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md#fallback-temporary-linux-container)。 在macOS上，某些网络或外部卷不支持所需的基于inode的`/.vol`路径。

确认安装报告已完成，然后继续[在编码代理中打开项目](#open-the-project-in-your-coding-agent)。 您无需完成选项B。

## 选项B：在Linux开发容器中设置

在项目的Linux开发shell中运行以下步骤。 在主机上安装或更新工具不会更改容器的运行时。

### 进入Linux开发shell

启动项目的现有开发环境。 从&#x200B;**主机终端**，使用针对该环境记录的命令输入其Linux shell。

| 环境 | 示例shell命令 |
| --- | --- |
| 典狱长 | `warden shell` |
| 适用于Commerce的Cloud Docker | 如果项目提供了`./bin/magento-docker bash`；否则`docker compose run --rm deploy bash`。 |
| Markshust Docker Magento | `bin/bash` |
| 其他Docker撰写环境 | 识别具有`docker compose ps`的开发服务，然后运行`docker compose exec <service> bash`。 |
| 其他Docker环境 | 识别具有`docker ps`的开发容器，然后运行`docker exec -it <container> bash`。 |
| 不带Docker的Linux | 使用Commerce项目根目录下的普通终端。 |

将占位符替换为您的实际服务或容器名称。 选择装载Commerce源的服务，而不是数据库或缓存服务。 如果Bash不可用，请使用`sh`；当其Shell帮助程序不同时，请按照环境的文档进行操作。

在开发shell中，验证操作系统和运行时：

```bash
uname -s
node --version
npm --version
```

仅当`uname -s`报告`Linux`并且Node.js的版本为22或更高版本时才继续。 在主机上安装或更新Node.js不会更改容器运行时。

>[!NOTE]
>
>`docker compose run --rm deploy bash`启动临时容器。 通过设置保持该shell打开。 使用环境支持的配置保留开发用户的主页，或者在重新创建容器后重新安装CLI和插件。

### 安装Adobe I/O CLI

在Linux开发shell中单独运行这些命令。

1. 将用户拥有的安装目录添加到`PATH`：

   ```bash
   export PATH="$HOME/.local/bin:$PATH"
   ```

   在开发用户的shell启动文件中保留此行，如`~/.bashrc`或`~/.zshrc`。

1. 安装Adobe I/O CLI：

   ```bash
   npm install --global --prefix "$HOME/.local" @adobe/aio-cli
   ```

   如果已为此开发用户安装了CLI，请跳过安装。

1. 验证CLI：

   ```bash
   aio --version
   ```

### 安装工具包插件

在同一Linux Shell中，安装该插件并验证其设置命令是否可用：

```bash
aio plugins:install @adobe/commerce-upgrade-toolkit
aio commerce upgrade tools-setup --help
```

如果已安装该插件，请使用`aio plugins:update`更新它，然后验证安装程序帮助。

### 设置Commerce项目

从Commerce项目根目录运行安装程序，为所选的编码代理安装工作流。

1. 转到Linux **中的Commerce项目根**：

   ```bash
   cd /path/to/commerce/project/in/container
   ls composer.json bin/magento
   ```

   使用容器的项目路径，而不是主机路径，如`/Users/...`。 如果您已经位于项目根目录，请跳过`cd`。

1. 运行安装程序：

   ```bash
   aio commerce upgrade tools-setup
   ```

1. 出现提示时，Select **[!UICONTROL GitHub Copilot]**&#x200B;或&#x200B;**[!UICONTROL Claude Code]**。 要显式选择代理，请执行以下操作：

   ```bash
   aio commerce upgrade tools-setup --agent "GitHub Copilot"
   ```

   对于Claude代码，请使用`--agent "Claude Code"`。 请参阅[示例设置输出](#example-setup-output)。

CLI和插件安装在容器用户的主页中，与Commerce源分开。 如果该主页未保留，则在重新创建容器后重新安装CLI和插件。

确认安装报告已完成，然后继续[在编码代理中打开项目](#open-the-project-in-your-coding-agent)。 您无需完成选项A。

## 在编码代理中打开项目

在GitHub Copilot或Claude Code中打开相同的Commerce签出，然后重新启动或重新加载代理会话。

在开始您的第一次评估之前，请查看这些要求。 安装工具包不需要他们。

| 要求 | 详细信息 |
| --- | --- |
| 备份 | 在启动每个升级跃点之前进行的本地数据库和`app/etc/env.php`的备份，包括加密密钥。 将备份存储在项目存储库之外。 |
| 文档研究 | Python 3具有可信的CA存储和curl，编码代理可在其中运行研究。 |
| 兼容性评估 | 完整的评估需要有效的UCT、成功的所需扫描以及受支持的标准化。 如果缺少UCT，代理可以在您批准确切的命令后将独立副本安装到项目中。 |

对于任一安装选项，如果通过项目的绑定装载或双向同步在同一签出中可以看到已安装的文件，则代理可以在主机上运行。 等待同步，然后再重新加载。

工作流会检测Warden、Cloud Docker、Markshust、其他Docker设置或普通Linux shell，并通过适当的包装器（如`warden shell --`）在该开发环境中运行Magento、Composer和UCT命令。 在主机上安装工作流文件不会授予在批准的开发环境之外运行项目操作的权限。

在&#x200B;**代理聊天中，而不是终端**&#x200B;中，运行：

```text
/upgrade-hop
```

第一次运行将启动评估阶段，该阶段为只读兼容性评估。 代理会要求您提供版本和目标版本，或推荐一个目标。 再次运行`/upgrade-hop`以便进行下一个阶段。 继续使用[使用情况并升级完整工作流程的工作流](usage.md)，或随时运行`/upgrade-help`以查看下一步。

您还可以用纯语言描述所需的内容，例如：“评估是否将此项目升级到Adobe Commerce 2.4.9。” 查看[自然语言提示](usage.md#use-natural-language-prompts)。

## 减少编辑器审批提示（可选）

您的编码代理或编辑器可以单独请求运行终端命令的权限。 要减少这些提示，请使用代理或编辑器权限设置为完全的只读命令配置批准。

以下示例使用Claude代码安装：

- `node .claude/scripts/assess_tools.mjs next-steps`
- `php -v`

对于GitHub Copilot，请在帮助程序路径中使用`.github/`而不是`.claude/`。

使`bin/magento --version`遵守每次运行的批准，因为它从签出及其依赖项执行PHP。

如果命令通过环境包装器运行，请将该包装器包含在其配置的模式中。 例如，将`"/^php -v$/"`替换为`"/^warden shell -c 'php -v'$/"`以匹配`warden shell -c 'php -v'`。 将直接在主机上运行的命令保留为未包装状态。

>[!NOTE]
>
>请勿广泛批准命令或打开允许全部选项。 将批准限制为完全的只读命令。 这些权限不会取代工具包工作流审批。

## 更新工具包

在安装CLI插件的相同位置（选项A的主机或选项B的容器）并以相同用户身份更新CLI插件：

```bash
aio plugins:update
```

低于1.0.9的插件版本会拒绝macOS主机，因此请在重新运行安装程序之前更新插件。

从该环境中的Commerce项目根目录中，重新运行安装程序并选择相同的代理：

```bash
aio commerce upgrade tools-setup
```

安装程序保留项目拥有的指令和状态，报告对托管文件的更改，并拒绝降级。 插件更新与更新项目安装的工作流是分开进行的。 更新插件后重新运行项目安装程序，然后重新启动或重新加载编码代理。

在恢复保留的安装之前，请停止现有的代理会话并查看工具包的[existing-install修复指南](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/security-migration.md)。 更新托管资产不会撤销先前授予的主机权限或删除所有旧版挂钩。

如果安装或更新失败，请参阅[疑难解答](troubleshooting.md)。

## 设置命令选项 {#setup-options}

将这些选项与`aio commerce upgrade tools-setup`一起使用以选择编码代理、项目目录或工具包版本。

| 选项 | 用途 |
| --- | --- |
| `--agent`, `-a` | Select `GitHub Copilot`或`Claude Code`。 如果省略，则提示。 |
| `--project`, `-p` | Select现有Commerce项目。 默认为当前目录。 |
| `--tools-version`, `-v` | Select是准确的工具包版本或npm标记。 默认为`latest`。 |

## 示例设置输出

以下示例显示了安装插件后GitHub Copilot和Claude Code的安装输出。 项目路径是占位符；版本号、包计数和时间因安装而异。

### GitHub Copilot

此示例展示了已完成的GitHub Copilot安装，包括复制的工作流文件和后续步骤。

```shell-session
aio commerce upgrade tools-setup

Adobe Commerce Upgrade Tools Setup

Working directory: /path/to/commerce/project
Which agent toolkit would you like to install into this project?
  1. Claude Code
  2. GitHub Copilot
Enter 1 or 2 (or a name) [1]: 2
Downloading @adobe/commerce-upgrade-toolkit@latest from npm...

added 45 packages in 1s
Downloaded toolkit v1.0.15 for GitHub Copilot
Installing toolkit in /path/to/commerce/project...

✅ Adobe Commerce Upgrade Toolkit (GitHub Copilot) setup complete

   Project:  /path/to/commerce/project

   Copied assets:
     - .github/commerce-upgrade-legal/LICENSE
     - .github/commerce-upgrade-legal/COPYRIGHT
     - .github/agents/
     - .github/skills/
     - .github/instructions/
     - .github/hooks/
     - .github/scripts/
     - .github/context/
     - .github/copilot-settings-notes.md
     - .github/copilot-instructions.md
     - docs/upgrade-workflow.md
     - docs/upgrade-runbook.md
     - .gitignore (updated)

   Next steps:
     1. Open the project in VS Code with GitHub Copilot Chat enabled.
     2. Run the upgrade-hop skill. It assesses your upgrade first (read-only), then plans, then analyses; run it again for each next phase.
     3. Run upgrade-hop-execute to implement fixes for the analysed hop; once all hops are complete it prepares the deploy runbook.
     4. Not sure what to do next? Run the upgrade-help skill anytime; see docs/upgrade-runbook.md and docs/upgrade-workflow.md.
     5. See .github/copilot-settings-notes.md for the Bash-permissions/hooks gaps Copilot cannot mechanically enforce.
   Security boundaries/repair: docs/security-migration.md (review before upgrades)
✅ Agent instruction files match toolkit v1.0.15 (github-copilot)

Commerce Upgrade Tools setup complete (v1.0.15)!
Project: /path/to/commerce/project
Agent: GitHub Copilot
Restart your coding agent, then run /upgrade-hop to begin.
```

### Claude码

此示例使用的项目已包含`CLAUDE.md`。 安装程序将保留现有文件。

```shell-session
aio commerce upgrade tools-setup

Adobe Commerce Upgrade Tools Setup

Working directory: /path/to/commerce/project
Which agent toolkit would you like to install into this project?
  1. Claude Code
  2. GitHub Copilot
Enter 1 or 2 (or a name) [1]: 1
Downloading @adobe/commerce-upgrade-toolkit@latest from npm...

added 45 packages in 3s
Downloaded toolkit v1.0.15 for Claude Code
Installing toolkit in /path/to/commerce/project...
  ℹ️  CLAUDE.md already exists — skipped (keeping existing).

✅ Adobe Commerce Upgrade Toolkit (Claude Code) setup complete

   Project:  /path/to/commerce/project

   Copied assets:
     - .claude/commerce-upgrade-legal/LICENSE
     - .claude/commerce-upgrade-legal/COPYRIGHT
     - .claude/commands/
     - .claude/agents/
     - .claude/skills/
     - .claude/guardrails/
     - .claude/hooks/
     - .claude/scripts/
     - .claude/context/
     - .claude/settings.json
     - .claude/settings.json
     - CLAUDE.md
     - docs/upgrade-workflow.md
     - docs/upgrade-runbook.md
     - .gitignore (updated)

   Next steps:
     1. Open the project in your terminal and run: claude
     2. Type /upgrade-hop. It assesses your upgrade first (read-only), then plans, then analyses; run it again for each next phase.
     3. Type /upgrade-hop-execute to implement fixes for the analysed hop; once all hops are complete it prepares the deploy runbook.
     4. Not sure what to do next? Type /upgrade-help anytime; see docs/upgrade-runbook.md and docs/upgrade-workflow.md.
   Security boundaries/repair: docs/security-migration.md (review before upgrades)
✅ Agent instruction files match toolkit v1.0.15 (claude-code)

Commerce Upgrade Tools setup complete (v1.0.15)!
Project: /path/to/commerce/project
Agent: Claude Code
Restart your coding agent, then run /upgrade-hop to begin.
```
