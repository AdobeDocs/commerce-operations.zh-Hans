---
title: Commerce升级工具包概述
description: 了解Commerce升级工具包如何帮助开发人员规划、评估和执行带有GitHub Copilot或Claude Code的已批准Adobe Commerce升级。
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
source-git-commit: ee6180bc29be3220f876ce72a1007833e2fa816f
workflow-type: tm+mt
source-wordcount: '951'
ht-degree: 0%
---
# Commerce升级工具包

>[!NOTE]
>
>Commerce升级工具包当前提供测试版版本。 在正式发布之前，功能、命令和行为可能会发生变化。

Commerce升级工具包提供了在云基础架构(PaaS)上升级Adobe Commerce的AI引导式、开发人员批准的工作流。 使用GitHub Copilot或Claude代码评估兼容性、规划升级步骤、审查建议的更改并准备部署Runbook。

Commerce升级工具包使用[升级兼容性工具](../upgrade-compatibility-tool/overview.md) (UCT)评估您的项目，然后指导您完成升级计划和应用。

该工具包可与现有的本地或开发Commerce签出配合使用。 它支持版本升级，而不是Adobe Commerce as a Cloud Service (SaaS)的扩展开发。

>[!NOTE]
>
>开始升级之前，请备份本地数据库和`app/etc/env.php`文件。 在没有生产访问权限或凭据的本地或开发环境中使用该工具包。 人工智能生成的计划、报告和成功的扫描不能证明兼容性或生产就绪性。 在执行之前，审阅并批准环境、升级计划和确切更改。

## 本指南面向谁？

本指南面向在云基础架构上维护Adobe Commerce并熟悉编辑器、Commerce命令行工具及其项目的开发环境的开发人员和集成人员。

## 工具包提供的内容

| 功能 | 描述 |
| --- | --- |
| 兼容性评估 | `/upgrade-hop`的第一阶段。 生成对核心、服务、PHP、第三方扩展和修补程序兼容性的只读HTML评估，并带有高、Medium或小复杂性评级。 |
| 升级计划 | 将评估转换为有序的依赖关系感知任务列表和升级路线图。 计划不授权任何内容。 |
| 跳数分析 | 收集目标的升级兼容性工具(UCT)调查结果，对它们进行分类，并生成包含风险和阻止程序的跳前报告。 |
| 批准的执行 | 使用`/upgrade-hop-execute`一次应用一个单独批准的更改，验证更改并记录结果。 |
| 部署准备 | `/upgrade-hop-execute`的最后阶段。 检查准备情况并生成人工操作的部署Runbook。 工具包无法部署。 |
| 状态和帮助 | `/upgrade-help`显示您的升级进展、确切的下一个命令并回答操作方法问题。 它是只读的。 |
| 服务要求升级 | `/upgrade-hop --require mariadb=10.6`查找满足服务要求的最低版本。 |
| 安全门 | 在应用人工智能生成的代码更改之前扫描这些更改，并需要键入的人工审批以进行敏感更改。 |

## 工具包与UCT的关系

[升级兼容性工具](../upgrade-compatibility-tool/overview.md) (UCT)针对目标Commerce版本分析已安装的模块和核心代码。 Commerce升级工具包使用UCT证据作为更广泛的评估、分析和验证工作流程的一部分。 它不会取代UCT。

Toolkit安装程序不安装UCT。 如果评估运行时缺少UCT，代理可以将独立副本安装到项目的`var/commerce-upgrade/uct-standalone`目录中，但只有在您批准确切的命令之后。

完整的兼容性评估需要有效的UCT可执行文件、成功的所需扫描以及受支持的捕获结果的标准化。 计划阶段生成的任务列表不是兼容性评估。 请参阅[已知限制](limitations.md#compatibility-evidence)。

## 关键术语 {#key-terms}

| 术语 | 定义 |
|---|---|
| 跳 | 从当前[!DNL Commerce]版本升级到工具包适用的下一个版本。 一个阶段包括评估、规划、分析、批准、执行和验证。 |
| 中间版本 | 当前版本与目标版本之间的版本。 如果无法直接升级，则可以确认中间版本，并且工具包会先完成一个跃点。 |
| 扫描结果 | 工具包读取的[升级兼容性工具](../upgrade-compatibility-tool/overview.md) (UCT)的输出以评估您的项目。 |
| 隔离的发现 | 扫描发现工具包因无法自动分类而将其搁置。 在继续之前必须对其进行检查。 |
| 区块 | 工具包一起验证的一组相关任务。 使用`--chunk=N`在特定区块继续。 |
| 延期项目 | 将任务推迟到以后的跃点或部署后的跃点。 在部署之前解决或批准所有延期项目。 |
| 部署Runbook | 您的团队在部署升级的项目时遵循的分步指南。 该工具包将创建Runbook，但不部署您的项目。 |

## 快速入门

1. 查看先决条件，并[从主机终端（macOS、Linux或WSL）或Linux开发容器中安装工具包](installation.md)。
1. 在GitHub Copilot或Claude代码中打开相同的Commerce签出。
1. 在代理聊天中运行`/upgrade-hop`。 第一次运行从只读兼容性评估开始。 为每个下一阶段再次运行它：计划，分析。
1. 在运行`/upgrade-hop-execute`以应用批准的更改之前查看结果。

有关命令、示例、自然语言提示和工作流图，请参阅[用法和升级工作流](usage.md)。

如果实时发现尚未获得批准或不可用，`/upgrade-hop`可以在聊天中通过已知的非机密输入提供临时路线图。 如果没有所需的批准，它就不会运行项目命令或写入项目状态。 临时路线图无权执行升级。 查看[不进行实时发现的计划](usage.md#planning-without-live-discovery)。

## 此部分中的指南

| 指南 | 描述 |
| --- | --- |
| [安装和设置](installation.md) | 开发环境要求、CLI安装、代理程序设置、验证和更新。 |
| [使用和升级工作流](usage.md) | 评估、规划、跳跃分析、批准的执行、自然语言提示、批准、报告和部署准备。 |
| [疑难解答](troubleshooting.md) | 安装、环境、 UCT证据和中断更新恢复。 |
| [已知限制和注意事项](limitations.md) | 平台边界、不完整的评估、批准、数据处理和人为控制的操作。 |

## 资源和反馈

- [Commerce Upgrade Toolkit存储库](https://github.com/adobe/commerce-upgrade-toolkit)
- [Commerce升级过程概述](../overview.md)
- [升级Runbook](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/upgrade-runbook.md)
- [工具包安装指南](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md)
- [报告工具包问题](https://github.com/adobe/commerce-upgrade-toolkit/issues)

请勿在公开问题中包含客户代码、凭据、个人数据或机密资料。 通过[Adobe的安全报告渠道](https://helpx.adobe.com/cn/security/alertus.html)报告可疑的漏洞。
