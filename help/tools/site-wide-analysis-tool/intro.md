---
title: '[!DNL Site-Wide Analysis Tool]'
description: 了解 [!DNL Site-Wide Analysis] 工具、其用途、安装过程以及如何获取访问权限
exl-id: 32774040-d322-43d6-9c26-c340a0ab58a9
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 10f9c85ddd73e1ddb8e24c709c4587ad41d3712f
workflow-type: tm+mt
source-wordcount: '653'
ht-degree: 2%
---
# [!DNL Site-Wide Analysis Tool]

>[!IMPORTANT]
>
>自2024年4月23日起，所有Adobe Commerce本地客户都将停用[!DNL Site-Wide Analysis Tool]。

本指南提供了[!DNL Site-Wide Analysis Tool]的整体概述。 它介绍了安装的使用和分步说明，以及如何访问该工具。

## [!DNL Site-Wide Analysis Tool]是什么？

[!DNL Site-Wide Analysis Tool]是一个主动式自助服务工具和中央存储库，其中包含详细的系统分析和建议，以确保Adobe Commerce安装的安全性和可操作性。 它提供全天候的实时性能监控、报告和建议，以发现潜在问题并更好地了解站点运行状况、安全性和应用程序配置。 它有助于缩短解决时间并提高站点稳定性和性能。

>[!NOTE]
>
>应用推荐后，可能需要几天时间才能在站点范围分析工具功能板或生成的报告中更新该推荐。
>
>[!DNL Site-Wide Analysis Tool]报告系统级别的数据。 有关Adobe Commerce产品、销售、营销和其他商业应用程序数据的报表，请参阅[Adobe Commerce报表](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/start/reporting/reports-menu)。

![站点范围分析工具仪表板](../../assets/tools/swat-dashboard.png){width="700" zoomable="yes"}

观看此[简介视频](https://www.youtube.com/watch?v=KW2R8ki_RG4)以了解更多信息。

## 工具概述

- **仪表板**
  - 显示系统的整体运行状况，包括检测到的问题的通知以及按优先级列出的特定建议。<br>
    它还包含一个历史图表，用于跟踪网站运行状况随时间的变化。
  - 显示提供指向以下资源的链接的&#x200B;**[!UICONTROL Security Center Widget]**：
    - [符合 [!DNL end of life (EOL)]的技术 [!DNL Stack] 版本合规性](/help/installation/system-requirements.md)
    - [Adobe安全公告](https://www.adobe.com/trust/security/bulletins-and-advisories.html)
    - [来自 [!DNL Security Scan Tool]的建议](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/systems/security/security-scan)
    - [[!DNL Site-Wide Analysis Tool]最佳实践安全建议](/help/tools/site-wide-analysis-tool/recommendations.md)

- **信息** — 提供客户联系信息和当前票证的摘要，以及有关每个已安装的Adobe Commerce产品的详细信息。

- **建议** — 提供[SWAT健康指数分数](swat-health-index.md)以跟踪网站健康状况，并根据最佳实践列出建议，以解决在您的网站上检测到的问题：
  - 对于需要更新基础结构的更改，请提交支持请求。
  - 对于需要更新应用程序的更改，请自行进行更改。
  - 对于需要手动干预的更改（如[代码部署](https://experienceleague.adobe.com/zh-hans/docs/commerce-on-cloud/user-guide/architecture/pro-develop-deploy-workflow#deployment-workflow)），请向系统管理员或开发人员寻求帮助。

- **异常** — 列出由异常条件引起的应用程序引发的错误，并且没有错误处理程序。

- **扩展** — 列出所有第三方扩展和第三方库。

- **修补程序** — 与[!DNL Quality Patches Tool]集成，它提供特定于您的Adobe Commerce实例的所有可用修补程序的列表。

## 与其他Adobe Commerce支持工具的集成

在一个位置查看有关您网站的重要见解。 [!DNL Site-Wide Analysis Tool]允许您从[!UICONTROL Security Center Widget]、[!DNL Upgrade Compatibility Tool]和[!DNL Managed Alerts]直接访问和获取信息。

- **[!UICONTROL Security Center Widget]** — 显示网站的安全分析。<br>
安全信息包括[技术 [!DNL Stack] 版本符合性 [!DNL end of life (EOL)]](/help/installation/system-requirements.md), [Adobe Security Bulletin](https://www.adobe.com/trust/security/bulletins-and-advisories.html), [Recommendations from the [!DNL Security Scan Tool]](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/systems/security/security-scan), and [[!DNL Site-Wide Analysis Tool] 最佳实践安全建议](/help/tools/site-wide-analysis-tool/recommendations.md)。

  [[!DNL Security Scan Tool]](https://experienceleague.adobe.com/zh-hans/docs/commerce-admin/systems/security/security-scan)通过主动检测恶意软件并在其存储遭到破坏时向其发出警报，为Adobe Commerce和Magento Open-Source客户提供了对其存储安全状态的实时洞察。

- **[[!DNL Upgrade Compatibility Tool]](../../upgrade/upgrade-compatibility-tool/overview.md)** — 针对升级版本检查Adobe Commerce实例，并标记在升级之前要修复的关键问题、错误和警告。 解决这些问题可以简化升级过程。”

- **[[!DNL Managed Alerts]](/help/tools/managed-alerts-for-adobe-commerce/managed-alerts-for-magento-commerce.md)** — 监视关键指标（CPU、应用程序性能、磁盘、内存和数据库运行状况），并提供明确的故障排除步骤以帮助商家提前发现问题并避免停机。

## 本指南面向谁？

希望提高其Adobe Commerce网站可见度的商家和合作伙伴。 它使商家能够改善其客户体验，并在最佳实践建议和基本问题上更紧密地保持一致。

## [!DNL Site-Wide Analysis Tool]演示

观看此视频以了解[!DNL Site-Wide Analysis Tool]：

>[!VIDEO](https://video.tv.adobe.com/v/3410775?captions=chi_hans&quality=12)
