---
title: 安全修补策略
description: 了解每月的Adobe Commerce安全修补程序、隔离的关键安全修补程序和隔离的安全修补程序，以及如何应用每个更新。
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
feature_v2:
  - id: b5f00040-57a0-4a6d-a39e-383b1936c2c9
    internal-label: Compliance
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: c32adafa-ed01-4b31-997e-2413013911b0
    internal-label: Integrations
  - id: cc250cf1-34eb-4863-80d0-d170d45ea067
    internal-label: Developer tools
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
subfeature_v2:
  - id: f2261633-201d-46c5-8a66-999e70527a83
    internal-label: PCI
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 4ccfba681106c8eae3da2589dd68335293c0771f
workflow-type: tm+mt
source-wordcount: '1173'
ht-degree: 0%
---
# 安全修补策略

从2027年1月开始，Adobe Commerce将根据每个发行行的生命周期阶段提供安全修复：

- **标准或扩展支持：**&#x200B;通过Composer交付的每月累积安全修补程序版本(`-pN`)。 当存在具有高的常见漏洞评分系统(CVSS)分数的严重漏洞时，Adobe还会发布可选的隔离关键安全修复。
- **仅限安全的过渡期：**&#x200B;适用于Adobe Commerce 2.4.4和2.4.5的有限非累积隔离安全修补程序，仅在扩展支持终止后每个发行行的[仅限安全的过渡期](lifecycle-policy.md#security-only-transitional-period)期间提供。 Adobe Commerce 2.4.6在过渡期间改为接收仅限安全性的`-pN`版本。

## 每月安全补丁发布

从2027年1月开始，Adobe将每月为标准或扩展支持中的发行行发布安全修补程序，作为版本化编辑器包，由`-pN`后缀标识。

这些累积发行版本包括适用发行行的所有以前发布的安全性、合规性和质量修补程序。 客户应升级到最新的安全修补程序版本以保持当前的安全基准。

扩展支持安全修补程序仅向Adobe Commerce客户提供，不向Magento Open Source安装提供。

从2027年9月1日到2028年5月31日，Adobe Commerce 2.4.6在仅限安全的过渡期间继续接收仅限安全的`-pN`版本，而不是单独的安全修补程序。 Adobe未在此期间提供此版本行的新的质量修复，包括修复通过Adobe Commerce支持上报的功能错误。

## 隔离的关键安全修复

从2027年1月开始，当漏洞的CVSS分数为9.0或更高的时候，Adobe将为标准或扩展支持中的发行行每月发布[个隔离的关键安全修复](versioning-policy.md#isolated-critical-security-fix)。 应用它们是可选的，相应的`-pN`版本包括每个修复。 它们不会取代升级到最新的`-pN`版本。 在仅限安全使用的过渡期间，Adobe Commerce 2.4.4和2.4.5会接收独立的安全修补程序，而2.4.6会接收仅限安全使用的`-pN`发行版。

## 仅安全过渡期间隔离的安全补丁程序

从2027年1月开始，仅在延长支持终止后，Adobe Commerce 2.4.4和2.4.5各自的[仅限安全过渡期](lifecycle-policy.md#security-only-transitional-period)内才提供隔离安全修补程序。

独立的安全修补程序仅包含解决一个或多个特定安全漏洞所需的代码，这些代码作为特定的代码差异文件而不是完整的编辑器包提供。

在此期间，独立的安全修补程序将替换符合条件的版本行每月的`-pN`版本。 它们是非累积性的：每个文件仅包含其指定的修复，并且客户必须按所需的顺序应用所有适用的文件。

| Adobe Commerce版本行 | 仅安全过渡期结束 |
| --- | --- |
| 2.4.4 | 2027年5月31日 |
| 2.4.5 | 2027年5月31日 |

仅安全过渡期是在每个合格发行行的扩展支持结束之后出现的一次性、有时间限制的例外。 它为Adobe Commerce 2.4.4和2.4.5以及针对2.4.6的仅用于安全性的`-pN`版本提供了独立的安全修补程序。 在此期间交付方法都不包括质量修复。

## 应用安全更新

根据发布行的支持状态，以下步骤从2027年1月起适用。

### 标准或扩展支持中的发行行

1. 请查看您的发行行的[发行计划](schedule.md)、安全公告和发行说明。

1. 按照[安全修补程序升级说明](../upgrade/implementation/perform-upgrade.md#example---security-patch)，通过编辑器升级到最新的每月`-pN`版本。

1. 在部署到生产环境之前，在暂存环境中验证升级。

>[!NOTE]
>
>从2027年1月开始，如果您无法立即部署累积`-pN`版本，则可以选择应用相应的隔离关键安全修补程序。 该`-pN`版本中包含相同的修复。

### 仅安全过渡期中的释放行

对于Adobe Commerce 2.4.6，请按照[安全修补程序升级说明](../upgrade/implementation/perform-upgrade.md#example---security-patch)，通过编辑器升级到最新的仅限安全性的`-pN`版本。 在部署到生产环境之前，在暂存环境中验证升级。

以下独立的安全修补程序说明仅适用于Adobe Commerce 2.4.4和2.4.5：

1. **确认资格。** 验证您的版本行是否处于其仅安全过渡期内。
1. **查看安全公告和安装说明。** 确定受影响的漏洞、组件和任何修补程序先决条件。
1. **确认您的基线版本。** 隔离的安全修补程序仅针对适用版本行的最新安全修补程序发行版（最新的`-p`版本）进行测试。 在应用独立的修补程序之前，请升级到该基线。
1. **检查已安装的修复。** 使用[Commerce版本工具](../tools/commerce-version-tool/intro.md)识别已安装修补程序和缺少的修补程序。 Cloud客户在手动应用可能已包含的修补程序之前，还应审查其为Commerce版本[&#128279;](https://experienceleague.adobe.com/zh-hans/docs/commerce-on-cloud/user-guide/release-notes/cloud-patches#latest)安装的Cloud修补程序。
1. **按顺序应用所有适用的缺失修补程序。** 按照安装说明操作，并使用与已安装的组件版本匹配的文件。 仅应用最新的独立修补程序不包含以前的修补程序。
1. **验证并部署。** 在暂存环境中测试，通过正常更改流程进行部署，并验证生成的修补程序状态。

## 常见问题解答

以下答案说明了每月安全修补程序发布、隔离的关键安全修复和隔离的安全修补程序的不同之处。

### 2027年，受支持的发行版本系列是否接收独立的安全修补程序？

不适用。 从2027年1月开始，标准或扩展支持中的发行行将改为接收每月累计的`-pN`安全修补程序发行版本，以及可选的隔离关键安全修补程序。 在此之前，现有的隔离安全修补程序策略将保持有效，发行版本将遵循[2026日历](schedule.md)。

### 独立的关键安全修补程序与独立的安全修补程序有何不同？

从2027年1月开始，独立的关键安全修复将为标准或扩展支持中的版本行提供可选的单更新修复，相应的`-pN`版本将包含这些修复。 将仅针对CVSS分数为9.0或更高的漏洞发布它们。 根据此策略，在Adobe Commerce 2.4.4和2.4.5仅用于安全过渡期间，将仅为其提供隔离的安全修补程序。 这两个发行行不接收新的`-pN`发行。 Adobe Commerce 2.4.6在过渡期间改为接收仅安全版本的`-pN`版本。

### 每个旧版本系列是否都会收到独立的安全修补程序？

不适用。 从2027年1月开始，资格将限制为Adobe Commerce 2.4.4和2.4.5，在其发布的仅用于安全的过渡期内，在每个发行行的扩展支持结束后。

### 我是否可以等待累积发行版，而不是应用独立的安全修补程序？

对于Adobe Commerce 2.4.4和2.4.5，在仅限安全的过渡期间，通过独立的安全修补程序而不是每月累积`-pN`发行版来交付修复。 请不要假定以后的累积发行版本包含任一发行行的这些修复。 应用所有适用的隔离安全修补程序或升级到支持的版本。 Adobe Commerce 2.4.6在过渡期间改为接收仅安全版本的`-pN`版本。

### 应用独立的安全修补程序是否会延长发布线的生命周期？

不适用。 应用修补程序不会更改发布的结束日期。 隔离的安全补丁发行在仅安全过渡期结束时停止。

### 此更改是否可以消除紧急修补程序？

不适用。 紧急修补程序是受[Adobe Commerce发布策略](versioning-policy.md#hotfix)控制的单独修补程序类型。 此更改与计划安全更新的交付有关。

## 相关资源

- [Adobe Commerce生命周期政策](lifecycle-policy.md)
- [Adobe Commerce发布策略](versioning-policy.md)
- [修补程序发布计划](schedule.md)
- [Commerce版本工具](../tools/commerce-version-tool/intro.md)
- [Adobe安全公告与建议](https://www.adobe.com/trust/security/bulletins-and-advisories.html)
