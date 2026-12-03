---
title: 使用Quality Patches Tool检查Adobe Commerce问题的修补程序
description: 本文概述了Quality Patches Tool (QPT) ，并提供了资源链接，这些资源说明了如何使用QPT。
feature: Tools and External Services
role: Admin
exl-id: 4d651c3c-95ad-4b53-bf77-92758acb795d
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 125c1f49-aefd-5f34-a252-288937f95f6b
    internal-label: Marketing Tools
subfeature_v2:
  - id: 618ab558-d6ad-5352-99d6-d5702c6fdf80
    internal-label: Tools and External Services
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: a3013213045d429e3534415b035c1967d5f57d72
workflow-type: tm+mt
source-wordcount: '456'
ht-degree: 0%
---
# 使用Quality Patches Tool检查Adobe Commerce问题的修补程序

本文概述了Quality Patches Tool (QPT) ，并提供了资源链接，这些资源说明了如何使用QPT。

## 受影响的产品和版本

* Adobe Commerce内部部署，所有[支持的版本](https://www.adobe.com/content/dam/cc/en/legal/terms/enterprise/pdfs/Adobe-Commerce-Software-Lifecycle-Policy.pdf)
* 云基础架构上的Adobe Commerce，所有[支持的版本](https://www.adobe.com/content/dam/cc/en/legal/terms/enterprise/pdfs/Adobe-Commerce-Software-Lifecycle-Policy.pdf)

## 什么是质量修补程序工具

[Quality Patches Tool](https://github.com/magento/quality-patches) (QPT)是由Adobe和Magento Open Source社区开发的单个修补程序。

它允许您：

* 将优质补丁程序应用到包
* 还原以前应用的修补程序
* 查看有关适用于已安装的Adobe Commerce版本的质量修补程序的一般信息。

下面是状态表的示例，您可以获得该表以查看可用的修补程序：

![质量修补程序工具状态表，显示可用的修补程序及其安装状态](/help/assets/tools/status_table.png)

该工具旨在让您能够自助提供修补程序，以解决在Adobe Commerce中可能遇到的问题，或轻松应用Adobe Commerce支持人员建议的修补程序。

>[!NOTE]
>
>QPT仅适用于高质量的修补程序。 [Magento安全中心](/help/release/release-notes/overview.md)中有安全修补程序。

## Quality Patches Tool中提供的修补程序

有关可用修补程序的列表，请参阅开发人员文档中的[Quality Patches Tool](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=zh-Hans)。

## 如何安装和使用Quality Patches工具

对于云基础架构上的Adobe Commerce内部部署和Adobe Commerce，安装和使用命令有所不同，因为对于云，QPT包包含在ece-tools包中。

### 如何在Adobe Commerce内部部署安装和使用QPT

有关如何安装和使用QPT来应用和还原修补程序的详细信息，请参阅我们的开发人员文档中的[软件更新指南>修补](/help/tools/quality-patches-tool/usage.md)。

### 如何在云基础架构上安装和使用QPT for Adobe Commerce

请参阅我们的开发人员文档中的[Cloud for Adobe Commerce >应用修补程序](https://experienceleague.adobe.com/zh-hans/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches)，了解有关如何在Adobe Commerce上安装和使用QPT来应用和还原修补程序的详细信息。

## 相关阅读

* 质量修补程序工具发行说明 {#quality-patches-tool-release-notes}
  * [Quality Patches Tool v1.0.3-1.0.26发行说明](/help/tools/quality-patches-tool/quality-patches-tool-release-notes/release-notes-1-0-x.md)
  * [质量修补程序工具v1.1.0 - 1.1.X发行说明](/help/tools/quality-patches-tool/quality-patches-tool-release-notes/release-notes-1-1-x.md)
* [如何应用Adobe](https://experienceleague.adobe.com/zh-hans/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/how-to-apply-a-composer-patch-provided-by-magento)在&#x200B;_Adobe支持和工具指南_&#x200B;中提供的编辑器修补程序。
