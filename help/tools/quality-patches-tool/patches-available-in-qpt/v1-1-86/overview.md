---
title: 概述：[!DNL Quality Patches Tool] (QPT) v1.1.86
description: 此子部分详细描述了[!DNL Quality Patches Tool] (QPT) v1.1.86中提供的修补程序所修复的问题。
feature: Tools and External Services
role: Admin, Developer
type: Troubleshooting
autotag-review: '2026-11-30T21:53:49.912Z'
TQID: 'https://experienceleague.adobe.com/J8k5iVIqbropMH9MpVMYY8ebn3Qan3Do43GLyxzA0Qo'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 58c984c2-e237-5c50-9718-500e40d1e82c
    internal-label: Merchandising
  - id: 76cfaac4-e563-56dd-8938-708bf8b84956
    internal-label: Attributes
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 8dc0e58b-adf0-51bb-8db5-bb36e3e656fb
    internal-label: Inventory
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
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
source-git-commit: 3d633a3d9e4b54bb03796e3732607abdeaa72304
workflow-type: tm+mt
source-wordcount: '658'
ht-degree: 0%
---
# 概述：[!DNL Quality Patches Tool] (QPT) v1.1.86

此子部分详细描述了[!DNL Quality Patches Tool] (QPT) v1.1.86中提供的修补程序所修复的问题。

QPT v1.1.86包含以下修补程序：

1. **[ACP2E-5046](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5046.md)**：修复了在管理员中创建订单时刷新页面多次添加同一SKU的问题。
1. **[ACP2E-3094](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-3094.md)**：修复了查看或编辑具有许多权限的类别的&#x200B;**[!UICONTROL Category Permissions]**&#x200B;时可能导致浏览器无响应的问题。
1. **[ACP2E-5050](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5050.md)**：修复了在管理员中查看或保存RMA时未在&#x200B;**[!UICONTROL Action Logs]**&#x200B;报表中显示RMA编号的问题。
1. **[ACP2E-5057](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5057.md)**：修复了当&#x200B;**[!UICONTROL Catalog Price Scope]**&#x200B;设置为&#x200B;**[!UICONTROL Website]**&#x200B;时，捆绑产品的[!DNL GraphQL]查询返回全局捆绑选项价格而不是网站特定价格的问题。
1. **[ACP2E-5094](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5094.md)**：修复了在设置`MAGENTO_DC_*`环境变量时页面加载明显变慢的问题。
1. **[ACP2E-5071](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5071.md)**：修复了在购物者的购物车已包含全部可用量时，产品页面上不始终显示库存不可用消息的问题。
1. **[ACP2E-5061](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5061.md)**：修复了类别促销规则无法将AND条件与匹配多个值中任意值的条件结合的问题。
1. **[ACP2E-5134](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5134.md)**：修复了以下问题：从公司的共享目录中删除捆绑包中包含的产品会使该捆绑包产品留在购物车中，并在购物车和结帐期间导致错误。
1. **[ACP2E-5118](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5118.md)**：修复了禁用&#x200B;**[!UICONTROL Translations]**&#x200B;缓存时[!DNL Page Builder]预览未呈现的问题。
1. **[ACP2E-5146](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5146.md)**：修复了当其他网站上的客户与管理员用户具有相同的ID时，仅限特定网站的管理员用户无法删除客户的问题。
1. **[ACP2E-5176](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5176.md)**：修复了通过Google Tag Manager发送到Google Analytics 4的电子商务事件使用Universal Analytics格式并忽略多个签出事件的问题。
1. **[ACP2E-5185](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5185.md)**：修复了在类别树中移动类别时显示“类别移动出错”错误，或者当存储有多个URL重写时，需要几分钟才能完成的问题。
1. **[ACP2E-4191](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-4191.md)**：修复了在禁用EAV类型和属性缓存时，某些REST API请求进入无限循环的问题。
1. **[ACP2E-4973](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-4973.md)**：修复了从&#x200B;**[!UICONTROL In-Store Delivery]**&#x200B;切换到其他传递方法时无法从购物车中清除关联商店地址的问题。
1. **[ACP2E-5254](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5254.md)**：修复了在清除缓存之前，当客户打开申购单列表时，添加到申购单中的产品未显示的问题。
1. **[ACP2E-5221](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5221.md)**：修复了在多个商店和客户组的安装中启用&#x200B;**[!UICONTROL Quick Order]**&#x200B;时，**[!UICONTROL Catalog Product Permissions]**&#x200B;索引器的时间显着较长的问题。
1. **[ACP2E-5248](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5248.md)**：修复了以下问题：在PHP 8.5上打开&#x200B;**[!UICONTROL Add Product]**&#x200B;页面时，没有&#x200B;**[!UICONTROL Edit Product Status]**&#x200B;权限的Admin用户会看到&#x200B;*null作为数组偏移*&#x200B;弃用错误。
1. **[ACP2E-5245](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5245.md)**：修复了在首次订购时使用相同地址进行配送和计费的新注册客户在下次结帐期间看到该地址被列出两次的问题。
1. **[ACP2E-5268](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5268.md)**：修复了将&#x200B;**[!UICONTROL Enable Frontend Resize]**&#x200B;设置为&#x200B;**[!UICONTROL No]**&#x200B;时创建可配置产品失败的问题。
1. **[ACP2E-5280](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5280.md)**：修复了在启用&#x200B;**[!UICONTROL Category Permissions]**&#x200B;的情况下客户登录时遇到错误的问题。
1. **[ACP2E-3752](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-3752.md)**：修复了在创建多个产品导入操作时，产品导入处理引发错误&#x200B;*警告：未定义数组键“apply_to”*&#x200B;的问题。
1. **[ACP2E-5295](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5295.md)**：修复了在同一进程中的&#x200B;**[!UICONTROL Inventory]**&#x200B;索引器之后运行时，并行产品价格重新索引失败并出现错误`Fail in child process`的问题。
1. **[ACP2E-5298](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5298.md)**：修复了对购物车价格规则具有仅查看访问权限的管理员用户可以生成或删除优惠券代码的问题。
1. **[ACP2E-5333](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5333.md)**：修复了刷新客户区段的问题，该客户区段具有使用&#x200B;**[!UICONTROL is not]**&#x200B;运算符的&#x200B;**[!UICONTROL Total Number of Orders]**&#x200B;条件，并且一个或多个值的值失败，出现错误&#x200B;*指定了未知运算符*。
1. **[ACP2E-5425](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5425.md)**：修复了客户收到同一订单的重复订单确认电子邮件的问题。

使用左侧的菜单导航到特定的修补程序页面。
