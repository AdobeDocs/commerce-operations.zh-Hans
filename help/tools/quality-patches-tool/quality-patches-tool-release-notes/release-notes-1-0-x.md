---
title: Quality Patches Tool v1.0.3-1.0.26发行说明
description: 了解Adobe Commerce可用的修补程序以及它们解决的问题。
type: Troubleshooting
autotag-review: '2026-05-29T17:40:45.034Z'
TQID: 'https://experienceleague.adobe.com/HHiR-UPHRK-dZCKE9L6H1bfm4hykrOgYsBm-XJv8zyE'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 869b216eb9aa41d61dccc2c4cfa2cb65e24212dc
workflow-type: tm+mt
source-wordcount: '5402'
ht-degree: 0%
---
# Quality Patches Tool v1.0.3-1.0.26发行说明

[[!DNL Quality Patches Tool]](https://github.com/magento/quality-patches)提供了由Adobe和Magento Open Source社区开发的各个修补程序。 它允许您应用、还原和查看有关已安装Adobe Commerce版本可用的所有单个修补程序的一般信息。 无论谁开发了修补程序，您都可以将修补程序应用到Adobe Commerce和Magento Open Source项目。 例如，您可以将社区开发的修补程序应用于Adobe Commerce项目。

>[!INFO]
>
>有关将修补程序应用于Adobe Commerce项目的说明，请参阅[应用修补程序](https://experienceleague.adobe.com/docs/commerce-operations/tools/quality-patches-tool/usage.html?lang=zh-Hans#apply-individual-patches)。 请参阅“软件更新指南”中的[[!DNL Quality Patches Tool]：搜索修补程序](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=zh-Hans)，以查看已发布修补程序的完整列表。

>[!INFO]
>
>有关社区为Magento Open Source创建的[!DNL quality patches]的信息，请参阅[发行说明](https://github.com/magento/quality-patches/blob/master/community-release-notes.md)。

## v1.0.26 {#v1-0-26}

* **MDVA-38468** （*用于Adobe Commerce >=2.3.2 &lt;=2.3.5-p2*） — 修复了保存CMS页面时的错误：*已存在具有相同ID PAGE_ID的项*。
* **MDVA-34680** (*用于Adobe Commerce >=2.3.6 &lt;=2.3.7 || >=2.4.1 &lt;2.4.3*) — 修复了客户网格中客户帐户创建时间未正确过滤的问题。
* **MDVA-37068** （*适用于Adobe Commerce >=2.3.1 &lt;2.4.4*） — 修复了购物车仅包含虚拟产品时显示的税率不正确的问题。
* **MDVA-38608** （*适用于Adobe Commerce >=2.3.0 &lt;2.4.3*） — 修复了重新索引未成功完成时临时表未删除的问题。
* **MDVA-38308** (*用于Adobe Commerce >=2.3.5 &lt;=2.3.6-p1 || >=2.4.0 &lt;=2.4.1-p1 || >=2.4.2 &lt;2.4.4*) — 修复了与将[!DNL Vimeo]视频添加到产品相关的问题。

## v1.0.25 {#v1-0-25}

* **MDVA-37916** （*适用于Adobe Commerce >=2.3.6 &lt;2.4.3*） — 修复了在使用[!DNL Paypal Payment Advanced]方法时客户未进入付款确认页面的问题。
* **MDVA-37082** （*适用于Adobe Commerce >=2.3.0 &lt;2.4.3*） — 修复了保存分组产品的自定义库存时导致产品在前端无库存显示的问题。
* **MDVA-36572** （*适用于Adobe Commerce >=2.3.5 &lt;2.4.3*） — 修复了贷项通知单更新不再导致数据库中重复产品预订更新的问题。
* **MDVA-38132** （*适用于Adobe Commerce >=2.3.3 &lt;2.4.3*） — 修复了由于&#x200B;*重定向次数过多*&#x200B;错误而无法访问管理员面板的问题。
* **MDVA-38270** （*用于Adobe Commerce >=2.4.1 &lt;2.4.3*） — 修复了GraphQL中订单总计中缺少礼品卡信息的问题。

## v1.0.24 {#v1-0-24}

* **MDVA-37779** （*适用于Adobe Commerce >=2.4.2 &lt;=2.4.4*） — 修复了在网站ID与商店ID不符时通过GraphQL将可配置产品添加到购物车时出现的问题。
* **MDVA-36832** （*适用于Adobe Commerce >=2.3.4 &lt;=2.4.2-p1*） — 修复了当视图宽度为768px时在页面上复制图像的问题。
* **MDVA-37874** (*用于Adobe Commerce >=2.3.6 &lt;=2.3.7 || >=2.4.1 &lt;=2.4.2-p1*) — 修复了将&#x200B;*整个购物车的固定折扣额*&#x200B;错误地应用于包含多个选项的捆绑产品的问题。
* **MDVA-37913** （*适用于Adobe Commerce >=2.3.0 &lt;=2.4.0-p1*） — 修复了通过API更新可下载产品时可下载链接消失的问题。
* **MDVA-34330** （*适用于Adobe Commerce >=2.3.1 &lt;=2.4.2-p1*） — 修复了订单网格中的订单未根据管理员时区进行过滤的问题。

## v1.0.23 {#v1-0-23}

* **MDVA-37478** （*适用于Adobe Commerce >=2.3.0 &lt;=2.3.7*） — 修复了以下问题：为通过REST API使用&#x200B;*帐户付款*&#x200B;付款方式下达的订单创建部分发票时，Adobe Commerce会引发错误。
* **MDVA-37362** （*适用于Adobe Commerce >=2.3.4 &lt;=2.4.2-p1*） — 修复了GraphQL响应中可配置产品选项值和变量属性值为空的问题。
* **MDVA-37288** （适用于Adobe Commerce 2.4.2 *的*） — 修复了GraphQL请求后返回错误层价格的问题。
* **MDVA-37225** （*适用于Adobe Commerce >=2.4.1 &lt;=2.4.2-p1*） — 修复了在快速订单创建期间导入SKU中存在整数值时上传流程卡住的问题。
* **MDVA-37224** （*适用于Adobe Commerce >=2.3.3 &lt;=2.4.2-p1*） — 修复了客户无法针对购物车中其他产品的[!DNL PayFlow Pro]可转让报价付款的问题。
* **MDVA-36286** （*适用于Adobe Commerce >=2.3.6 &lt;=2.4.2-p1*） — 修复了当同一SKU在子类别中具有不同位置时，页面生成器产品小组件预览中断的问题。
* **MDVA-30186** （*适用于Adobe Commerce >=2.3.4 &lt;=2.3.5-p2， >=2.4.0 &lt;=2.4.0-p1， >=2.4.2 &lt;=2.4.2-p1*） — 修复了GraphQL响应中属性选项按选项值而不是属性项计数排序的问题。

## v1.0.22 {#v1-0-22}

* **MDVA-36718** （*适用于Adobe Commerce >=2.3.0 &lt;=2.4.2*） — 修复了通过API更改旧自定义选项后保留的问题。
* **MDVA-35773** (*用于Adobe Commerce >=2.3.6 &lt;=2.3.6-p1 || >=2.4.1 &lt;=2.4.2*) — 修复了发票上100%折扣订单的总计未显示为零的问题。
* **MDVA-36833**（适用于Adobe Commerce 2.4.2 *的*） — 修复了在将某些产品从共享目录排除之后，搜索结果显示每页产品的随机数的问题。
* **MDVA-37182** （*用于Adobe Commerce >=2.4.1 &lt;=2.4.2*） — 修复了[!DNL Elasticsearch]版本6和版本7中获取错误搜索结果的问题。
* **MDVA-36253** （*适用于Adobe Commerce >=2.4.0 &lt;=2.4.1-p1*） — 修复了删除项目后在迷你购物车中显示错误小计的问题。
* **MDVA-36853** （适用于Adobe Commerce 2.4.2 *的*） — 修复了在加载大型媒体集时未显示图像的问题。

## v1.0.21 {#v1-0-21}

* **MDVA-34665** （*用于Adobe Commerce >=2.3.4 &lt;=2.3.4-p2*） — 修复了类别页面上缺少捆绑产品的问题。
* **MDVA-36615** （适用于Adobe Commerce 2.4.2 *的*） — 修复了管理产品网格中产品计数不正确的问题。
* **MDVA-36464** （*用于Adobe Commerce >=2.4.0 &lt;=2.4.2*） — 修复了电子邮件通知配置在商店视图级别无法工作的问题。
* **MDVA-36138** （*适用于Adobe Commerce ^2.3.2*） — 修复了以下问题：如果购物车中的所有项目都不符合免费送货购物车规则，则不会调整送货价格，并向客户显示完整的送货价格。
* **MDVA-36424** (*用于Adobe Commerce >=2.3.0 &lt;=2.3.3-p1 || >=2.0.0 &lt;2.2.0*) — 修复了在后端基础URL与店面基础URL不同时，当重复编辑内容时，附加到页面生成器元素的媒体图像消失的问题。
* **MDVA-35984** （*用于Adobe Commerce ^2.4.0*） — 修复了在为同一产品创建多个并发装运后产品数量和可销售数量不正确的问题。

## v1.0.20 {#v1-0-20}

* **MDVA-36170** （*用于Adobe Commerce >=2.3.4 &lt;2.4.2*） — 这修复了使用类别缓存标记时GraphQL查询未缓存的问题。
* **MDVA-33168** （*适用于Adobe Commerce >=2.3.3 &lt;2.4.2*） — 修复了通过API更新产品属性时所有其他属性都更改为空值的问题。
* **MDVA-19640** （*用于Adobe Commerce >=2.3.0*） — 修复了[!DNL Advanced Reporting]未显示任何数据的问题。
* **MDVA-11189** （*适用于Adobe Commerce >=2.3.0 &lt;2.3.5*） — 修复了在导入CSV文件以更新产品库存后，`cataloginventory_stock`表中的行被删除的问题。
* **MDVA-26639** （*适用于Adobe Commerce >=2.3.3-p1 &lt;2.3.6*） — 修复了以下问题：如果创建了新的订单确认电子邮件模板，则订单邮件中会缺少订单项。
* **MDVA-15546** （*用于Adobe Commerce >=2.3.0*） — 修复了在创建订单后，异常日志中显示&#x200B;*Column entity_id where子句不明确的*&#x200B;错误的问题。
* **MDVA-21095** （*用于Adobe Commerce >=2.3.0 &lt;2.3.5*） — 修复了在批量属性值更新后查询`INSERT INTO search_tmp`无法结束的问题。
* **MDVA-23845** （*适用于Adobe Commerce >=2.3.2-p2 &lt;2.3.5*） — 修复了在启用JavaScript缩小后无法预览电子邮件模板的问题。
* **MDVA-22026** （*适用于Adobe Commerce >=2.3.2 &lt;2.3.4*） — 修复了从CSV文件导入产品（包括来自外部URL的图像）失败的问题。
* **MDVA-22383** （*适用于Adobe Commerce >=2.3.0 &lt;2.3.4*） — 修复了保存产品耗时较长且页面会中断的问题。
* **MC-41359** （*适用于Adobe Commerce >=2.3.6-p1 &lt;2.3.7， >=2.4.2 &lt;2.4.3*） — 修复了SameSite Cookie参数设置不正确的问题。

## v1.0.19 {#v1-0-19}

* **MDVA-33614** （*用于Adobe Commerce 2.4.1*） — 修复了页面生成器引发以下错误的问题： *启动页面生成器时出错。 请咨询您的技术支持联系人。*
* **MDVA-35356** （*适用于Adobe Commerce >=2.3.0 &lt;2.4.3*） — 修复了取消部分开票的订单后，商店退款不正确的问题。
* **MDVA-33289** （*适用于Adobe Commerce >=2.4.0 &lt;2.4.3*） — 修复了在启用[!DNL Google Tag Manager]的情况下，在结帐期间在帐单地址UI中显示原始JavaScript代码的问题。
* **MDVA-35982** （*适用于Adobe Commerce >=2.3.0 &lt;2.4.3*） — 修复了仅限特定网站的管理员用户无法为同一网站上下达的订单创建装运的问题。
* **MDVA-35155** （*适用于Adobe Commerce >=2.3.0 &lt;2.3.6*） — 修复了在选项标题更改时无法购买捆绑产品的问题。
* **MDVA-35910** （*适用于Adobe Commerce >=2.4.1 &lt;2.4.3*） — 修复了在禁用“以客户身份登录”功能后无法创建新客户帐户的问题。
* **MDVA-34474** （*适用于Adobe Commerce >=2.3.0 &lt;2.4.3*） — 修复了使用API将产品添加到申购单列表时出现的问题。
* **MDVA-34591** （*适用于Adobe Commerce >=2.3.0 &lt;2.4.3*） — 修复了购物车规则折扣计算&#x200B;*最大数量折扣应用于*&#x200B;和&#x200B;*折扣数量步骤（购买X）*&#x200B;不正确的问题。
* **MDVA-33704** （*适用于Adobe Commerce >=2.4.0 &lt;2.4.3*） — 修复了&#x200B;*店内提货*&#x200B;配送选项在配置为可用后无法显示的问题。
* **MDVA-34928** （*适用于Adobe Commerce >=2.3.5 &lt;2.3.5-p2*） — 修复了从付款中删除商店信用后无限期显示页面加载程序的问题。
* **MDVA-35254** （*适用于Adobe Commerce >=2.3.1 &lt;2.4.3*） — 修复了签出期间验证码的问题。
* **MDVA-35569** （*适用于Adobe Commerce >=2.3.4 &lt;2.4.2*） — 修复了在指定状态时GraphQL响应中未填充&#x200B;*已修复的产品税*&#x200B;字段的问题。
* **MDVA-35847** （*适用于Adobe Commerce >=2.4.1 &lt;2.4.3*） — 修复了在使用自定义客户属性时“公司用户”表单中断的B2B问题。
* **MDVA-31307** （*适用于Adobe Commerce >=2.4.0 &lt;2.4.2*） — 修复了某些类别上因缓存块的动态CSP白名单问题而出现&#x200B;*内存不足*&#x200B;错误的问题。

## v1.0.18 {#v1-0-18}

* **MDVA-32655** （*用于Adobe Commerce >=2.3.0 &lt;2.4.3*） — 删除多个产品后，将消费者`quoteItemCleaner`的不正确&#x200B;*进行中*&#x200B;消息状态修复为正确的&#x200B;*完成*&#x200B;消息。
* **MDVA-34102** （*适用于Adobe Commerce >=2.3.0 &lt;2.4.3*） — 修复了产品网格和“管理”区域的“编辑产品”页面上禁用产品的默认库存数量为零。
* **MDVA-35286** （*适用于Adobe Commerce >=2.4.0 &lt;2.4.2*） — 修复了以下问题：如果客户在购物车中捆绑了产品，并且从“多个地址”签出切换到“单一页面”签出，则会出现错误。
* **MDVA-35312** （*适用于Adobe Commerce >=2.4.1-p1 &lt;2.4.2*） — 在空GraphQL请求时修复响应代码500。
* **MDVA-34189** （*适用于Adobe Commerce >=2.3.4 &lt;2.4.3*） — 修复了在加载“管理类别”页面时[!DNL Visual Merchandiser]查询出现503首字节超时的问题。
* **MDVA-34695** （*适用于Adobe Commerce >=2.3.0 &lt;2.4.1*） — 删除类别后修复了负数`children_count`。

## v1.0.17 {#v1-0-17}

* **MDVA-34012** （*适用于Adobe Commerce >=2.3.1 &lt;2.4.3*） — 修复了在应用计划更改后清除&#x200B;*使用默认值*&#x200B;复选框的问题。 一旦计划的更改不再有效，问题即出现。
* **MDVA-35064** （*适用于Adobe Commerce >=2.3.3 &lt;2.4.3*） — 修复了通过API创建的可配置产品无法生成URL重写的问题。
* **MDVA-34943** （*适用于Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修复了快速订单缓存之前输入的SKU的问题。
* **MDVA-35197** （*适用于Adobe Commerce >=2.3.5 &lt;2.4.0*） — 修复了以下问题：如果之前添加的产品缺货，则使用GraphQL添加到购物车时出现错误。
* **MDVA-34850** （*适用于Adobe Commerce >=2.3.1 &lt;2.4.0*） — 修复了可配置产品的缺货选项未显示而非显示为删除的问题。
* **MDVA-34867** （*用于Adobe Commerce >=2.3.0 &lt;2.4.3*） — 修复了计划更新的条件字段集值未保存的问题。
* **MDVA-35092** （*适用于Adobe Commerce >=2.3.5 &lt;2.4.3*） — 修复了由于已弃用[!DNL Vimeo] API，用户无法添加[!DNL Vimeo]视频的问题。

## v1.0.16 {#v1-0-16}

* **MDVA-33453** （*适用于Adobe Commerce >=2.3.6 &lt;2.4.3*） — 修复了当匹配的产品对每个网站的价格不同时，页面生成器产品内容类型预览中断的问题。
* **MDVA-32634** （*用于Adobe Commerce ^2.3.1*） — 修复了在层次结构中移动类别后，分配给所有商店的类别的`url_path`未更改的问题。
* **MDVA-33344** （*用于Adobe Commerce ^2.3.0*） — 修复了使用硬编码的`rma_item`实体默认属性集ID而不是来自数据库的值的问题。
* **MDVA-34192** （*适用于Adobe Commerce >=2.3.4 &lt;2.4.3*） — 修复了使用dd/mm/yyyy格式无法修改/指定客户出生日期的问题。
* **MDVA-34847** （*用于Adobe Commerce ^2.3.0*） — 修复了具有自定义权限的管理员用户的管理员集合中，SQL条件的存储ID类型转换的整数。
* **MDVA-34886** （*用于Adobe Commerce ^2.3.2*） — 修复了将&#x200B;*权重*&#x200B;产品属性配置为可搜索时，搜索未返回结果的问题。

## v1.0.15 {#v1-0-15}

* **MDVA-33559** （*适用于Adobe Commerce >=2.3.0 &lt;2.4.3*） — 修复了[!DNL PayPal Payflow Pro]付款失败并出现重定向参数列表格式错误的问题。
* **MDVA-34023** （*适用于Adobe Commerce >=2.3.0 &lt;2.4.3*） — 修复了错误&#x200B;*在访客的浏览器上不会随机显示具有addressId*&#x200B;的此类实体的问题。
* **MDVA-32759** （*适用于Adobe Commerce >=2.3.1 &lt;2.4.3，带有B2B扩展*） — 修复了共享目录删除现有层定价的问题。
* **MDVA-33482** （*用于Adobe Commerce ^2.3.5*） — 修复了在生成针对部分发票的贷项通知单时，导致对总订单计税，而不是对该部分发票计税的问题。
* **MDVA-33393** （*用于Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修复了错误&#x200B;*所提供的国家/地区ID不存在*。
* **MDVA-33632** （*适用于Adobe Commerce >=2.3.0 &lt;2.3.7*） — 修复了异常消息&#x200B;*此产品缺货*&#x200B;在尝试重新订购缺货产品时，现在向管理员用户显示。
* **MDVA-34469** （*适用于Adobe Commerce >=2.4.1 &lt;2.4.2*） — 修复了在使用多个商店视图时，客户购物车上的GraphQL突变失败的问题。
* **MDVA-33976** （*适用于Adobe Commerce >=2.3.0 &lt;2.3.7*） — 修复了从捆绑包产品中删除第二个选项后，在店面中显示捆绑包产品缺货的问题。
* **MDVA-33894** （*适用于Adobe Commerce >=2.4.0 &lt;2.4.1，带有B2B扩展*） — 修复了快速订购功能的多个问题，包括添加和删除多个产品以及SKU区分大小写。
* **MDVA-27664** （*适用于Adobe Commerce >=2.3.4 &lt;2.3.6*） — 修复了客户注册表单中显示错误的问题： *错误 — 出生日期不应晚于今天。*
* **MDVA-33970** （*适用于Adobe Commerce >=2.3.4 &lt;2.4.2*） — 修复了将价格属性的范围设置为网站时，贷项通知单中存在错误货币符号的问题。
* **MDVA-33992** （*适用于Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修复了B2B特殊定价在结账期间显示不正确的问题。
* **MDVA-34100** （*适用于Adobe Commerce >=2.3.4 &lt;2.4.2，带有B2B扩展*） — 修复了无法从公司结构页面创建公司帐户的问题。

## v1.0.14 {#v1-0-14}

* **MDVA-31969** （*适用于Adobe Commerce >=2.3.3 &lt;2.3.5， >=2.4.0 &lt;2.4.2*） — 修复了从CSV文件导入产品后重复图像的问题。
* **MDVA-33382** （*适用于Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修复了从类别中删除产品后索引器失效的问题。
* **MDVA-28511** （*适用于Adobe Commerce >=2.3.5 &lt;2.3.6*） — 修复了当“名称”字段包含某些字符（如重音大写字母）时无法完成[!DNL PayPal]签出的问题。
* **MDVA-31519** （*适用于Adobe Commerce >=2.3.5 &lt;2.3.6*） — 修复了在使用全网站销售规则时来宾结账中的等待超时问题。
* **MDVA-33281** （*适用于Adobe Commerce >=2.3.4 &lt;2.3.6*） — 修复了由于SKU参数类型错误而导致`inventory:reservation:list-inconsistencies`中出现严重错误的问题。
* **MDVA-24201** （*适用于Adobe Commerce >=2.3.0 &lt;2.3.5*） — 修复了在手动重新编制索引之前，价格无法反映计划购物车价格规则的问题。
* **MDVA-32694** (*用于Adobe Commerce >=2.3.0 &lt;2.3.6 || >= 2.4.0 &lt;2.4.2*) — 修复了管理员用户无法将产品添加到可协商报价的问题（如果产品与非默认商店相关）。
* **MDVA-33516** （*适用于Adobe Commerce >=2.3.0 &lt;2.3.6*） — 修复了在申请列表中编辑捆绑产品导致错误的问题。
* **MDVA-33975** （*适用于Adobe Commerce >=2.3.4 &lt;2.4.2*） — 修复了GraphQL请求中与价格计算相关的多个问题。

## v1.0.13 {#v1-0-13}

* **MDVA-30858** （*适用于Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修复了&#x200B;**报表** > **销售** > **[!DNL PayPal]**&#x200B;结算下未按预期提供[!DNL PayPal]结算报表的问题。
* **MCP-87** （*用于Adobe Commerce >=2.3.1 &lt;2.4.2*） — 改进了大型配置文件的类别产品和库存索引器的索引时间。
* **MDVA-33106** （*适用于Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修复了在执行cron `run`命令后擦除重新计划产品更改的问题。
* **MDVA-19391** （*用于Adobe Commerce >=2.3.0 &lt;2.3.5*） — 修复了`analytics_collect_data`由于`catalog_category_entity_text`表中的NULL描述记录而引发错误的问题。
* **MDVA-20376** （*适用于Adobe Commerce >=2.3.2 &lt;2.3.4*） — 修复了在下订单后登录的客户在`exception.log`中&#x200B;*没有客户识别码为1*&#x200B;的此类实体错误的问题。
* **MDVA-23764** （*用于Adobe Commerce >=2.3.2 &lt;2.3.5*） — 修复了`JsFooterPlugin.php`中影响动态块显示的错误。
* **MDVA-13203** （*用于Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修复了在完全重新索引后出现&#x200B;*完整性约束违规search_tmp_ table*&#x200B;错误的问题。
* **MDVA-23426** （*适用于Adobe Commerce >=2.3.3 &lt;2.3.5*） — 修复了Adobe Commerce发送的通知电子邮件包含空白正文且内容被添加为附件的问题。
* **MDVA-22150** （*适用于Adobe Commerce >=2.3.1 &lt;2.3.4*） — 修复了以下问题：如果在Admin中禁用了可配置产品，则使用购物车中可配置产品并应用了优惠券的客户无法登录。
* **MDVA-32545** （*适用于Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修复了在从管理员创建订单时未自动发送发票的问题。
* **MDVA-32714** （*适用于Adobe Commerce >=2.3.4 &lt;2.4.1*） — 修复了客户组价格在GraphQL产品查询中不起作用的问题。

## v1.0.12 {#v1-0-12}

* **MDVA-31399** （*用于Adobe Commerce >=2.3.2 &lt;2.4.2*） — 添加&#x200B;*小计(包括 税额)*&#x200B;用于定价规则条件的选项。
* **MDVA-31236** （*适用于Adobe Commerce >=2.4.0 &lt;2.4.2*） — 修复了具有自定义资源访问权限的管理员无法设置2FA或登录的问题。
* **MDVA-30845** （*适用于Adobe Commerce >=2.3.5 &lt;2.3.7*） — 修复了&#x200B;*抱歉，当无法连接到UPS XML/USPS/DHL时，此订单目前没有引号可用*&#x200B;错误且没有其他送货方法可用的问题。
* **MDVA-32133** （*适用于Adobe Commerce >=2.4.0 &lt;2.4.1*） — 修复了在某些情况下无法从页面生成器加载媒体集的问题。
* **MDVA-12304** （*用于Adobe Commerce >=2.3.0*） — 将最大Cookie数量从50增加到200。
* **MDVA-32632** （*适用于Adobe Commerce >=2.3.2 &lt;2.3.5*） — 修复了订单出现在付款系统中，但未出现在Adobe Commerce中的问题。
* **MDVA-32449** (*用于Adobe Commerce >=2.3.0 &lt;2.3.6 || 2.4.0 || >=2.4.1 &lt;带有B2B扩展的2.4.2*) — 修复了订单历史记录加载非常缓慢或完全不加载的问题。
* **MDVA-32739** （*适用于Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修复了启用异步电子邮件通知会发送旧销售电子邮件的问题。

## v1.0.11 {#v1-0-11}

* **MC-38509** （*适用于Adobe Commerce 2.3.6、2.4.1*） — 修复了在更正&#x200B;*新建客户帐户*&#x200B;表单中的无效数据后，*创建帐户*&#x200B;按钮保持禁用状态的问题。
* **MDVA-31006**（*适用于Adobe Commerce 2.3.0、2.3.1*） — 修复了使用[!DNL Paypal Express]付款下订单后出现重复订单的问题。
* **MDVA-25602** （*适用于Adobe Commerce 2.3.0*） — 修复了[!DNL PayPal Payflow Pro]付款方法的问题，并在Chrome 80浏览器和API响应重定向到客户登录页面中将Cookie默认视为`SameSite=Lax`。

## v1.0.10 {#v1-0-10}

修补程序版本的小修复

## v1.0.9 {#v1-0-9}

* **MDVA-31363** （*适用于Adobe Commerce >=2.3.2 &lt;2.4.2*） — 修复了在使用&#x200B;*整个购物车的固定金额折扣*&#x200B;操作时，带优惠券的购物车价格规则不通过GraphQL应用的问题。
* **MDVA-30889** （*适用于Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修复了在使用虚拟和简单产品作为选项开具捆绑包发票后发生错误的问题。
* **MDVA-31791** （*用于Adobe Commerce >=2.3.4 &lt;2.3.5*） — 在使用目标规则或链接的产品时，提高产品页面的性能。
* **MDVA-31168** （*适用于Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修复了产品导出CSV文件未显示，且存在内存分配错误的问题。
* **MDVA-32313** （*用于Adobe Commerce >=2.3.0 &lt;2.3.4*） — 修复了使用错误的配置选项将可配置产品添加到愿望清单的问题。
* **MDVA-31759** （*适用于Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修复了在CSV导入过程中，产品未使用&#x200B;*下拉列表*&#x200B;和&#x200B;*textarea*&#x200B;属性值更新的问题。
* **MDVA-32012** （*适用于Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修复了韩国和阿根廷的邮政编码无法验证的问题。
* **MDVA-31640** (*用于Adobe Commerce >=2.3.1 &lt;2.3.6 || >=2.4.0 &lt;2.4.1*) — 修复了无法通过REST API更新特殊价格的问题。
* **MDVA-28651** (*用于Adobe Commerce >=2.3.0 &lt;2.3.6 || >2.4.0（带有B2B扩展*） — 修复了通过REST API加载可转让报价时出现性能问题的情况。

## v1.0.8 {#v1-0-8}

* **MDVA-31242** （*适用于Adobe Commerce >=2.3.0 &lt;2.4.1，带有B2B扩展*） — 修复了贷项通知单网格中显示错误货币符号的问题。
* **MDVA-31295** （*适用于Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修复了完成部分订单并对项目征税时未计算奖励点数的问题。
* **MDVA-30112** （*适用于Adobe Commerce >=2.3.4 &lt;2.4.2*） — 修复了订单数超过&#x200B;*bunch-size*&#x200B;值的问题，Adobe Commerce将状态为&#x200B;*待处理*&#x200B;的订单视为不一致。
* **MDVA-31150** （*适用于Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修复了使用Rest API调用过帐发票，并且使用商店信用卡和礼品卡帐户支付部分订单时，GET Invoice Rest API调用未返回商店信用卡和礼品卡余额的问题。
* **MDVA-30963** （*适用于Adobe Commerce >=2.3.2 &lt;2.4.2*） — 修复了以下问题：产品筛选结果设置为仅包含为Admin中的&#x200B;*所有商店视图*&#x200B;范围指定的值，其中包括在商店视图级别上覆盖了值的产品。
* **MDVA-29954** (*用于Adobe Commerce >=2.3.0 &lt;2.3.6 || 2.4.0 || 2.4.2，带有B2B扩展*) — 修复了&#x200B;*新的公司注册请求*&#x200B;和&#x200B;*您已链接到公司*&#x200B;电子邮件从错误地址发送的问题。
* **MDVA-28357** (*用于Adobe Commerce >=2.3.2 &lt;2.3.6 || >=2.4.0 &lt;2.4.1*) — 将标准分析器替换为[!DNL ElasticSearch]索引中SKU字段的自定义分析器，并使用关键字tokenizer ，以使通配符搜索查询适用于包含连字符(“ — ”)的SKU。

## v1.0.7 {#v1-0-7}

* **MDVA-30972** （*适用于Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修复了在使用WebApi创建部分装运后，自定义订单状态更改为&#x200B;*正在处理*&#x200B;的问题。
* **MDVA-30428** （*适用于Adobe Commerce >=2.3.4 &lt;2.3.5*） — 修复了以下问题：如果将该产品分配给自定义库存源，则客户无法将产品添加到愿望清单。
* **MDVA-30594** （*适用于Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修复了在配置FPT时无法在签出期间保存具有多个地址的订单的问题。
* **MDVA-29148** （*适用于Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修复了在通过API调用创建产品时的问题，如果有效负载中未提供任何值，则`\Magento\Eav\Model\Entity\Attribute\Backend\ArrayBackend` （如Multiselect）类型的产品自定义属性不会使用其默认值。
* **MDVA-30837** （*适用于Adobe Commerce >=2.3.1 &lt;2.3.5*） — 在免运费方法配置中添加了配置设置&#x200B;*含税金额：是/否*。 当&#x200B;*含税金额*&#x200B;设置为&#x200B;*是*&#x200B;时，最小订单金额计算为小计+税。 当&#x200B;*含税金额*&#x200B;设置为&#x200B;*否*&#x200B;时，最小订单金额计算为小计
* **MDVA-25028** (*用于Adobe Commerce >=2.3.2 &lt;2.3.3 || >=2.3.5 &lt;2.3.6*) — 修复了在触发欺诈过滤器时，使用[!DNL PayPal Payflow Pro]下达的订单未设置为可疑欺诈状态的问题。
* **MDVA-31224** （*用于Adobe Commerce >=2.3.3 &lt;2.3.5*） — 改进捆绑产品的`catalog_product_price`重新索引操作的性能。
* **MDVA-31321** （*用于Adobe Commerce >=2.3.2 &lt;2.3.5*） — 修复了在选择&#x200B;*显示全部*&#x200B;时出现的空白页（错误）。 [!DNL Elasticsearch]返回较大的产品ID列表。 在此方案中，order by子句将转换为不正确的SQL格式。
* **MDVA-30815** （*适用于Adobe Commerce >=2.3.2 &lt;2.3.4*） — 修复了以下问题：当您更改搜索结果页面上应显示的搜索结果数量时，Adobe Commerce会显示一个空白页。 当您更改每页查看的搜索结果数时，[!DNL Elasticsearch]现在可以正确显示类别页中的结果。
* **MDVA-30782** （*适用于Adobe Commerce >=2.3.5 &lt;2.4.2*） — 修复了在不考虑购物车规则的情况下显示动态块的问题。
* **MDVA-31021** （*用于Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修复了`module-catalog-import-export/Model/Import/Product/Option.php`中存在性能问题的情况。 如果`catalog_product_option`表中的记录数超过~100,000条，则验证单个产品的新CSV所花费的时间将少于10秒。
* **MDVA-31007** （*适用于Adobe Commerce >=2.4.0 &lt;2.4.1*） — 修复了自定义地址属性在“我的帐户”区域和后端的订单详细信息页面中无法正确显示的问题。
* **MDVA-29389** （*用于Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修复了高级报表的问题，其中`analytics_collect_data` cronjob指示： *端口必须在主机参数中配置（如localhost：3306）*。
* **MDVA-31343** （*适用于Adobe Commerce >=2.3.4 &lt;2.3.6*） — 修复了在计划类别时已删除的正文类`page-layout-category-full-width`存在的问题。
* **MDVA-30945** （*适用于Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修复了在更新购物车`Call to a member function getValue() on null in module-configurable-product CartItemProcessor.php`时收到严重错误消息的问题。

## v1.0.6 {#v1-0-6}

* **MDVA-28993** （*用于Adobe Commerce >=2.3.4 &lt;2.4.0*） — 实现&#x200B;*最小值应与*&#x200B;功能和对[!DNL Elasticsearch]引擎的部分搜索相匹配。 解决了搜索查询中连字符的问题。
* **MDVA-30102** （*适用于Adobe Commerce >=2.3.2 &lt;=2.4.0*） — 修复了布局缓存没有TTL时Redis缓存快速增长的问题。
* **MDVA-30599** （*适用于Adobe Commerce >=2.3.4 &lt;=2.4.0*） — 修复了使用API创建的访客报价错误地标记为已登录客户的报价的问题。
* **MDVA-29446** （*适用于Adobe Commerce >=2.3.3 &lt;=2.4.0*） — 修复了在结账期间不适用的配送方式价格显示为零的问题。
* **MDVA-30357** （*适用于Adobe Commerce >=2.3.2 &lt;=2.4.0*） — 修复了在通过cron生成Sitemap时创建错误图像URL的问题。
* **MDVA-30565** （*适用于Adobe Commerce >=2.3.2 &lt;=2.3.3-p1*） — 修复了以下问题：*如果启用了永久购物车，则店面结帐时不会向访客客户显示此类卡式id = 0*&#x200B;错误。
* **MDVA-29787** （*适用于Adobe Commerce >=2.3.0 &lt;=2.4.0*） — 修复了当&#x200B;*是*&#x200B;条件之一用于定义要显示的产品时，相关产品的目标规则无法工作的问题。
* **MDVA-30977** （*适用于Adobe Commerce >=2.3.4 &lt;=2.3.5-p2*） — 修复了重新索引后类别中缺少随机产品的问题。
* **MDVA-28202** （*适用于Adobe Commerce >=2.3.4 &lt;=2.4.2*） — 修复了在使用MSI时，分层导航无法正确筛选可配置产品的问题。
* **MDVA-28300** （*适用于Adobe Commerce >=2.3.0 &lt;2.3.6*） — 修复了GQL请求未反映目录价格规则中的价格更改的问题。
* **MDVA-31006** （*适用于Adobe Commerce >=2.3.2 &lt;=2.4.2*） — 修复了使用[!DNL Paypal Express]付款下订单后出现重复订单的问题。

## v1.0.5 {#v1-0-5}

* **MDVA-30841** (*用于Adobe Commerce >=2.3.4 &lt;2.3.6 || 2.4.0*) — 修复了分层导航的问题，该问题导致如果使用[!DNL Elasticsearch]作为搜索引擎，则分层导航中不包含布尔类型产品属性的&#x200B;*No*&#x200B;值。
* **MDVA-28191** （*适用于Adobe Commerce >=2.3.3 &lt;2.4.2*） — 修复了在通过管理员创建订单期间未加载任何付款方法的问题。
* **MDVA-29959** （*适用于Adobe Commerce >=2.3.0 &lt;=2.3.3-p1，带有B2B扩展*） — 修复了具有&#x200B;*公司*&#x200B;权限的受限制管理员用户不允许删除公司帐户的问题。
* **MDVA-30265** （*适用于Adobe Commerce >=2.3.3 &lt;2.4.2*） — 修复了在创建发票后装运跟踪链接停止工作的问题。
* **MDVA-28409** (*用于Adobe Commerce >=2.3.4 &lt;2.3.6 || 2.4.0*) — 修复了数据库中过期的引号数量巨大时，`sales_clean_quotes` cron作业失败并出现&#x200B;*内存不足*&#x200B;错误的问题。
* **MDVA-30593** （*用于Adobe Commerce >=2.3.0 &lt;2.3.4*） — 修复了未清理根据“报价生存期”设置过期的报价的问题。
* **MDVA-30107** （*适用于Adobe Commerce >=2.3.0 &lt;2.3.6*） — 修复了将其他基本URL用于商店视图时，商店切换器无法按预期工作的问题。
* **MDVA-28763** （*适用于Adobe Commerce >=2.3.2 &lt;2.3.4*） — 修复了使用REST API多次更新产品信息后产品图像重复的问题。
* **MDVA-30284** （*用于Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修复了目录搜索索引器由于以下&#x200B;*[!DNL Elasticsearch]错误而失败的问题：已超过索引中字段总数的限制。*
* **MDVA-29042** （*适用于Adobe Commerce >=2.3.3 &lt;=2.3.4-p2，带有B2B扩展*） — 修复了在将新产品添加到共享目录后目录权限自动更改为&#x200B;*允许*&#x200B;的问题。
* **MDVA-30428** （*适用于Adobe Commerce >=2.3.3 &lt;2.4.2*） — 修复了以下问题：如果将该产品分配给自定义库存源，则客户无法将产品添加到愿望清单。
* **MDVA-28661** （*适用于Adobe Commerce >=2.3.0 &lt;2.4.2，带有B2B扩展*） — 修复了在更改公司管理员后，“公司用户”公司帐户部分中引发错误的问题。

## v1.0.4 {#v1-0-4}

* **MDVA-30195** （*适用于Adobe Commerce 2.3.1 - 2.3.4-p2*） — 修复了数据库名称太长时导致cron作业失败，进而导致前端未更新类别的问题。
* **MDVA-30106** （*用于Adobe Commerce ^2.3.0*） — 修复了结账期间付款未加载&#x200B;*JS控制台中出现*&#x200B;错误“无法读取null的属性‘长度’”的问题。
* **MDVA-28656** (*用于Adobe Commerce >=2.3.1 &lt;2.3.6 || >=2.4.0 &lt;2.4.2*) — 修复了以下问题：如果下订单时不需要付款信息（例如，100%折扣），并且为订单创建了发票，则订单状态将更改为&#x200B;*已关闭*&#x200B;而不是“完成”。
* **MDVA-30209** （*适用于Adobe Commerce 2.3.0 - 2.3.3-p1*） — 修复了客户更新其帐户信息时客户组更改为默认的问题。
* **MDVA-30123** （*用于Adobe Commerce >=2.3.4 &lt;2.4.2*） — 修复了无法为GraphQL查询正确翻译属性选项标签的问题。
* **MDVA-29996** （*适用于Adobe Commerce >=2.3.3 &lt;2.4.2*） — 修复了在启用类别权限后，类别页面不会由全页缓存的问题。
* **MDVA-30164** （*适用于Adobe Commerce >=2.3.1 &lt;2.4.2*） — 修复了存在自定义客户属性时无法从客户网格导出客户记录的问题。
* **MDVA-30444** （*适用于Adobe Commerce >=2.3.0 &lt;2.4.1*） — 修复了使用GraphQL下订单时不会发送确认电子邮件的问题。
* **MDVA-30490** （*适用于Adobe Commerce 2.3.4 - 2.3.5-p2*） — 修复了以下问题：如果其中一个产品的简短描述为空，则产品比较会引发500错误页面。
* **MDVA-30232** （*适用于Adobe Commerce >=2.3.1 &lt;2.4.1*） — 修复了原始订单包含礼品卡时无法重新订购的问题。
* **MDVA-29965** （*适用于Adobe Commerce >=2.3.3 &lt;2.4.0*） — 修复了将产品添加到购物车时，客户收到“无效的表单密钥”错误的问题。
* **MDVA-30008** （*适用于Adobe Commerce >=2.3.0 &lt;2.4.2*） — 修复了无法通过管理API为公共目录中的产品下订单的B2B问题。
* **MDVA-22469** （*适用于Adobe Commerce 2.3.2-p2 - 2.3.3-p1*） — 修复了以下问题：升级到Adobe Commerce 2.3.3后，页面生成器在“管理”面板中无法正常工作，并且某些JS和CSS文件无法加载。
* **MC-35984** （*适用于Adobe Commerce >=2.4.0 &lt;2.4.1*） — 修复了在为退货授权(RMA)创建配送标签后，商家无法与“退货”页面上的任何页面元素交互的问题。

## v1.0.3 {#v1-0-3}

* **MDVA-25602** （*适用于Adobe Commerce 2.3.0 - 2.3.4*） — 修复了[!DNL PayPal Payflow Pro]付款方法的问题，并在Chrome 80浏览器和API响应重定向到客户登录页面中将Cookie默认视为`SameSite=Lax`。
* **MDVA-26694** (*用于Adobe Commerce >=2.3.0 &lt;2.3.6 || 2.4.0*) — 修复了产品和目录缓存每天过期的问题，但过期时间安排不同。
* **MDVA-27825** （*适用于Adobe Commerce >=2.3.0 &lt;2.4.1*） — 修复了因内存泄漏导致导出大量数据失败的问题。
* **MDVA-29085** （*用于Adobe Commerce >=2.3.0 &lt;=2.3.5-p1*） — 修复了B2B问题：如果公司是API创建的，则不会发送任何所需的新公司电子邮件。
* **MDVA-29344** （*适用于Adobe Commerce >=2.3.5 &lt;=2.4.0-p1*） — 修复了页面生成器在将文本从标题元素复制到文本元素后卡住的问题。
* **MDVA-29835** （*适用于Adobe Commerce >2.3.1 &lt;2.4.2*） — 修复了礼品卡订单包含两个代码而不是一个代码的问题。
* **MDVA-30052** （*用于Adobe Commerce >=2.3.2-p2 &lt;2.3.5*） — 修复了私有内容（本地存储）未正确填充而导致性能问题的情况。
* **MDVA-30131** (*用于Adobe Commerce >=2.3.4 &lt;2.3.6 || 2.4.0*) — 修复了分层导航的问题，该问题导致如果使用[!DNL Elasticsearch]作为搜索引擎，则分层导航中不包含布尔类型产品属性的&#x200B;*No*&#x200B;值。
* **MDVA-35514** （*适用于Adobe Commerce >=2.4.0 &lt;2.4.1*） — 修复了在“创建包”模式窗口中创建送货标签并将订购的产品添加到包时出现的问题。
