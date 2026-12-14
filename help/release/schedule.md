---
title: 修补程序发布计划
description: 了解Adobe何时计划为每个受支持的Adobe Commerce发行行发布每月安全修补程序、独立关键安全修补程序和其他修补程序。
exl-id: ae1e09cd-966f-44a3-9e4d-b90bb838429d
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
source-git-commit: 9fc4df3f46ed65affd2994085f784a795bd3b35d
workflow-type: tm+mt
source-wordcount: '1027'
ht-degree: 3%
---

# 修补程序发布计划

Adobe不断努力在使产品升级变得简单且可预测，同时更快地为早期采用者提供改进之间找到合适的平衡（请参阅[版本控制策略](versioning-policy.md)）。

此时间表的目的是提供Adobe计划何时宣布核心Adobe Commerce PHP应用程序的每个受支持发行行的[修补程序](versioning-policy.md#patch-release)的发布日期。 修补程序版本提供了升级核心代码库的机会，可确保您的平台安全、可靠且高性能。

>[!NOTE]
>
>要了解有关新功能、云基础架构和可扩展性版本的更多信息，请参阅[Adobe Commerce Services](https://experienceleague.adobe.com/zh-hans/docs/commerce/user-guides/release-information/release-notes-all)版本文档。

除了此页面上列出的计划质量、安全性和测试版修补程序之外，Adobe还通过[质量修补程序工具](../tools/quality-patches-tool/usage.md)提供对[单个修补程序](versioning-policy.md#individual-patch)的访问。 该工具允许您应用、还原和查看有关已安装Adobe Commerce版本可用的所有单个修补程序的一般信息。

Adobe Commerce补丁发行版本基于以下准则发布：

- **隔离关键安全修复** — 从2027年1月开始，Adobe将每月发行[个隔离关键安全修复](versioning-policy.md#isolated-critical-security-fix)，用于标准或扩展支持中的发行行。 只有在需要解决通用漏洞评分系统(CVSS)得分较高的严重漏洞的几个月后，Adobe才会发布这些修复&#x200B;**&#x200B;**。 几个月内不会发布任何孤立的关键安全修复，也不会出现此类漏洞。 为帮助确保尽快修复严重漏洞，除了累积安全性“ — p”版本外，Adobe还发布这些独立的修复。 在准备安装完整累积安全版本时，客户可以及时应用这些版本进行临时保护。

- **隔离的安全修补程序** — 从2027年1月开始，仅在扩展支持终止后，为Adobe Commerce 2.4.4和2.4.5分别在其[仅限安全的过渡期](lifecycle-policy.md#security-only-transitional-period)内发布非累积的[安全修补程序](versioning-policy.md#isolated-security-patch)。 这些修补程序提供有限的安全修复，不包括质量修复。 客户必须在其版本行上使用最新的安全修补程序版本（最新的`-p`版本），因为独立的安全修补程序将专门针对该版本进行测试。

- **安全修补程序** — 从2027年1月开始，每月为[标准或扩展支持](lifecycle-policy.md)中的所有Adobe Commerce发行行发布[安全修补程序](versioning-policy.md#security-patch-release) （`-p`发行版）。 这些累积修补程序包括适用发行行以前发布的所有安全性、合规性和质量修补程序。 为帮助确保尽快修复关键漏洞，除了累积安全修补程序（如果适用）之外，Adobe还会发布单独的关键安全修补程序。

- **Patch**—Adobe Commerce 2.4.x LTS版本行的完整[修补程序](versioning-policy.md#patch-release)每年发布一次（3年支持期）。


- **Beta修补程序** — 每年发布一个Adobe Commerce 2.4.x LTS发行行的[Beta修补程序](versioning-policy.md#beta-patch-release)。

有关详细信息，请参阅以下日历。 现有政策下的版本将遵循2026年日历。 2026年11月或12月没有发布孤立的安全补丁。 2027年日历显示从2027年1月开始的每月`-pN`节奏。

>[!BEGINTABS]

>[!TAB 2026]

<!-- The draw.io source for the following image is located here: /help/assets/release/release-calendar.drawio -->

![2026 Adobe Commerce发布日程表按月显示安全补丁和独立的安全补丁程序，11月或12月未发布独立的安全补丁程序。 后面是一个具有相同信息的表。](../assets/release/release-calendar.png)

+++以表格形式查看2026年日历

| 发行日期 | 版本 | 安全修补程序 | 隔离的安全修补程序 |
| --- | --- | --- | --- |
| 一月 | 无 | 无 | 未发布任何内容 |
| 二月 | 无 | 无 | 未发布任何内容 |
| 3月10日 | 2.4.9-beta1 | 2.4.8-p4、2.4.7-p9、2.4.6-p14、2.4.5-p16、2.4.4-p17 | 无 |
| 4月14日 | 无 | 无 | 未发布任何内容 |
| 5月12日 | 2.4.9 | 2.4.8-p5、2.4.7-p10、2.4.6-p15、2.4.5-p17、2.4.4-p18 | 无 |
| 6月9日 | 无 | 无 | 未计划任何计划 |
| 7月14日 | 无 | 无 | 2.4.9, 2.4.8, 2.4.7, 2.4.6, 2.4.5, 2.4.4 |
| 8月11日 | 无 | 无 | 2.4.9, 2.4.8, 2.4.7, 2.4.6, 2.4.5, 2.4.4 |
| 9月8日 | 无 | 无 | 2.4.9, 2.4.8, 2.4.7, 2.4.6, 2.4.5, 2.4.4 |
| 十月13日 | 2.4.10阿尔法 | 无 | 2.4.9, 2.4.8, 2.4.7, 2.4.6, 2.4.5, 2.4.4 |
| 11月10 | 无 | 无 | 未发布独立的安全修补程序。 |
| 十二月8日 | 无 | 无 | 未发布独立的安全修补程序。 |

+++

>[!TAB 2027]

<!-- The draw.io source for the following image is located here: /help/assets/release/release-calendar-2027.drawio -->

![2027 Adobe Commerce发行版日历显示2.4.4和2.4.5的每月安全修补程序、可选隔离关键安全修补程序以及隔离安全修补程序。 后面是一个具有相同信息的表。](../assets/release/release-calendar-2027.png)

>[!NOTE]
>
>9月份的Adobe Commerce `2.4.6-p24`和10月份的`2.4.6-p25`是仅用于安全的发行版本，不提供新的质量修复。 2.4.6纯安保过渡期从2027年9月1日持续到2028年5月31日。

+++以表格形式查看2027年日历

当适用于标准或扩展支持中的发布行时，可能会发布隔离的关键安全修复。

| 发行日期 | 版本 | 安全修补程序 | 隔离的安全修补程序 | 隔离的关键安全修复 |
| --- | --- | --- | --- | --- |
| 1月12日 | 无 | 2.4.9-p1、2.4.8-p6、2.4.7-p11、2.4.6-p16 | 2.4.5, 2.4.4 | 如果适用 |
| 2月8日 | 无 | 2.4.9-p2、2.4.8-p7、2.4.7-p12、2.4.6-p17 | 2.4.5, 2.4.4 | 如果适用 |
| 3月9日 | 无 | 2.4.9-p3、2.4.8-p8、2.4.7-p13、2.4.6-p18 | 2.4.5, 2.4.4 | 如果适用 |
| 4月13日 | 2.4.10-beta1 | 2.4.9-p4、2.4.8-p9、2.4.7-p14、2.4.6-p19 | 2.4.5, 2.4.4 | 如果适用 |
| 5月11日 | 无 | 2.4.9-p5、2.4.8-p10、2.4.7-p15、2.4.6-p20 | 2.4.5, 2.4.4 | 如果适用 |
| 6月8日 | 2.4.10 | 2.4.9-p6、2.4.8-p11、2.4.7-p16、2.4.6-p21 | 无 | 如果适用 |
| 7月13日 | 无 | 2.4.10-p1、2.4.9-p7、2.4.8-p12、2.4.7-p17、2.4.6-p22 | 无 | 如果适用 |
| 8月10日 | 无 | 2.4.10-p2、2.4.9-p8、2.4.8-p13、2.4.7-p18、2.4.6-p23 | 无 | 如果适用 |
| 9月14 | 无 | 2.4.10-p3、2.4.9-p9、2.4.8-p14、2.4.7-p19、2.4.6-p24 | 无 | 如果适用 |
| 十月12日 | 无 | 2.4.10-p4、2.4.9-p10、2.4.8-p15、2.4.7-p20、2.4.6-p25 | 无 | 如果适用 |
| 11月9日 | 无 | 无 | 无 | 如果适用 |
| 十二月14日 | 无 | 无 | 无 | 如果适用 |

+++

>[!ENDTABS]

>[!NOTE]
>
>扩展支持修补程序仅适用于Adobe Commerce客户在扩展支持中的版本行上。 从2027年1月开始，仅在[仅限安全的过渡期](lifecycle-policy.md#security-only-transitional-period)内，发布行的Adobe Commerce客户可以使用隔离的安全修补程序。

## 发布通知渠道

Adobe通过以下渠道通知客户新的修补程序版本：

- [Adobe安全公告与建议](https://www.adobe.com/trust/security/bulletins-and-advisories.html)
- 电子邮件
- 产品内警报

>[!NOTE]
>
> 有关每个次要、补丁和安全版本的发行日期以及常规支持结束日期，请参阅[已发行版本](/help/release/versions.md)。
