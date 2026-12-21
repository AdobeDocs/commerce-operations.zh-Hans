---
title: 使用Commerce升级工具包
description: 使用Commerce升级工具包评估兼容性、规划和分析升级跃点、执行批准的更改以及准备部署Runbook。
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
source-wordcount: '2134'
ht-degree: 0%
---
# 使用情况和升级工作流程

完成安装后，在编码代理中打开Commerce项目根。 这是包含`composer.json`和`bin/magento`的目录。 在代理聊天中运行slash命令，而不是在终端中运行。 当前代理会话协调工作流，因此您无需选择自定义代理。

该工具包提供了三个命令：

- `/upgrade-hop`运行只读阶段（评估、计划和分析）。
- `/upgrade-hop-execute`应用批准的更改并准备部署。
- `/upgrade-help`报告您的位置。

跃点是指从一个Commerce版本升级到下一个版本。

从`/upgrade-hop`开始。 单独查看和批准每个跃点，而不是将命令视为不经查看就运行的脚本。

## 命令引用

将`<version>`替换为您审查的目标版本。 请勿按字面输入尖括号或占位符。 方括号标记可选参数。

| 命令 | 用途 |
| --- | --- |
| `/upgrade-hop [version] [--require component=minimum]` | 每次运行运行一个只读阶段：**评估**，然后&#x200B;**计划**，然后&#x200B;**分析**。 裸机运行开始下一阶段并停止。 它会要求您提供版本和目标或推荐一个版本。 使用`--require mariadb=10.6`查找满足服务要求的最低版本。 |
| `/upgrade-hop-execute [version]` | 将单独批准的更改应用于一个跃点，并带有验证和安全关口。 使用`--task=ID`选择任务，或使用`--chunk=N`在区块中继续。 每个跃点完成之后，其&#x200B;**部署**&#x200B;阶段将生成准备情况检查以及人工操作的Runbook。 它不会部署。 |
| `/upgrade-help [topic]` | 只读指南。 显示升级的位置、确切的下一个命令，并回答操作方法问题，如`/upgrade-help approvals`或`/upgrade-help uct`。 |

裸机`/upgrade-hop`从不将一个阶段转入下一个阶段，`/upgrade-hop-execute`从不开始更改代码而不需要您的确认。 如果您不确定要运行什么，请使用`/upgrade-help`。

## 升级工作流

![升级工作流程图显示“评估”、“计划”、“分析”、“批准”、“执行”和“部署”阶段。](../../assets/upgrade-guide/commerce-upgrade-toolkit-workflow.svg)

1. **评估。** 运行`/upgrade-hop`。 确认本地或开发项目和环境、您的版本以及目标版本。

   该工具包生成了只读的HTML兼容性评估，该评估对每个区域&#x200B;**高**、**Medium**&#x200B;或&#x200B;**小**&#x200B;复杂性进行了评级。

1. **计划。** 再次运行`/upgrade-hop`。

   该工具包将评估转换为排序的任务列表，并写入升级状态。 Planning不授权对应用程序代码或依赖关系进行更改。

1. **分析。** 再次运行`/upgrade-hop`。

   该工具包收集[升级兼容性工具(UCT)](../upgrade-compatibility-tool/overview.md)调查结果并生成跳前报告。 当证据仍然匹配时，它会重用评估扫描。

1. **审阅并批准**&#x200B;跳前报告并解决所有阻止程序。

   然后批准您希望该工具包进行的每项更改。 阻止程序包括缺少的扫描结果和工具包中保留以供审阅的隔离结果。 有关帮助，请参阅[Commerce升级工具包疑难解答](troubleshooting.md)。 报告或任务列表不批准更改。

1. **执行并验证。** 运行`/upgrade-hop-execute`。 确认您当前有备份，并在工具包进行更改之前批准每个更改。

   在每次任务后重新运行`/upgrade-hop-execute`，直到工具包报告跃点已完成。 该工具包按依赖关系顺序对每个调用运行一个可运行任务，并验证每组任务和完成的跃点。

1. **如果需要，请重复。**

   如果该工具包无法直接升级到目标版本，则建议使用中间版本。 确认中间版本，然后完成该跃点的“通过执行进行评估”和“验证”阶段。 跳完成时，再次运行`/upgrade-hop`。 该工具包在评估阶段开始了一个新的阶段，并针对您的原始目标版本进行定位。 重复此步骤，直到工具包报告您的项目处于目标版本。 然后继续部署。

1. **部署。** 在您完成所有计划的跃点并解析或批准所有延迟项目后，运行`/upgrade-hop-execute`。

   该工具包将检查部署准备情况并创建部署Runbook。 它不会部署您的项目。 您可以批准并执行部署。

>[!NOTE]
>
>在每个跃点之前备份本地数据库和`app/etc/env.php`文件，包括加密密钥。 将备份保留在公共报告和源控件之外。 生产部署、基础架构更改和加密密钥操作仍由人工控制。

## 评估涵盖的内容

“评估”阶段是只读的。 它评估：

- **Adobe Commerce核心和平台** — 从项目的锁定文件中读取安装的版本。 该工具包会推荐一个目标，但如果没有您，则永远不会选择一个。
- **服务和PHP** — 目标版本所需的服务版本和PHP版本。
- **第三方扩展** — 每个扩展都使用Composer针对目标PHP平台进行解析。 该报告显示三个单独的列：**编辑器分辨率、Adobe Commerce (UCT)兼容性和PHP (PHPStan)兼容性**
- **修补程序和自定义项** — 对一次性目标版本树检查修补程序。

该评估运行一个UCT扫描（带有`--ignore-current-version-compatibility-issues`）。 如果安装的UCT不支持该选项，则工具包将改为运行基线和目标扫描对。

某些评估步骤仅写入`var/commerce-upgrade/`目录，并停止以等待您批准确切的命令。 查看[可能要求您审批](#approvals-you-may-be-asked-for)。

## 示例：评估、规划、分析和执行

在代理聊天中，从以下内容开始：

```text
/upgrade-hop
```

回答您的版本和目标提示，并查看评估报告。 假设您选择`2.4.9`作为目标。 再次运行`/upgrade-hop`以生成任务列表，并再次运行以进行分析：

```text
/upgrade-hop 2.4.9
```

版本是说明性的，而不是针对每个项目的推荐。 选择实际当前版本、环境、依赖项和已审核评估所支持的版本。

查看跳前报告并解决所有阻止程序，然后运行以下命令。 出现提示时，请先查看并批准每个确切的更改，然后工具包再将其应用：

```text
/upgrade-hop-execute 2.4.9
```

在以后运行时版本是可选的。 如果验证失败，则保持跳的不完整，解决故障，并通过执行关口恢复。 不要向前跳。

## 使用自然语言提示

通过在代理聊天中描述您想要的信息，可以推动整个升级。 GitHub Copilot从纯语言中选择匹配的技能。 在Claude代码中， slash命令是最可靠的触发器。 如果纯语言请求无法启动工作流，则使用该工作流。

每道审批门仍然适用。 纯语言请求&#x200B;**不是**&#x200B;审批。 备份、确切的更改、密钥轮换以及生产部署仍然是人工确认的步骤。 切勿在提示中包含凭据、密钥或令牌。

在你的第一封邮件中向座席提供全貌。 您提供的每个答案都是一个工程师不必停下来询问的问题：

```text
Assess upgrading this project to Adobe Commerce 2.4.9.
It is Adobe Commerce on cloud infrastructure, a local development checkout with no production access.
Read source only through the toolkit's controlled reader and never open auth.json, .env files,
env.php, or keys. If something cannot be read that way, mark it not assessed and keep going.
Run UCT in the project container if it is available. If it is missing, tell me the exact install
step and I will approve it.
```

如果您不确定目标，请要求获得推荐：“我想升级，但不知道是哪个版本。 推荐一个。”

### 简明扼要的历程

按顺序执行各个阶段。 每个提示都是一个示例。 使用您自己的措辞并将`2.4.9`替换为您的目标版本。

| 阶段 | 示例提示 | 工具包的作用 | 您所做的工作 |
| --- | --- | --- | --- |
| 评估 | `Assess upgrading to 2.4.9.` | `/upgrade-hop`创建对兼容性、服务、第三方模块和修补程序的只读HTML评估。 | 如果代理询问，请确认您的版本和目标版本。 |
| 计划 | `The assessment looks right. Build the task list.` | `/upgrade-hop`根据评估创建排序的任务列表。 它不授权任何内容。 | 查看列表。 |
| 分析 | `Continue with the upgrade.` | `/upgrade-hop`运行UCT分析，然后停止。 | 查看调查结果。 |
| 执行 | `The analysis looks good. Start the next task.` | `/upgrade-hop-execute`运行执行前检查，然后一次运行一个任务。 | 确认您的备份并批准每个确切的更改。 |
| 继续 | `Continue with the next task.` | `/upgrade-hop-execute`运行下一个可运行的任务。 | 批准每个确切更改。 |
| 部署 | `Everything is fixed. Prepare the deployment runbook.` | `/upgrade-hop-execute`运行准备情况检查并写入Runbook。 它不部署任何内容。 | 自行运行Runbook。 |

在任何时候，您都可以询问状态或答案，而无需更改任何内容：

| 示例提示 | 发生什么情况 |
| --- | --- |
| `Where do things stand, and what should I do next?` | `/upgrade-help`显示只读状态和确切的下一步骤。 |
| `Which third-party modules and patches will cause problems?` | 工程师从评估报告中回答。 没有东西运行。 |

### 其他您可以询问的事项

| 示例提示 | 开始的内容 |
| --- | --- |
| `Upgrade straight to 2.4.9. Tell me if that is not possible.` | 直接路径。 只有在路径被阻止或目标被取消发布时，代理才会询问一次（带有证据）。 |
| `Our MariaDB is too old. What is the smallest upgrade that gets us to 10.6 or later?` | `/upgrade-hop --require mariadb=10.6` |
| `How do I approve a sensitive change?` | `/upgrade-help approvals` |
| `How do I set up UCT?` | `/upgrade-help uct` |

### 代理停止询问时

仅回复决定。 例如，如果代理询问如何读取源文件：

```text
Use the controlled reader for reviewed source paths, no secrets. Mark anything unreadable as not
assessed and continue.
```

声明项目是本地实例，告知代理没有生产访问权限，但不会替换已验证的读取排除项，因此工具包仍可以询问。 无法完成的步骤在报表中显示为&#x200B;**未评估**、**未知**&#x200B;或&#x200B;**已阻止**。 它永远不会被报告为通过。

## 可能会要求您进行审批

工具包在敏感步骤之前停止等待批准。 您可以批准确切的命令，也可以每次更改。

| 停止 | 原因 | 如果您拒绝 |
| --- | --- | --- |
| 例程运行通知 | 标识运行的本地或开发实例、版本对和例程命令。 无需响应。 | 不适用。 如果工具包检测到生产信号，它将停止。 需要单独审批的操作在获得批准之前仍会被阻止。 |
| 安装UCT（仅当缺少UCT时） | 在`var/commerce-upgrade/uct-standalone`中安装独立副本。 代理随后会检查安装。 | 暂停或继续不完整，UCT显示为&#x200B;**未评估**。 |
| 补片旱地树 | 运行两个用于构建一次性目标版本树的编辑器命令。 | 修补程序行保持&#x200B;**未评估**。 |
| 第三方解决方案 | 针对目标PHP平台运行编辑器解析。 | 第三方编辑器列保持&#x200B;**未评估**。 |
| PHP兼容性工具 | 仅在`var/commerce-upgrade/tools/phpstan/`中安装PHPStan。 项目编辑器文件保持不变。 | PHP兼容性保持&#x200B;**未评估**。 |
| 确切更改 | 每项提议的更改均单独获得批准。 | 未应用更改。 |
| 敏感更改 | 安全敏感代码需要键入批准。 请参阅以下段落。 | 已阻止更改。 |

在首次运行之前安装UCT一次，该停止将在以后运行时消失。

对于敏感更改，在您自己的终端中运行批准命令（如提示符所示），然后键入完整的短语`APPROVE`，后跟它显示的12个字符的代码，例如`APPROVE 3fa9c0b17d2e`。 仅键入`APPROVE`被拒绝。 运行`/upgrade-help approvals`以了解确切步骤。

受控读取器阻止已知的凭据路径，包括`auth.json`、`.env`文件和`env.php`。 其排除项不适用于本机代理工具或外壳命令。 在使用本机文件工具之前，请使用已审核的无密码快照并验证主机读取排除项。 请参阅升级工具包GitHub源存储库中的[工具包安全指南](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/security-migration.md)。 将备份引用记录为存储库外部的路径，或记录为URI、`vault:` ID或`ticket:` ID。 绝不要包含凭据。

## 不进行实时发现的计划

如果本地或开发环境、源访问或发现范围尚未获得批准或可用，请在代理聊天中请求&#x200B;**临时路线图 — 未授权执行**。 提供当前的Commerce版本、版本和所需的目标（如果已知）。 您可以暂时将未解析的输入标记为未知或跳过它们。

临时回应将已知事实与提案分开，并列出了未知情况、受阻行动、缺少证据或批准以及后续步骤。 它使用提供的非机密事实和允许的公开文件。 它不会检查未审核的签出、运行项目命令或在没有获得所需批准的情况下写入项目状态和报告。 缺少版本证据会生成未版本化的核对清单，而不是虚构的升级跃点。

要继续实时发现，请确认确切的本地实例或开发实例没有生产凭据或访问权限。 在受影响的操作继续之前，查看例行运行通知并响应任何单独的批准请求。 在规划之前审查评估结果。 以前提供的事实不会替换所需的审批。

## 报告及其使用方式

“评估”、“计划”和“分析”阶段写入项目中的工具包状态和报告，而不修改应用程序代码或依赖关系。

| Stage | 输出 | 审核焦点 |
| --- | --- | --- |
| 评估 | 只读HTML兼容性评估，在`.claude/reports/`或`.github/reports/`中保存为`upgrade-assessment-{date}.html` | 兼容性发现、复杂性评级、第三方和修补程序状态、服务、限制以及所需的客户端输入。 |
| 计划 | 升级状态在`.claude/context/`或`.github/context/`中保存为`upgrade-state.md`，升级路线图保存为`output/upgrade-roadmap-{date}.html` | 任务顺序、环境假设和风险。 |
| 分析 | 跳前报告 | 针对一个目标的调查结果、建议工作、决策、风险和阻断因素。 |
| 执行 | 跳后报告和更新进度 | 应用的更改、验证结果和剩余工作。 完成操作需要通过验证。 |
| 部署 | 就绪性判定和部署Runbook | 就绪拦截器和人工操作的部署说明。 |

报告是Commerce项目中的自包含本地文件。 创建或审阅报告不会授权进行更改。 当前代理会话运行已批准的扫描和标准化，文档代理将构成报告。 该评估仅在HTML中可用。

该工具包还在`.commerce-upgrade/audit-log.jsonl`处记录审核日志。 它包含路径和哈希，而不是源代码。 临时工作文件存储在`var/commerce-upgrade/`中。

报告生成过程不会清除扫描、隔离、验证或部署审批审核。 请勿在捕获或发布失败后重用过时的报表。 请勿手动编辑`upgrade-state.md`。

## 继续已中断的升级

运行`/upgrade-help`以确定当前阶段和下一个命令，然后运行该命令以继续。 要评估、计划或分析，请使用`/upgrade-hop`。 对于执行，请使用`/upgrade-hop-execute <version>`。 在执行期间，使用`--chunk=N`在特定区块继续执行，或使用`--task=ID`选择任务。 工具包不允许跳过未完成的依赖项。

## 准备部署

完成并验证所有批准的跃点后，运行：

```text
/upgrade-hop-execute
```

部署阶段检查部署准备情况。 审查就绪阻止程序并解决它们，然后再继续。 生成的runbook支持人工操作的部署；此命令不部署应用程序。

## 进一步的指导

- [已知限制和注意事项](limitations.md)
- [故障排除](troubleshooting.md)
- [升级Runbook](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/upgrade-runbook.md)
- [详细的工具包工作流程和证据门示意图](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/upgrade-workflow.md)
