---
title: Commerce升级工具包限制和注意事项
description: 在使用Commerce升级工具包之前，请了解平台支持、UCT证据要求、数据处理和人为控制的操作。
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
source-git-commit: bf09fae20ab7661a43514c4d1a5d2fff1d1715bb
workflow-type: tm+mt
source-wordcount: '1122'
ht-degree: 0%
---
# 已知限制和注意事项

在[安装](installation.md)或[开始升级](usage.md)之前查看这些边界。 该工具包有助于开发人员。 它不会认证兼容性、取代人工审查或自动化生产部署。

## 支持的范围

- Commerce升级工具包可帮助您将云基础架构(PaaS)上的现有Adobe Commerce项目从一个Adobe Commerce版本升级到另一个版本。 它不是Adobe Commerce as a Cloud Service (SaaS)扩展开发的工具。
- 安装程序需要Node.js 22或更高版本以及可写的Commerce签出。 它可以在Linux上、macOS上或通过Windows Subsystem for Linux (WSL)在Windows上运行。 不支持本机Windows安装程序。 您可以从主机终端或项目的Linux开发容器中运行安装程序。
- 在macOS上，安装程序依赖于基于inode的`/.vol` (volfs)路径。 如果项目位于这些路径无法解析的网络或外部卷上，则安装程序会因错误而停止，而不是使用不安全的回退。 使用[工具包安装指南](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md#fallback-temporary-linux-container)中描述的本地卷或临时Linux容器回退。
- 项目路径及其父目录不得包含符号链接。 在macOS上，`/var`、`/tmp`和`/etc`等系统路径是符号链接。 使用`cd -P`解析实际路径。
- 低于1.0.9的插件版本会拒绝macOS主机。
- 证据发布还需要受支持的文件系统功能，包括目录相关操作和目录同步。 不支持的功能会阻止工作流，而不是使用不安全的回退功能。
- macOS支持没有进行独立的安全审查，在断电后的文件同步持久性比Linux上弱。
- 仅使用没有生产访问权限或凭据的本地或开发环境。 不要以根用户身份运行安装程序。

## 兼容性证据

完整的评估需要有效的UCT 、成功的必需捕获以及受支持的标准化。 `/upgrade-hop`的评估阶段运行一个带有`--ignore-current-version-compatibility-issues`的UCT扫描，如果安装的UCT不支持该选项，则运行基线和目标扫描对。 版本探测、安装、任务列表或生成的报告不是已完成的扫描。

第三方扩展和修补行取决于单独批准的步骤。 如果拒绝编辑器分辨率或修补程序试运行树，则受影响的行显示&#x200B;**未评估**。 PHP兼容性使用PHPStan作为目标PHP版本；Magento2 PHPCS是一个修正入口，而不是PHP兼容性扫描程序。

当前的规范化程序适配器涵盖了记录的`MC-43`方法移除和`W-083`类弃用诊断。 其他架构或诊断需要人工审查和夹具支持的适配器支持。 隔离的记录仍被计入阻止程序，而不是健康证明。 使用其他工具包版本时，请查看工具包的[当前安全指南](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/security-migration.md)。

如果未运行UCT，则报告显示&#x200B;**UCT：未尝试**，而不是失败。 不完整的报告必须将不可用的证据识别为&#x200B;**未评估**，将不可用的计数保留为`null`而不是零，并保留已知的隔离阻止程序。 失败或不支持的证据不会标记已分析、完成或准备执行的跃点。

## 审批和人工控制的操作

- 在分析之前查看环境、评估、下一个目标和扫描范围。 该工具包会推荐一个目标，但不会为您选择一个。
- 在执行之前单独批准确切更改。 无论是报表还是之前的规划批准，都不会授予应用修复的权限。 纯语言请求不是批准。 敏感更改需要您自己输入键入的`APPROVE`短语。
- 在每个跃点之前备份本地数据库和`app/etc/env.php`文件，包括加密密钥。
- 核心和供应商更改会进行标记，不作为自动修正应用。 前端分析会生成审核核对清单，而不是自动编辑主题。
- 生产部署、基础架构更改和加密密钥操作仍由人工控制。
- 在分析下一个跳之前，完成并验证一个已批准的跳。 `/upgrade-hop-execute`的部署阶段需要已完成的跃点以及已解决或已注销的延迟项。

## 安全门和源分析

- 安全门使用[!DNL Semgrep]规则扫描提议的代码更改。 这些规则与代码模式匹配，因此它们不会检测到以下内容：

  - 跨文件流动的数据。
  - GraphQL或仅限SOAP的声明上缺少访问控制检查。
  - 缺少`ADMIN_RESOURCE`。

  工具包未设置[!DNL Psalm]污点分析，该分析通过代码跟踪不受信任的输入。 若要使用它，请自行配置[!DNL Psalm]。 请参阅Psalm[&#128279;](https://psalm.dev/docs/security_analysis/)中的安全性分析。

- 门会扫描建议的文件，而不是周围的项目。 缺少的扫描仪、PHPCS或PHPUnit永远不会计为已通过。
- 在更改之前在相同行上已经存在的调查结果将显示为预先存在，并且不会阻止不相关的编辑。 新代码或已编辑的代码始终处于选中状态。
- 审批记录存储在项目中。 门会拒绝不完整的记录，但无法证明是人类键入了这些记录。 使代理的写入权限远离安全闸记录。
- 该工具包不提供MCP服务器。 它直接读取和搜索项目文件。 检查您自己的全局和IDE MCP设置，因为工具包从不读取或更改主目录配置。

## Docker环境中的开发人员凭据

Warden、Markshust和DDEV可以将主机编辑器`auth.json`和转发的SSH代理装载到PHP容器中。 这些是开发凭据。 从技术上讲，在容器中运行的代码（如UCT、PHPCS、PHPUnit和Composer插件）可以到达它们。 该工具包从不读取、列出或打印这些装载，并且使用固定的只读编辑器查询。

使用本地或开发实例，并将支持生产的密钥排除在转发给它的SSH代理之外。 如果不能接受此风险，请使用[升级Runbook](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/upgrade-runbook.md)自行运行这些步骤。

## 数据处理和报告

报告是Commerce项目中的本地文件，而不是托管的评估服务。 在共享它们或将它们添加到源代码管理之前查看它们的内容。 将客户代码、凭据、个人数据、原始捕获和机密配置排除在公共问题和文档之外。

评估报告仅限HTML。 PDF或DOCX的转换需要人工操作。 该工具包还在`.commerce-upgrade/audit-log.jsonl`中记录路径和哈希的审核日志，从不记录源代码。 成功的扫描和报告不会建立安全性、兼容性或生产就绪性。

文件发布不是跨所有对象的事务。 写入某些文件后可能会发生故障。 检查工作区并遵循[恢复指南](troubleshooting.md#interrupted-updates-or-publication)，而不是使用混合或过时的证据。

## 许可和支持

此工具包在[Apache-2.0](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/LICENSE)下获得许可。 其许可证不涵盖Adobe Commerce或外部AI服务，也不建立托管服务条款或支持承诺。

请参阅[toolkit存储库](https://github.com/adobe/commerce-upgrade-toolkit)以了解当前行为和特定于发行版的指导。
