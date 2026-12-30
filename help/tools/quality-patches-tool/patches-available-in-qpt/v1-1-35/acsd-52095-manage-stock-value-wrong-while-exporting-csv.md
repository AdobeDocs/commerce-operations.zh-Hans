---
title: ACSD-52095：导出CSV时管理股票值错误
description: 应用ACSD-52095修补程序以修复导出CSV时Adobe Commerce产品管理库存值错误的问题。
feature: Inventory, Products
role: Admin, Developer
exl-id: 1f8415aa-23c6-480a-b54d-37b2b2d3199a
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 8dc0e58b-adf0-51bb-8db5-bb36e3e656fb
    internal-label: Inventory
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '341'
ht-degree: 0%
---
# ACSD-52095：导出CSV时[!UICONTROL Manage Stock]值错误

ACSD-52095修补程序修复了在导出CSV时产品`manage_stock`值错误的问题。 安装[!DNL Quality Patches Tool (QPT)] 1.1.35时，此修补程序可用。 修补程序ID为ACSD-52095。 请注意，该问题计划在Adobe Commerce 2.4.7中修复。

## 受影响的产品和版本

**为Adobe Commerce版本创建了修补程序：**

* Adobe Commerce（所有部署方法） 2.4.5-p2

**与Adobe Commerce版本兼容：**

* Adobe Commerce（所有部署方法） 2.3.7 - 2.4.5-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## 问题

产品导出后，CSV文件中的`manage_stock`值未正确设置为0。

<u>重现步骤</u>：

1. 转到&#x200B;**[!UICONTROL Admin]** > **[!UICONTROL Store]** > **[!UICONTROL Configuration]** > **[!UICONTROL Catalog]** > **[!UICONTROL Inventory]** > **[!UICONTROL Product Stock Options]**&#x200B;并设置&#x200B;**[!UICONTROL Manage Stock]** = *[!UICONTROL No]*。
1. 创建新产品并保存它。
1. 转到&#x200B;**[!UICONTROL System]** > **[!UICONTROL Export]**。
1. Select *[!UICONTROL Entity Type]* = *[!UICONTROL Products]*&#x200B;并导出产品。
1. 检查生成的CSV文件： `manage_stock` = 0， `use_config_manage_stock` = 1。
1. 再次转到&#x200B;**[!UICONTROL Admin]** > **[!UICONTROL Store]** > **[!UICONTROL Configuration]** > **[!UICONTROL Catalog]** > **[!UICONTROL Inventory]** > **[!UICONTROL Product Stock Options]**，并设置&#x200B;**[!UICONTROL Manage Stock]** = *[!UICONTROL Yes]*。
1. 转到&#x200B;**系统** > **导出**。
Select *[!UICONTROL Entity Type]* = *[!UICONTROL Products and export the products]*。
1. 检查生成的CSV文件： `manage_stock` = 0， `use_config_manage_stock` = 1。
1. 在管理员中打开产品，转到&#x200B;**[!UICONTROL Advanced Inventory]**&#x200B;并检查&#x200B;**[!UICONTROL Manage Stock]**&#x200B;值。

<u>预期的结果</u>

为产品启用&#x200B;**[!UICONTROL Manage Stock]**&#x200B;时，其值为&#x200B;*1*。

<u>实际结果</u>

为产品启用&#x200B;**[!UICONTROL Manage Stock]**&#x200B;时，其值为&#x200B;*0*。

## 应用修补程序

要应用单独的修补程序，请根据您的部署方法使用以下链接：

* Adobe Commerce或Magento Open Source内部部署： [!DNL Quality Patches Tool]指南中的[[!DNL Quality Patches Tool] >使用情况](/help/tools/quality-patches-tool/usage.md)。
* 云基础架构上的Adobe Commerce：云基础架构上的Commerce指南中的[升级和修补程序>应用修补程序](https://experienceleague.adobe.com/zh-hans/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches)。

## 相关阅读

要了解有关[!DNL Quality Patches Tool]的更多信息，请参阅：

* [[!DNL Quality Patches Tool] 已发布：支持知识库中用于自助提供高质量修补程序的新工具](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md)。
* [使用[!UICONTROL Quality Patches Tool]指南中的 [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md)检查修补程序是否可用于您的Adobe Commerce问题。


有关QPT中其他可用修补程序的信息，请参阅[!DNL Quality Patches Tool]指南中的[[!DNL Quality Patches Tool]：搜索修补程序](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=zh-Hans)。
