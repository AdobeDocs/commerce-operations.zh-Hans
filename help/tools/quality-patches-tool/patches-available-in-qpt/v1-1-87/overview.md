---
title: 概述：[!DNL Quality Patches Tool] (QPT) v1.1.87
description: 此子部分详细描述了[!DNL Quality Patches Tool] (QPT) v1.1.87中提供的修补程序所修复的问题。
feature: Tools and External Services
role: Admin, Developer
type: Troubleshooting
TQID: 'https://experienceleague.adobe.com/5dv9zY4gAxNHypa5Jscb3yYzpRIKQo8gtmIPwSgrcHA'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: 792a7e9b-6519-5e99-a913-56c3dd2408da
    internal-label: Quotes
  - id: 87a7991b-da7e-5440-875b-2c60830b183a
    internal-label: Quality Patches Tool
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 8dc0e58b-adf0-51bb-8db5-bb36e3e656fb
    internal-label: Inventory
  - id: bcd8874c-7b93-5596-bdaa-22660e84df14
    internal-label: Deploy
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: 42e094d8-211b-5acf-b52f-d8979151ab30
    internal-label: Taxes
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
subfeature_v2:
  - id: d9ced453-36f4-4eb5-b2f3-1d593e32476b
    internal-label: Account management
  - id: f56d26ed-050b-4fb7-b29b-8e6e994e80a2
    internal-label: B2B
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: fd25b52e440ac2588bf5e7fb56d8bc9f3e236af4
workflow-type: tm+mt
source-wordcount: '762'
ht-degree: 0%
---
# 概述：[!DNL Quality Patches Tool] (QPT) v1.1.87

此子部分详细描述了[!DNL Quality Patches Tool] (QPT) v1.1.87中提供的修补程序所修复的问题。

QPT v1.1.87包含以下修补程序：

1. **[AC-17867](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/ac-17867.md)**：修复了旧版[!DNL Redis]、[!DNL Valkey]、文件和L1/L2缓存配置在升级到Adobe Commerce 2.4.9后停止工作的问题。
1. **[ACP2E-5278](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5278.md)**：修复了为高级报表导出大型数据集失败的问题。
1. **[ACP2E-5167](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5167.md)**：修复了[!DNL Customer Grid]索引器在部署期间失效的问题，即使其配置未更改也会触发不必要的完全重新索引。
1. **[ACP2E-5252](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5252.md)**：修复了以下问题：将特定商店视图中的产品保存为权限有限的管理员用户可能会禁用该产品，即使其状态已在&#x200B;**[!UICONTROL Global]**&#x200B;范围中配置且未发生更改也是如此。
1. **[ACP2E-5257](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5257.md)**：修复了使用共享目录的客户向购物车添加产品速度缓慢的问题，尤其是在具有大型产品目录或许多共享目录分配的商店中。
1. **[ACP2E-5375](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5375.md)**：修复了由于数据库死锁或&#x200B;*触发器已存在*&#x200B;错误而导致对同一数据库表的订阅的并发更新失败的问题。
1. **[ACP2E-5305](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5305.md)**：修复了在创建或编辑税率时出现PHP 8.5弃用错误的问题。
1. **[ACP2E-5320](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5320.md)**：修复了通过API更新部分客户帐户时会重置具有默认值的客户属性的问题，即使这些属性未包含在请求中也是如此。
1. **[ACP2E-5346](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5346.md)**：修复了以下问题：随着客户保存的地址数的增加，即使更新仅更改了帐户字段，`updateCustomerV2`GraphQL突变也需要更长的时间才能做出响应。
1. **[ACP2E-5367](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5367.md)**：修复了与客户区段匹配的访客导致不必要的&#x200B;**[!UICONTROL Full Page Cache]**&#x200B;碎片化的问题。
1. **[ACP2E-5379](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5379.md)**：修复了使用变量预览电子邮件模板时生成错误的问题。
1. **[ACP2E-5390](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5390.md)**：修复了类别URL管理的问题，包括URL键更改后的过期存储视图URL路径、将URL键重置为&#x200B;**[!UICONTROL Use Default Value]**&#x200B;时URL路径更新不正确、在包含大量URL重写的存储中移动类别时失败，以及移动的类别及其子类别缺少URL路径重新计算。
1. **[ACP2E-5326](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5326.md)**：修复了以下问题：将商店视图的父类别的&#x200B;**[!UICONTROL URL Key]**&#x200B;恢复为其默认值，会导致子类别URL路径被覆盖，即使它们与用于所有商店视图的值匹配也是如此，除非子类别具有自己的URL键覆盖。
1. **[ACP2E-5411](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5411.md)**：修复了以下问题：保存未分配给公司的客户的帐户信息会意外地撤销客户在B2B网站上的活动访问令牌。
1. **[ACP2E-5441](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5441.md)**：修复了&#x200B;**[!UICONTROL Display Product Prices in Catalog]**&#x200B;和&#x200B;**[!UICONTROL Display Shipping Amount]**&#x200B;均设置为&#x200B;**[!UICONTROL Including Tax]**&#x200B;时GraphQL产品价格无需纳税返回的问题。
1. **[ACP2E-5477](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5477.md)**：修复了在同时处理类别权限时更新共享目录可能会导致锁定等待超时的问题。
1. **[ACP2E-5457](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5457.md)**：修复了在并发订单处理期间禁用&#x200B;**[!UICONTROL Manage Stock]**&#x200B;时，客户无法完成产品签出的问题。
1. **[ACP2E-5496](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5496.md)**：修复了以下问题：对于可协商的报价，**[!UICONTROL Order Summary]**&#x200B;中签出显示原始发货费率而不是协商的$0.00发货金额。
1. **[ACP2E-5498](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5498.md)**：修复了在省略电话号码时，即使将&#x200B;**[!UICONTROL Show Telephone]**&#x200B;设置为&#x200B;*可选*，GraphQL设置购物车帐单或送货地址的请求也会被拒绝的问题。
1. **[ACP2E-5510](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5510.md)**：修复了将索引器从&#x200B;**[!UICONTROL Update on Save]**&#x200B;切换到&#x200B;**[!UICONTROL Update by Schedule]**&#x200B;失败的问题，并修复了缺少所需的更改日志表的错误。
1. **[ACP2E-5522](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5522.md)**：修复了以下问题：当请求中包含`X-Adobe-Company`标头时，`updateCustomerV2`GraphQL突变不会为非默认网站上的客户保存客户自定义属性值。
1. **[ACP2E-5532](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5532.md)**：修复了以下问题：在具有许多客户区段的商店中，根据客户区段提供购物车价格规则折扣，并且GraphQL购物车操作响应缓慢，当符合条件的产品添加到购物车或从购物车中删除时，这些商店不会更新。
1. **[ACP2E-3493](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-3493.md)**：修复了`persistent_clear_expired` cron作业运行时未清除过期的永久引号的问题。
1. **[ACP2E-5547](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5547.md)**：修复了当商店视图的产品属性显式为空时，目录价格规则将产品价格降至零的问题。
1. **[ACP2E-5550](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5550.md)**：修复了当规则具有相同的优先级时，可配置产品变体未收到所有匹配的目录价格规则折扣的问题。
1. **[ACP2E-5240](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5240.md)**：修复了在下单过程中发生错误时某些库存预留未清除的问题。
1. **[AC-15054](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/ac-15054.md)**：修复了未分配到当前网站的产品仍可以添加到购物车中并购买的问题。

使用左侧的菜单导航到特定的修补程序页面。
