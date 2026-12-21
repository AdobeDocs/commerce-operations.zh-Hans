---
title: Commerce升级工具包故障排除
description: 解决Commerce Upgrade Toolkit安装、开发环境、UCT捕获、标准化和中断更新问题。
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
source-git-commit: 9e9d39d6578dfa0d72f54bbd1d124a283857ddcb
workflow-type: tm+mt
source-wordcount: '1624'
ht-degree: 0%
---
# 故障排除

在重新启动工作流之前解决报告的错误。 失败的设置、扫描或标准化不是成功的评估，不能用过时的报告替换。

## 安装和环境问题

主机计算机上安装的工具在Docker容器中不可用，为某个用户安装的工具对另一个用户不可用。 在用于设置的同一环境中以同一用户身份运行每项检查：

如果您在容器中运行安装程序，请在该容器中运行检查。

如果在主机上运行安装程序，请在同一主机终端、macOS、Linux或[!DNL Windows Subsystem for Linux] (WSL)中运行检查。

| 症状 | 恢复 |
| --- | --- |
| Docker中的`aio: command not found` | 为容器的开发用户安装Adobe I/O CLI，并将`$HOME/.local/bin`添加到`PATH`。 主机安装不会将其安装在容器中。 |
| 重新创建容器后，CLI或插件消失 | 保留开发用户的主页，或使用环境支持的配置在开发映像中安装工具。 否则，请重新安装。 |
| npm报告`EACCES` | 使用[安装](installation.md)中描述的用户拥有的安装前缀。 要求环境维护者解决不正确的主页或缓存所有权问题。 不要以根用户身份运行安装程序。 |
| Node.js缺失或早于22 | 在运行安装程序的环境中将Node.js更新到版本22或更高版本。 对于主机设置，请更新主机或WSL Shell中的Node.js，然后运行`node --version`。 对于容器设置，请更新开发图像，重新创建并重新输入容器，然后运行`node --version`。 如果您使用[!DNL Warden]，请参阅[在管理员中更新Node.js](#update-nodejs-in-warden)。<br>主机运行时更改不会更新容器。 |
| 无法识别安装命令 | 为同一用户安装或更新`@adobe/commerce-upgrade-toolkit`。 然后运行`aio commerce upgrade tools-setup --help`以确认该命令可用。 您不需要单独的[!DNL Commerce] CLI插件。 |
| 设置报告macOS不受支持 | 低于1.0.9的插件版本不支持macOS主机。 运行`aio plugins:update`以更新插件，然后再次运行安装命令。 |
| `getaddrinfo ENOTFOUND registry.npmjs.org`或其他网络错误 | 环境无法访问npm注册表。 如果您在容器中进行设置，请改为从主机终端运行设置。 |
| npm下载返回`403`或`404` | 检查注册表和包的可用性。 如果您配置的包访问需要身份验证，请使用适当的npm权限。 从不提交凭据。 |
| 安装程序报告项目路径不能用于受保护文件的写入 | 路径或父目录包含符号链接，或者文件系统不支持受保护的写入。 使用实际路径（例如，`cd -P /path/to/project`）、将项目移动到本地卷，或者使用工具包的[临时Linux容器回退](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md#fallback-temporary-linux-container)。 不支持本机Windows安装程序。 使用WSL。 |
| 已报告`node`、`php`或扫描程序不可用，如`scanner-unavailable`或`php-tokenizer-unavailable` | 工具不在运行工具包帮助程序的shell的`PATH`上。 随Homebrew安装的工具位于`/opt/homebrew/bin` (Apple Silicon)或`/usr/local/bin`用于英特尔Mac。 将目录添加到`PATH`并重新运行。 该工具包报告搜索的`PATH`，但从未运行它在其他位置找到的副本。 |
| `composer.json`或`bin/magento`缺失 | 更改为Commerce项目的根目录。 对于主机设置，请使用项目在主机上的路径。 对于容器设置，请使用将项目装入开发容器的路径。 |
| 代理看不到已安装的工作流 | 验证绑定装载或双向同步是否公开相同的签出。 等待同步，然后重新启动或重新加载代理会话。 |

## 更新典狱长中的Node.js

要在[!DNL Warden]环境中更新Node.js，请执行以下操作：

1. 在项目`.env`文件中设置`NODE_VERSION=22`。
1. 运行`warden env up -d`。
1. 运行`warden shell`以重新输入容器。
1. 运行`node --version`以确认版本。

有关详细信息，请参阅[工具包安装指南](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md#nodejs-and-user-permissions)。 对于其他图像，请按照开发环境的图像自定义说明进行操作。

## 升级兼容性工具和兼容性证据

将缺少的升级兼容性工具(UCT)可执行文件与失败的扫描或不受支持的报表格式区分开来。 这些需要不同的恢复操作。

| 症状 | 恢复 |
| --- | --- |
| 缺少UCT | Commerce升级工具包首先会检查注册的Magento、Composer，并检查独立的可执行文件。 工具包安装程序不安装UCT，但在您批准确切命令后，代理可以在`var/commerce-upgrade/uct-standalone`中安装独立副本。 项目中的编辑器更改仍由人工运行。 |
| UCT捕获为空，或捕获路径已更改 | 主机和容器之间可能未共享项目目录。 请勿重试同一捕获。 批准独立运行程序。 仅当映像具有兼容的PHP和Node.js并且启动程序限制时，才使用`--from-container <php container>`。 否则，请使用专用流道图像。 |
| 未找到UCT运行程序图像 | 跑步者从不拉图片。 使用`--image <local image>`选择已可用的兼容映像，或通过遵循`uct-install`技能构建专用运行程序映像。 |
| UCT报告不可用、无效或过时 | 在代理聊天中，运行`/upgrade-hop --phase=assess --rescan`进行评估或运行`/upgrade-hop --phase=analyze --rescan`进行跳前报告。 仅当报表格式正确并且与当前证据匹配时，报表才计算。 |
| UCT显示&#x200B;**未尝试** | 未运行UCT探测器。 批准UCT安装或捕获步骤，或选择&#x200B;**继续未完成**&#x200B;选项。 |
| 云中继版本与已安装的产品版本不同 | 这是信息性的(`versionDivergence`)，不是阻止程序。 工具包从锁定文件中读取已安装的版本。 |
| UCT探测或扫描失败 | 解决报告的PHP、环境、访问或配置错误。 重新运行已批准的命令，并验证目标版本的捕获是否成功。 |
| 扫描成功，但标准化拒绝模式或诊断 | 将捕获保留为仅供审核的证据。 需要人工检查、消毒的夹具和适配器支持。 重新安装UCT不是解决办法。 |
| 调查结果已隔离 | 作为人格检查拦截器保持可见。 请勿将隔离视为干净扫描或清除其计数。 |
| PHP或UCT显示为未评估 | 回顾所述原因和人力跟进。 明确不完整的报告不授权补救。 |
| 评估中缺少基线或目标证据 | 解决捕获问题，然后在代理聊天中运行`/upgrade-hop --phase=assess --rescan`。 为了保持完整性，必需捕获和支持的规范化。 |
| 第三方行或修补行显示&#x200B;**未评估** | 查看受影响行的原因和跟进信息。 在代理聊天中运行`/upgrade-hop --phase=assess`并批准缺少的步骤，或执行所述的人运行操作。 |

选择&#x200B;**手动安装或修复**、**继续未完成**&#x200B;或在所需的证据不可用时&#x200B;**停止**。 人工运行修复后，代理程序会重新探测可执行文件。 确认安装了工具并不能证明扫描成功。

## 安全审核和批准

| 症状 | 恢复 |
| --- | --- |
| 关口报告`review-missing` | 首先为确切的计划运行`review_change_plan.py review`。 对计划或写入策略的任何更改都需要进行新的审查。 |
| 发现结果标记为预先存在(`baseline`)，因此不会阻止 | 该发现存在于更改之前的相同行中。 按照其审核后的更改对其进行修复。 新代码或编辑后的代码和关键查找结果始终阻止。 |
| PHPCS或PHPUnit报告为未安装 | 缺少的工具永远不会计为已通过。 批准开发依赖项安装，或记录带有原因的`not-applicable: tool not installed`。 |
| 敏感更改在等待审批时被阻止 | 在您自己的终端中运行提示中显示的批准命令，并键入完整的短语，如`APPROVE 3fa9c0b17d2e`。 仅键入`APPROVE`被拒绝。 运行`/upgrade-help approvals`以了解这些步骤。 |
| `state-validate`报告项目中的备份引用 | 将备份记录为存储库之外的绝对路径，或者记录为URI、`vault:` ID或`ticket:` ID。 不包括凭据。 |
| 必须删除`m2-hotfixes/`中的修补程序修补程序 | 没有代理角色可以编辑该目录。 自行运行列出的命令。 |
| 您不确定下一步要运行哪个命令 | 运行`/upgrade-help`。 它是只读的，显示当前阶段和确切的下一个命令。 |

## 文档研究失败

如果官方文档提取返回HTTP `404`，则工具包记录`http-not-found`。 这不同于`401`或`403`访问错误。 只有在验证链接的替换页面后，才会将错误路径`404`视为此类路径。 文档提取缺口不会阻止独立批准的UCT工作。

如果官方文档获取返回HTTP `403`，则受控的curl回退将验证TLS和重定向。 如果同样失败，请使用安装的已审阅浏览器或手动文档备用。 请勿禁用TLS验证，或将失败的获取视为已验证的证据。

## 缺少输入或批准而阻止了评估或规划

请求[临时路线图](usage.md#planning-without-live-discovery)并提供已知的非机密版本和版本详细信息。 将不确定值保留为未知而非猜测。 响应可识别被阻止的操作及其所需的证据或批准，而无需运行项目命令或进行未经授权的写入。

在实时发现或扫描之前，请确认确切的本地或开发环境，查看例行运行通知，并响应任何单独的批准请求。 请勿删除安全说明或授予总外壳访问权限以绕过阻止程序。 如果没有所需的UCT证据，请明确选择是否继续进行不完整的评估。 这一选择并不授权执行。

## 更新或发布中断

发布后出错并不意味着文件未发生更改。 停止受影响的代理和设置会话。 在重试之前检查已查看的工作区。 请勿自动回滚用户更改，重新创建缺失的标记，或使用混合或过时的报表。

对于保留的安装和中断的旧版清理，请遵循工具包的[existing-install修复指南](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/security-migration.md#repair-an-existing-installation-before-resuming-upgrades)。 恢复需要审查具体的项目、环境和影响。 不要仅因为锁定已过期或包含不熟悉的进程标识符而删除该锁定。

## 获取帮助

[工具包存储库](https://github.com/adobe/commerce-upgrade-toolkit/issues)中报告可复制、非敏感的工具包问题。 包括工具包版本、编码代理、开发外壳内的操作系统、运行时版本以及失败步骤的净化说明。

不要附加客户源、原始捕获、密码或机密配置。 使用[Adobe的安全报表通道](https://helpx.adobe.com/cn/security/alertus.html)查找可疑漏洞。
