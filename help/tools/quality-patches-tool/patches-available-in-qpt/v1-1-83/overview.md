---
title: 概述：[!DNL Quality Patches Tool] (QPT) v1.1.83
description: 此子部分详细描述了[!DNL Quality Patches Tool] (QPT) v1.1.83中提供的修补程序所修复的问题。
feature: Tools and External Services
role: Admin, Developer
type: Troubleshooting
autotag-review: '2026-12-01T16:48:15.315Z'
TQID: 'https://experienceleague.adobe.com/rTNvQABnES3IvNz49L4CsrKnjOllhByskSekJKHgBkE'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: 42e094d8-211b-5acf-b52f-d8979151ab30
    internal-label: Taxes
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: e9004f3c-09ae-5d24-acd2-fa0987fdb66e
    internal-label: Companies
subfeature_v2:
  - id: e91a50b1-0b31-436e-9033-00e4776e94cb
    internal-label: Categories
  - id: 199bc8f1-8ab9-53ea-b630-8844fe65e6aa
    internal-label: Requisition lists
  - id: e0ca0e7a-9738-48d1-b98b-615468ab4aaf
    internal-label: REST API
  - id: c133d64f-71ff-5db7-88f2-8e6f12425fac
    internal-label: Shared catalogs
  - id: d67c483c-f169-4aa5-94a8-4f326c254e16
    internal-label: Catalog rules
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
source-wordcount: '523'
ht-degree: 0%
---
# 概述：[!DNL Quality Patches Tool] (QPT) v1.1.83

此子部分详细描述了[!DNL Quality Patches Tool] (QPT) v1.1.83中提供的修补程序所修复的问题。

QPT v1.1.83包含以下修补程序：

1. **[ACP2E-4908](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-4908.md)**：修复了大型目录可能导致[!DNL Valkey]（或[!DNL Redis]）中的内存使用过量的问题，因为在每个商店视图中为每个产品创建了单独的布局缓存条目。
1. **[AC-17975](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/ac-17975.md)**：修复了使用PHP 8.5时，Adobe Commerce 2.4.9中的CLI命令、类别编辑、设计配置和AJAX客户登录失败的问题。
1. **[ACP2E-4877](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-4877.md)**：修复了在&#x200B;*挂起*&#x200B;状态下，无法在Admin中编辑使用“帐户付款”下达的订单的问题。
1. **[AC-18096](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/ac-18096.md)**：通过将日期格式从斜杠分隔(/)恢复到短划线分隔(-)，修复了Sales GraphQL日期字段返回日期时格式与以前版本不同的问题。
1. **[AC-18128](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/ac-18128.md)**：修复了GraphQL返回的订单日期和订单评论时间戳在非英语区域设置中显示错误日历日期的问题。
1. **[ACP2E-4838](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-4838.md)**：修复了具有受限权限的管理员用户无法从客户网格中删除客户的问题。
1. **[ACP2E-4639](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-4639.md)**：修复了GraphQL架构中申请列表项类型拼写错误的问题。 较旧的`items`字段和`RequistionListItems`类型仍然可用，但已弃用。
1. **[AC-16530](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/ac-16530.md)**：修复了购物车未始终反映对目录价格规则的计划更新的问题。
1. **[ACP2E-4977](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-4977.md)**：修复了可配置产品的发票和贷项通知单总计不包含固定产品税(FPT)，从而导致总计低于订单总计的问题。
1. **[AC-12854](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/ac-12854.md)**：修复了在管理员中为订单重新排序时，会创建一个带有`-1`后缀的新订单编号，而不是分配下一个顺序编号的问题。
1. **[AC-11389](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/ac-11389.md)**：修复了在某些舍入方案中折扣、税费和订单总额计算不正确的问题。
1. **[ACP2E-5015](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-5015.md)**：修复了在所需目录数据不可用时，将共享目录保存到“管理员”中可能会无意中删除已分配产品和定价的问题。
1. **[ACP2E-4998](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-4998.md)**：修复了在有效负载中不存在一个SKU时，对整个请求的`POST /V1/products/tier-prices` REST API请求失败的问题，从而阻止更新有效的SKU。
1. **[AC-14940](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/ac-14940.md)**：修复了在某些与应用商店相关的案例中，在管理员中单击客户帐户的[!UICONTROL Reset Password]时不会发送密码重置电子邮件的问题。
1. **[ACP2E-5101](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-5101.md)**：修复了在索引器设置为&#x200B;**[!UICONTROL Update on Schedule]**&#x200B;时安装B2B模块失败的问题。
1. **[ACP2E-5205](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-5205.md)**：修复了在涉及大量类别和产品时类别加载耗时长或导致超时的问题。 此外，还会正确显示每个类别叶的产品计数。
1. **[ACP2E-3211](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-3211.md)**：修复了在店面中同时向购物车中添加相同产品会在购物车中为同一SKU创建单独的项目而不是将它们组合为单个项目的问题。
1. **[ACP2E-5223](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-5223.md)**：修复了&#x200B;**[!UICONTROL Catalog Permissions]**&#x200B;索引包含从客户组中排除的网站的问题。

使用左侧的菜单导航到特定的修补程序页面。
