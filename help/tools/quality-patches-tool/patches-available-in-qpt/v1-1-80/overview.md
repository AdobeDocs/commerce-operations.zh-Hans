---
title: 概述：[!DNL Quality Patches Tool] (QPT) v1.1.80
description: 此子部分详细描述了[!DNL Quality Patches Tool] (QPT) v1.1.80中提供的修补程序所修复的问题。
feature: Tools and External Services
role: Admin, Developer
type: Troubleshooting
autotag-review: '2026-06-11T01:10:37.916Z'
TQID: 'https://experienceleague.adobe.com/q2sNWUJQCm4eRUP8RusytBAqQoscU4F9qDtDIeNmm6E'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: 76cfaac4-e563-56dd-8938-708bf8b84956
    internal-label: Attributes
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: e9004f3c-09ae-5d24-acd2-fa0987fdb66e
    internal-label: Companies
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: 04d3134c-2afb-5bd7-ac14-e19fa935e848
    internal-label: Shipping/Delivery
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
subfeature_v2:
  - id: e0ca0e7a-9738-48d1-b98b-615468ab4aaf
    internal-label: REST API
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 6b09a8b5a2eef10561a73804371faf8bf2aa1c56
workflow-type: tm+mt
source-wordcount: '413'
ht-degree: 0%
---
# 概述：[!DNL Quality Patches Tool] (QPT) v1.1.80

此子部分详细描述了[!DNL Quality Patches Tool] (QPT) v1.1.80中提供的修补程序所修复的问题。

QPT v1.1.80包含以下修补程序：

1. **[ACP2E-4493](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4493.md)**：修复了在启用异步索引时，销售订单存档网格显示错误订单状态的问题。
1. **[ACP2E-4239](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4239.md)**：修复了由于所选日期、存储的[!DNL UTC]值和配置的存储区时区之间的时区不匹配，使用日期属性的管理网格筛选器未返回任何结果的问题。
1. **[ACP2E-4481](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4481.md)**：修复了订单取消后捆绑产品可销售性重新计算不正确的问题。
1. **[ACP2E-4472](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4472.md)**：修复了在&#x200B;**[!UICONTROL Login as Customer]**&#x200B;流程期间`quote`数据库表中创建null引用记录的问题。
1. **[ACP2E-4488](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4488.md)**：修复了在管理员中保存或编辑具有大型属性集的产品的速度缓慢的问题。
1. **[ACP2E-4610](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4610.md)**：修复了`sales_clean_quotes` cron作业存在性能问题的问题。
1. **[ACP2E-4552](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4552.md)**：修复了GraphQL响应中未返回公司状态的问题。
1. **[ACP2E-4496](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4496.md)**：修复了Analytics cron作业在执行期间导致性能下降，从而改善整体系统性能的问题。
1. **[ACP2E-4533](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4533.md)**：修复了URL中包含商店代码时，店面未加载占位符图像的问题。
1. **[ACP2E-4615](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4615.md)**：修复了在线订单退款失败并出现PayPal错误（显示&#x200B;*PayPal网关拒绝请求）的问题。 内部错误。*。
1. **[ACP2E-4626](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4626.md)**：修复了某些Storefront JavaScript文件被请求和执行两次，从而导致间歇性重复加载和不稳定的问题。
1. **[ACP2E-4813](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4813.md)**：修复了以下问题：在结账时无法使用USPS配送方式，并且某些产品的配送估计不正确，包括拆分为多个套件的订单。
1. **[ACP2E-4653](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4653.md)**：修复了在通过[!DNL REST] API检索或更新规则时未公开&#x200B;**[!UICONTROL Category (Parent Only)]**&#x200B;和&#x200B;**[!UICONTROL Category (Children Only)]**&#x200B;的购物车价格规则条件属性范围的问题。
1. **[ACP2E-4808](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4808.md)**：修复了storefront产品页面上的Weight属性在&#x200B;**[!UICONTROL Additional Information]**&#x200B;或&#x200B;**[!UICONTROL More Information]**&#x200B;部分中只显示原始数值而没有配置的度量单位（lbs或kgs）的问题。
1. **[ACP2E-4156](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4156.md)**：修复了[!DNL REST] API中的送货地址验证不符合管理员中定义的属性配置的问题。
1. **[ACSD-53502](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acsd-53502.md)**：修复了以下问题：由于递归调用New Relic监视脚本，导致&#x200B;**[!UICONTROL Add to Cart]**&#x200B;在iOS [!DNL Safari]中的店面间歇性地失败，进而导致页面重新加载。

使用左侧的菜单导航到特定的修补程序页面。
