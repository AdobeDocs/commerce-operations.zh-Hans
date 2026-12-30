---
title: ACSD-61200：修复销售总额计算中的折扣税补偿
description: 应用ACSD-61200修补程序以修复销售总额计算中缺少*[!UICONTROL Discount Tax Compensation Amount]*和*[!UICONTROL Shipping Discount Tax Compensation Amount]*而导致销售订单数据与优惠券报表数据不一致的Adobe Commerce问题。
feature: Reporting, Taxes
role: Admin, Developer
exl-id: eb908827-de29-4b2c-b094-b5db0931cd52
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
  - id: 42e094d8-211b-5acf-b52f-d8979151ab30
    internal-label: Taxes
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
source-wordcount: '392'
ht-degree: 16%
---
# ACSD-61200：修复销售总额计算中的折扣税补偿

ACSD-61200修补程序修复了以下问题：*[!UICONTROL Total Amount]*&#x200B;和&#x200B;*[!UICONTROL Total Amount Actual]*&#x200B;计算中缺少&#x200B;*[!UICONTROL Discount Tax Compensation Amount]*&#x200B;和&#x200B;*[!UICONTROL Shipping Discount Tax Compensation Amount]*，从而导致销售订单数据与优惠券报表数据之间存在差异。 安装[[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.54时，此修补程序可用。 修补程序ID为ACSD-61200。 请注意，该问题计划在Adobe Commerce版本2.4.8中修复。

## 受影响的产品和版本

**为Adobe Commerce版本创建了修补程序：**

- Adobe Commerce（所有部署方法） 2.4.6

**与Adobe Commerce版本兼容：**

- Adobe Commerce（所有部署方法） 2.4.4 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## 问题

由于销售总额计算中缺少&#x200B;*[!UICONTROL Discount Tax Compensation Amount]*&#x200B;和&#x200B;*[!UICONTROL Shipping Discount Tax Compensation Amount]*，导致销售订单和优惠券报表数据不准确。

<u>重现步骤</u>：

1. 创建[!UICONTROL Tax Zone]和[!UICONTROL Tax Rule]。
1. 设置以下税务配置：
   - **[!UICONTROL Tax Class for Shipping]** = [!UICONTROL Taxable Goods]
   - **[!UICONTROL Catalog Prices]** = [!UICONTROL Including Tax]
   - **[!UICONTROL Shipping Prices]** = [!UICONTROL Including Tax]
   - **[!UICONTROL Apply Discount on Prices]** = [!UICONTROL Including Tax]
   - **[!UICONTROL Display Product Prices in Catalog]** = [!UICONTROL Including Tax]
   - **[!UICONTROL Display Shipping Prices]** = [!UICONTROL Including Tax]
1. 更新订单、发票和贷项通知单的以下显示设置：
   - **[!UICONTROL Display Prices]** = [!UICONTROL Including Tax]
   - **[!UICONTROL Display Subtotal]**= [!UICONTROL Including Tax]
   - **[!UICONTROL Display Shipping Amount]** = [!UICONTROL Including Tax]
1. 创建包含优惠券的[!UICONTROL Cart Price Rule]，享有10%的折扣。
1. 使用优惠券完成订单，并生成发票和发运。
1. 转到&#x200B;**[!UICONTROL Reports]** > **[!UICONTROL Sales]** > **[!UICONTROL Coupons]**&#x200B;并生成报告。
1. 比较订单摘要和报表中的数据。

<u>预期的结果</u>：

*[!UICONTROL Total Amount]*&#x200B;和&#x200B;*[!UICONTROL Total Amount Actual]*&#x200B;计算包括&#x200B;*[!UICONTROL Discount Tax Compensation Amount]*&#x200B;和&#x200B;*[!UICONTROL Shipping Discount Tax Compensation Amount]*，将订单摘要与报表数据进行匹配。

<u>实际结果</u>：

销售订单数据和优惠券报表数据不匹配，因为计算中缺少&#x200B;*[!UICONTROL Discount Tax Compensation Amount]*&#x200B;和&#x200B;*[!UICONTROL Shipping Discount Tax Compensation Amount]*。

## 应用修补程序

要应用单独的修补程序，请根据您的部署方法使用以下链接：

- Adobe Commerce或Magento Open Source内部部署： [!DNL Quality Patches Tool]指南中的[[!DNL Quality Patches Tool] >使用情况](/help/tools/quality-patches-tool/usage.md)。
- 云基础架构上的Adobe Commerce：云基础架构上的Commerce指南中的[升级和修补程序>应用修补程序](https://experienceleague.adobe.com/zh-hans/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches)。

## 相关阅读

要了解有关[!DNL Quality Patches Tool]的更多信息，请参阅：

[[!DNL Quality Patches Tool] 已发布：“工具”指南中用于自助提供高质量修补程序的新工具](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md)。
