---
title: 安装和使用
description: 了解如何使用Quality Patches Tool查看、应用、还原和管理Adobe Commerce的质量修补程序。
exl-id: f9ad37e9-2d0f-4bc8-a98b-6d60b6f56d42
feature: Configuration, Install
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 6388cf7b-8a81-5248-a1e4-7bb57bbe250f
    internal-label: Install
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 5219b4574e819db7cb72abdbdfbe30a562e9120c
workflow-type: tm+mt
source-wordcount: '1065'
ht-degree: 0%
---
# 安装和使用

[[!DNL Quality Patches Tool]](https://github.com/magento/quality-patches) (QPT)提供由Adobe和Magento Open Source社区开发的策划后的质量修复集合。 使用QPT查看、应用、还原和管理Adobe Commerce或Magento Open Source安装的修补程序。

QPT通过在计划产品发布之外跨商家群分发为广泛影响而选择的一组重点修复，来补充常规的Adobe Commerce发布周期。 单个错误修复可能无法通过QPT获得，并且修补程序的可用性因Adobe Commerce版本而异。 如果修补程序不可用，则并不一定表示不支持该问题。

QPT旨在提供有针对性的问题解决方案，而非进行中的维护。 对于长期质量修复策略，请升级到最新支持的Adobe Commerce版本。 QPT修补程序可以解决质量问题，并且不会替换所需的安全更新。 在应用修补程序之前，请使用适用的安全修补程序版本保持安装最新，并遵循[Adobe Commerce安全修补策略](/help/release/security-patching-policy.md)。

QPT不会取代Adobe Commerce升级、安全更新过程或自定义开发。

观看[技术视频](https://experienceleague.adobe.com/docs/commerce-learn/tutorials/tools/quality-patch-tool.html?lang=zh-Hans)，了解如何使用质量修补程序工具。

>[!INFO]
>
>有关将修补程序应用于Adobe Commerce项目的说明，请参阅[应用单个修补程序](#apply-individual-patches)。
>请参阅[[!DNL Quality Patches Tool]：搜索修补程序](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=zh-Hans)以查看已发布的修补程序及其支持的Adobe Commerce版本。

>[!WARNING]
>
>应用大量修补程序可能会增加代码库的复杂性，并使未来升级更加困难。 如有可能，请升级到支持的Adobe Commerce版本，而不是依赖大量单独的修补程序。

## 安装

对于云基础架构上的Adobe Commerce，`magento/quality-patches`包包含在ECE-Tools包中。 对于内部部署和Magento Open Source，请将包添加到您的项目中。

在内部部署或Magento Open Source项目上安装包之前，请安装[[!DNL Git]](https://github.com/git-guides/install-git)或[修补程序](https://man7.org/linux/man-pages/man1/patch.1.html)。 然后将`magento/quality-patches`编辑器包添加到`composer.json`：

```shell
composer require magento/quality-patches
```

## 查看单个修补程序

要查看适用于您的Adobe Commerce版本的修补程序，请执行以下操作：

```shell
./vendor/bin/magento-patches status
```

示例输出：

| Id | 标题 | 类型 | 状态 | 详细信息 |
|--- |--- |--- |--- |--- |
| MAGECLOUD-5069 | 部署期间将禁用FPC | 可选 | 未应用 | 受影响的组件：<br> - magento/module-page-cache |
| MCLOUD-5650 | 从文件读取后保留部署配置 | 可选 | 未应用 | 受影响的组件：<br> - magento/framework |
| MCLOUD-5684 | 分页不起作用 — product_list_limit=all | 可选 | 未应用 | 受影响的组件： - magento/module-elasticsearch |
| MCLOUD-5837 | 修复负载平衡器问题 | 已弃用 | 已应用 | 建议的替换： MC-1 <br>受影响的组件： - magento/framework |
| BUNDLE-2554 | 设置付款信息错误 | 可选 | 未应用 | 受影响的组件： <br>- amzn/amazon-pay-module |
| MC-1 | 修复问题1 | 可选 | 已应用 | 受影响的组件： <br> - magento/module-cms |
| MC-2 | 修复了问题2 | 可选 | 未应用 | 受影响的组件： <br> - magento/module-cms |
| MC-3 | 修复问题3 | 可选 | 未应用 | 必需的修补程序： <br> - MC-2 <br>受影响的组件： <br>- magento/module-cms |
| MC-3-V2 | 更新了问题3的修复，取代了MC-3修补程序 | 可选 | 不适用 | 受影响的组件： <br>- magento/module-cms |

Adobe Commerce 2.3.5。

可用的修补程序由以下因素确定：
- 已安装的Adobe Commerce版本。
- 已安装的QPT版本。
- 修补程序兼容性要求。

### 修补程序类型

| 类型 | 描述 |
|--- |--- |
| 可选 | 对于Adobe Commerce安装，[!DNL Quality Patches Tool]和[Commerce on Cloud Infrastructure Guide > Apply patches](https://experienceleague.adobe.com/docs/commerce-cloud-service/user-guide/develop/upgrade/apply-patches.html?lang=zh-Hans)程序包中的所有修补程序都是可选的。 |
| 已弃用 | 不再建议使用的修补程序，通常已替换为其他修补程序。 如果您已应用修补程序，我们建议您恢复它。 恢复修补程序后，它会从状态表中删除。 |

### 修补程序状态

| 状态 | 描述 |
|--- |--- |
| 已应用 | 已应用该修补程序。 |
| 未应用 | 尚未应用该修补程序。 |
| 不适用 | 由于存在冲突，无法确定修补程序状态。 |

### 补丁程序详细信息

| 详细信息 | 描述 |
|--- |--- |
| 受影响的组件 | 受问题影响的Adobe Commerce模块。 |
| 所需的修补程序 | 所选修补程序正常工作之前必须应用的修补程序。 |
| 推荐的替代方案 | 建议用于替换已弃用修补程序的修补程序。 |

## 应用单个修补程序 {#apply-individual-patches}

>[!WARNING]
>
>在部署到生产环境之前，在开发或暂存环境中测试修补程序。 在应用修补程序之前创建备份。 请参阅[备份和回滚文件系统、介质和数据库](https://experienceleague.adobe.com/docs/commerce-operations/installation-guide/tutorials/backup.html?lang=zh-Hans)。

在应用修补程序之前，请查看修补程序说明，确定问题是否影响您的环境。

要应用单个修补程序，请运行以下命令，其中`ACP2E-XXXX`是在状态表中指定的修补程序ID：

```shell
./vendor/bin/magento-patches apply ACP2E-XXXX
```

还可以通过用空格分隔修补程序ID来应用多个修补程序：

```shell
./vendor/bin/magento-patches apply ACP2E-XXXX ACP2E-YYYY
```

应用补丁程序后，请先清理缓存，然后再验证更改：

```shell
./bin/magento cache:clean
```

>[!INFO]
>
>升级到新的Adobe Commerce版本后，重新应用该版本中未包含的任何修补程序。 请参阅[升级后重新应用修补程序](#re-apply-patches-after-an-upgrade)。 在升级之前，Adobe建议保留应用于项目的修补程序的记录。 此记录可帮助您识别升级后可能需要重新应用的任何修补程序。

## 还原单个修补程序

>[!WARNING]
>
>在部署到生产环境之前，在开发或暂存环境中测试修补程序重新版本。 在还原修补程序之前创建备份。 请参阅[备份和回滚文件系统、介质和数据库](https://experienceleague.adobe.com/docs/commerce-operations/installation-guide/tutorials/backup.html?lang=zh-Hans)。

要还原单个修补程序，请运行以下命令，其中`ACP2E-XXXX`是状态表中指定的修补程序ID：

```shell
./vendor/bin/magento-patches revert ACP2E-XXXX
```

要还原多个修补程序：

```shell
./vendor/bin/magento-patches revert ACP2E-XXXX ACP2E-YYYY
```

还原所有应用的修补程序：

```shell
./vendor/bin/magento-patches revert --all
```

还原修补程序后，请先清理缓存，然后再验证更改：

```shell
./bin/magento cache:clean
```

## 更新QPT

Adobe会定期发布新的单个修补程序。 要访问新发布的修补程序，请将[!DNL Quality Patches Tool]更新到最新版本：

```shell
composer update magento/quality-patches
```

要查看新提供的修补程序，请运行：

>[!TIP]
>
>在最新版本中添加的修补程序将显示在表的底部。

```shell
./vendor/bin/magento-patches status
```

## 升级后重新应用修补程序 {#re-apply-patches-after-an-upgrade}

升级Adobe Commerce后，重新应用升级版本中未包含的任何修补程序。

1. 更新[!DNL Quality Patches Tool]：

   ```shell
   composer update magento/quality-patches
   ```

1. 查看在升级之前维护的先前应用的修补程序的记录。 请参阅[应用单个修补程序](#apply-individual-patches)中的建议。

1. 应用任何仍然需要的修补程序：

   ```shell
   ./vendor/bin/magento-patches apply ACP2E-XXXX
   ```

   单独应用修补程序可简化验证和故障排除。

1. 清理缓存：

   ```shell
   ./bin/magento cache:clean
   ```

   >[!INFO]
   >
   >运行`status`命令时，新版本中包含的修补程序将不再显示在可用修补程序表中。

## 记录

[!DNL Quality Patches Tool]在`<Commerce_root>/var/log/patch.log`文件中记录所有操作。
