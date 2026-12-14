# 密码库项目

{% hint style="success" %}
对应的[官方文档地址](https://bitwarden.com/help/article/managing-items/)
{% endhint %}

## 项目类型 <a href="#item-types" id="item-types"></a>

Bitwarden 能安全存储的不仅仅是用户名和密码。您可以在密码库中存储五种类型的项目：

* **登录**：用于存储用户名和密码的组合，以便在[浏览器扩展](../../autofill/autofill-from/autofill-from-browser-extensions.md)、[iOS App](../../autofill/autofill-from/autofill-from-ios.md) 和 [Android App](../../autofill/autofill-from/autofill-from-android.md) 上轻松自动填充。登录项目还可以存储[通行密钥](../../autofill/more-autofill-options/autofill-passkeys.md)，对于高级用户，还可以存储[验证码](../security-tools/totp.md)。
* **支付卡**：用于存储信用卡或借记卡信息，以便在线结账时[在浏览器扩展和 Android App 上轻松自动填充](../../autofill/more-autofill-options/auto-fill-cards-and-identities.md)。
* **身份**：用于存储身份信息（例如邮寄地址），以便在各种在线表单提交期间[在浏览器扩展和 Android App 上轻松自动填充](../../autofill/more-autofill-options/auto-fill-cards-and-identities.md)。
* **安全笔记**：用于存储您想要保护的任何类型的信息的自由格式文本。
* **SSH 密钥**：使用 Bitwarden [作为 SSH 代理](../../developer-tools/ssh/ssh-agent.md)。

## 添加项目 <a href="#add-items" id="add-items"></a>

{% hint style="success" icon="lightbulb" %}
本文将介绍如何手动添加密码库项目，但对于大多数用户而言，Bitwarden 建议从大多数密码管理器或网页浏览器直接[导入项目](../../../secrets-manager/import-export/import-data.md)到您的密码库中。
{% endhint %}

您可以从任何 Bitwarden App 添加密码库项目：

{% tabs %}
{% tab title="网页 App" %}
选择 <i class="fa-plus">:plus:</i>**添加**按钮，然后选择要创建的项目类型：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/5kGYpHHu4197INxX5kOetu/9e3d87a81e955f96a1a7a1f74f946b39/2026-11-09_14-36-21.png?w=1301&#x26;fm=avif" alt=""><figcaption><p>添加项目</p></figcaption></figure></div>
{% endtab %}

{% tab title="浏览器扩展" %}
选择 <i class="fa-plus">:plus:</i> 按钮，然后选择要创建的项目类型：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/3CGG1jYRfgQqi5UlWuwliO/935a59d4e9d8d2deebaeeed8ce51f6f6/2026-11-09_14-15-11.png?w=1071&#x26;fm=avif" alt=""><figcaption><p>添加项目</p></figcaption></figure></div>
{% endtab %}

{% tab title="移动端" %}
选择 <i class="fa-plus">:plus:</i>**添加**按钮，然后选择要创建的项目类型：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/cMVnILAl9uoih1iTqIHx9/19168711ae327ea490fa51c8d9c27ff3/mobilenew1.png?w=961&#x26;fm=avif" alt=""><figcaption><p>添加项目</p></figcaption></figure></div>
{% endtab %}

{% tab title="桌面端" %}
选择 <i class="fa-plus">:plus:</i>**添加**按钮，然后选择要创建的项目类型：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/7xia34eJyx1K8Gy8IXajQ7/696c0bdb8aef93adb1a3b6fa2aa9fda5/2026-11-09_14-17-32.png?w=1300&#x26;fm=avif" alt=""><figcaption><p>添加项目</p></figcaption></figure></div>
{% endtab %}

{% tab title="CLI" %}
使用 `create` 命令添加新的项目。请参阅 [CLI 文档](../../developer-tools/cli/password-manager-cli.md)以获取更多信息。
{% endtab %}
{% endtabs %}

## 复制项目凭据 <a href="#copy-item-credentials" id="copy-item-credentials"></a>

要复制项目的详细信息：

{% tabs %}
{% tab title="网页 App" %}
将鼠标悬停在项目上，然后选择项目旁边的 <i class="fa-copy">:copy:</i>**复制图标**。此时将出现一个菜单，您可以在其中选择**复制用户名**或**复制密码**：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/45nnuRuxCcsbYiqG0q1kJM/f32bf86fde349b3f1d97f5702341489a/2026-11-09_14-25-29.png?w=1240&#x26;fm=avif" alt=""><figcaption><p>在网页 App 中复制</p></figcaption></figure></div>

您还可以前往**设置** → **外观**，勾选**在密码库中显示快速复制操作**。之后，当您将鼠标悬停在某个项目上时，就会出现图标，方便您将用户名、密码或验证码复制到剪贴板：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/71DuuvJA5TlEBrS28GwaR3/63bc5db8509d8c2e4afdf5b78104a597/2026-11-09_14-25-49.png?w=1302&#x26;fm=avif" alt=""><figcaption><p>在网页 App 中快速复制</p></figcaption></figure></div>
{% endtab %}

{% tab title="浏览器扩展" %}
Bitwarden 浏览器扩展提供了多种[自动填充](../../autofill/autofill-from/autofill-from-browser-extensions.md)方法，包括[复制按钮](../../autofill/autofill-from/autofill-from-browser-extensions.md#copy-credentials)。

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/7y8WE9sWACC2KLASo9yASw/ec527c6f34836768e99d363e818a6911/2026-10-13_10-33-52.png?w=1213&#x26;fm=avif" alt=""><figcaption><p>复制密码</p></figcaption></figure></div>

您还可以前往**设置** → **外观**，勾选**在密码库中显示快速复制操作**。之后，当您将鼠标悬停在某个项目上时，就会出现图标，方便您将用户名、密码或验证码复制到剪贴板：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/5w7lobEk81aOGfLKFjRp2e/060b6f3a74577cb602f868c6df173aca/2026-10-19_10-24-14.png?w=1147&#x26;fm=avif" alt=""><figcaption><p>快速复制</p></figcaption></figure></div>
{% endtab %}

{% tab title="移动端" %}
您可以使用 [iOS App](../../autofill/autofill-from/autofill-from-ios.md) 和 [Android App](../../autofill/autofill-from/autofill-from-android.md) 自动填充项目。
{% endtab %}

{% tab title="桌面端" %}
打开项目，然后选择字段旁边的 <i class="fa-copy">:copy:</i>**复制图标**：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/7KlGYgWWe0BdkY5UQFerwN/8298b586a96559c8f6c7bc581bcc9653/2026-11-09_14-29-17.png?w=1297&#x26;fm=avif" alt=""><figcaption><p>在桌面端复制凭据</p></figcaption></figure></div>

您还可以前往**设置** → **外观**，勾选**在密码库中显示快速复制操作**。之后，当您将鼠标悬停在某个项目上时，就会出现图标，方便您将用户名、密码或验证码复制到剪贴板：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/RburuyxTBjseLlCQSU5PE/68ac04e972aedef0395077620a62bfa3/2026-11-09_14-30-15.png?w=1344&#x26;fm=avif" alt=""><figcaption><p>在桌面端快速复制</p></figcaption></figure></div>
{% endtab %}

{% tab title="CLI" %}
使用 `get` 命令检索对象，例如用户名或密码。请参阅 [CLI 文档](../../developer-tools/cli/password-manager-cli.md#get)以获取更多信息。。
{% endtab %}
{% endtabs %}

## 管理项目 <a href="#manage-items" id="manage-items"></a>

您可以从任何 Bitwarden App 管理您的密码库项目：

### 编辑 <a href="#edit" id="edit"></a>

要编辑项目：

{% tabs %}
{% tab title="网页 App" %}
选择您要编辑的项目的名称：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/5FmC9ha8GQ4IKU8UM1ra4x/dde106bb065397421e681c3389460d40/2026-09-02_15-31-31.png?w=1400&#x26;fm=avif" alt=""><figcaption><p>编辑或删除项目</p></figcaption></figure></div>
{% endtab %}

{% tab title="浏览器扩展" %}
选择 <i class="fa-ellipsis-vertical">:ellipsis-vertical:</i> **图标**，然后选择**编辑**：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/2q1EZnISzEG3i8iU4vTKj6/27e654763ee9d87a53a97bc756a64e24/2026-11-09_14-34-07.png?w=1068&#x26;fm=avif" alt=""><figcaption><p>编辑或删除项目</p></figcaption></figure></div>
{% endtab %}

{% tab title="移动端" %}
选择要编辑的项目的 <i class="fa-ellipsis-vertical">:ellipsis-vertical:</i> 选项菜单，然后选择**编辑**：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/357lJe8JKMXNKEhYKUDn4u/31d5f1f811eb35b8b142f9a6f751dae2/2025-11-10_12-05-53.png?w=961&#x26;fm=avif" alt=""><figcaption><p>编辑项目</p></figcaption></figure></div>
{% endtab %}

{% tab title="桌面端" %}
选择 <i class="fa-ellipsis-vertical">:ellipsis-vertical:</i> **图标**，然后选择**编辑**：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/6Y4kK7J9aLmo9SDY7Ne8VE/78a8f83f6fd94ee4d82b4b3efd8400f9/2026-11-02_12-46-23.png?w=1224&#x26;fm=avif" alt=""><figcaption><p>编辑项目</p></figcaption></figure></div>
{% endtab %}

{% tab title="CLI" %}
使用 `edit` 命令编辑项目。请参阅 [CLI 文档](../../developer-tools/cli/password-manager-cli.md)以获取更多信息。
{% endtab %}
{% endtabs %}

### 归档 <a href="#archive" id="archive"></a>

归档是一个整理密码库的有用工具。归档的项目不会出现在搜索结果和自动填充建议中，但会包含在导出中。归档：

* 适用于所有付费方案，包括高级用户和付费共享密码库的成员。即使订阅曾已到期，用户**也不会**失去对已归档项目的访问权限。
* 适用于共享密码库项目和个人项目。与[收藏](../vault-navigation/favorites.md)类似，某个用户选择归档项目，并不会为其他有访问权限的用户归档该项目。
* **不会**从报告或导出中移除项目。

要归档项目：

{% tabs %}
{% tab title="网页 App" %}
要归档项目：

1、选择您想要归档的项目的选项菜单，然后使用操作栏选择**归档**：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/3OYHvfRCDy3OphkbEHIJEA/5827606863ebff70733f35eed041a0d2/2026-11-09_14-39-17.png?w=1294&#x26;fm=avif" alt=""><figcaption><p>使用网页 App 归档</p></figcaption></figure></div>

2、在对话框中选择**归档**来确认您的选择。

#### 取消归档 <a href="#unarchive" id="unarchive"></a>

在网页 App 中，从**管理**菜单中选择**归档**，以查看已归档的项目。选择要恢复的项目，然后从操作栏选择**取消归档**。
{% endtab %}

{% tab title="浏览器扩展" %}
要归档项目：

1、使用您想要归档的项目的 <i class="fa-ellipsis-vertical">:ellipsis-vertical:</i> 选项菜单，然后选择**归档**：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/2q1EZnISzEG3i8iU4vTKj6/27e654763ee9d87a53a97bc756a64e24/2026-11-09_14-34-07.png?w=1068&#x26;fm=avif" alt=""><figcaption><p>使用浏览器扩展归档</p></figcaption></figure></div>

2、在对话框中选择**归档**来确认您的选择。

#### 取消归档 <a href="#unarchive" id="unarchive"></a>

在浏览器扩展中，导航至**设置** → **密码库选项** → **归档**，以查看已归档的项目，然后使用 <i class="fa-ellipsis-vertical">:ellipsis-vertical:</i> 选项菜单选择**取消归档**，即可将项目恢复到正常的密码库状态。
{% endtab %}

{% tab title="移动端" %}
要归档项目，使用您想要归档的项目的 <i class="fa-ellipsis">:ellipsis:</i>选项菜单，然后选择**归档**：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/rrxmgUU3pLqQrYa5wDDb9/fd90c478bacd1c366e59b4be3d07b185/2026-02-23_11-48-54.png?w=820&#x26;fm=avif" alt=""><figcaption><p>使用移动 App 归档</p></figcaption></figure></div>

#### 取消归档 <a href="#unarchive" id="unarchive"></a>

在移动 App 中，从您的密码库筛选器中选择**归档**，以查看已归档的项目，然后使用 <i class="fa-ellipsis">:ellipsis:</i>选项菜单选择**取消归档**，即可将项目恢复到正常的密码库状态。
{% endtab %}

{% tab title="桌面端" %}
要归档项目：

1、使用您想要归档的项目的  <i class="fa-ellipsis-vertical">:ellipsis-vertical:</i> 选项菜单，然后选择**归档**：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/2CsQz1pb2n2HQ46J70UcEr/92990720145ac9b0b07e2fc0a8b91e41/2026-11-09_14-41-10.png?w=1298&#x26;fm=avif" alt=""><figcaption><p>使用桌面 App 归档</p></figcaption></figure></div>

2、在对话框中选择**归档**来确认您的选择。

#### 取消归档 <a href="#unarchive" id="unarchive"></a>

在桌面 App 中，从**管理**菜单中选择**归档**，以查看已归档的项目。选择要恢复的项目，然后从操作栏选择**取消归档**。
{% endtab %}

{% tab title="CLI" %}
要归档一个项目，请使用命令 `bw archive item <item-id>`，其中 `<item-id>` 代表您想要归档的项目的唯一标识符。

要查看归档中的项目，请使用命令 `bw list --archive`。
{% endtab %}
{% endtabs %}

### 删除 <a href="#delete" id="delete"></a>

要删除项目：

{% tabs %}
{% tab title="网页 App" %}
选择该项目的 <i class="fa-ellipsis-vertical">:ellipsis-vertical:</i> 选项菜单，然后选择 <i class="fa-trash-can">:trash-can:</i>**删除**：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/3OYHvfRCDy3OphkbEHIJEA/5827606863ebff70733f35eed041a0d2/2026-11-09_14-39-17.png?w=1294&#x26;fm=avif" alt=""><figcaption><p>项目选项</p></figcaption></figure></div>

使用操作栏删除多个项目：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/7zvvNDdxoagjN3OIfutrxo/a5419f72d79912226b16290f11a142bf/Delete_multiple_items_web.png?w=1200&#x26;fm=avif" alt=""><figcaption><p>删除多个项目</p></figcaption></figure></div>
{% endtab %}

{% tab title="浏览器扩展" %}
选择该项目的 <i class="fa-ellipsis-vertical">:ellipsis-vertical:</i> 选项菜单，然后选择 <i class="fa-trash-can">:trash-can:</i>**删除**：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/2q1EZnISzEG3i8iU4vTKj6/b13c46c27a7fb896f31f81485859459f/extnew4.png?w=1118&#x26;fm=avif" alt=""><figcaption><p>编辑或删除项目</p></figcaption></figure></div>
{% endtab %}

{% tab title="移动端" %}
点击某个项目将其打开，然后选择该项目的 <i class="fa-ellipsis-vertical">:ellipsis-vertical:</i> 选项菜单：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/6XFamLqIYX26cUY5LWQbPE/1a6000050526e7f4f9e8bfcad93619fe/2025-11-10_12-06-19.png?w=961&#x26;fm=avif" alt=""><figcaption><p>项目选项</p></figcaption></figure></div>
{% endtab %}

{% tab title="桌面端" %}
选择该项目的 <i class="fa-ellipsis-vertical">:ellipsis-vertical:</i> 选项菜单，然后选择 <i class="fa-trash-can">:trash-can:</i>**删除**：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/2CsQz1pb2n2HQ46J70UcEr/92990720145ac9b0b07e2fc0a8b91e41/2026-11-09_14-41-10.png?w=1298&#x26;fm=avif" alt=""><figcaption><p>项目选项</p></figcaption></figure></div>

使用操作栏删除多个项目：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/5OBKzVV9IS7fuym9g5gchb/666c837c2ab8360fc7eb54ec9e1abeba/Delete_multiple_items_on_desktop.png?w=1200&#x26;fm=avif" alt=""><figcaption><p>删除多个项目</p></figcaption></figure></div>
{% endtab %}

{% tab title="CLI" %}
使用 `delete` 命令删除项目。请参阅 [CLI 文档](../../developer-tools/cli/password-manager-cli.md)以获取更多信息。
{% endtab %}
{% endtabs %}

#### 密码库回收站 <a href="#vault-trash" id="vault-trash"></a>

已删除的项目将被发送到回收站，删除后它们会保留 30 天。30 天后，该项目将被永久删除且不可恢复。在回收站中，您可以在 30 天等待期之前使用 <i class="fa-ellipsis-vertical">:ellipsis-vertical:</i> 菜单将项目**恢复**到您的密码库或将其**永久删除**：

{% tabs %}
{% tab title="网页 App" %}
从筛选菜单选择**回收站**，然后使用选项菜单恢复或删除项目：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/z7YjYY2P5gMAWldkZKnKm/2ebac3e29533614703b19f2ec78585eb/Trash_in_the_web_app.png?w=1200&#x26;fm=avif" alt=""><figcaption><p>密码库回收站</p></figcaption></figure></div>
{% endtab %}

{% tab title="浏览器扩展" %}
导航到**设置** → **密码库** → **回收站**：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/Coa400zhIHPfczlnQSO17/3472f56eb8907e72e197376145cac1ef/Trash_in_browser_extension.png?w=483&#x26;fm=avif" alt=""><figcaption><p>密码库回收站</p></figcaption></figure></div>
{% endtab %}

{% tab title="移动端" %}
在**密码库**选项卡上，向下滚动到**回收站**，然后选择项目：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/7HwDVQp0ma6RxU95ILNVtI/52275cc54ff5d789f8825d225edb0ecf/2025-04-15_10-22-16.png?w=680&#x26;fm=avif" alt=""><figcaption><p>密码库回收站</p></figcaption></figure></div>
{% endtab %}

{% tab title="桌面端" %}
从导航栏选择**回收站**：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/viaKopya1CJ9N6mWKyLV6/b6a8a6e6fc9449ac1630f89deee9da79/2026-04-23_10-08-16.png?w=800&#x26;fm=avif" alt=""><figcaption><p>密码库回收站</p></figcaption></figure></div>
{% endtab %}
{% endtabs %}

### 克隆 <a href="#clone" id="clone"></a>

您可以克隆您拥有所有权的任何项目来创建项目副本。如果项目属于某个共享密码库，则只能由对项目的共享文件夹拥有[**可以管理**](../../../admin-console/manage-shared-items/shared-folder/shared-folder-settings.md#list-of-settings)访问权限的成员进行克隆，并且只能通过网页 App 完成：

{% tabs %}
{% tab title="网页 App" %}
选择要复制的项目的 <i class="fa-ellipsis-vertical">:ellipsis-vertical:</i> 选项菜单，然后选择 <i class="fa-copy">:copy:</i>**克隆**：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/3OYHvfRCDy3OphkbEHIJEA/5827606863ebff70733f35eed041a0d2/2026-11-09_14-39-17.png?w=1294&#x26;fm=avif" alt=""><figcaption><p>项目选项</p></figcaption></figure></div>
{% endtab %}

{% tab title="浏览器扩展" %}
选择要复制的项目的 <i class="fa-ellipsis-vertical">:ellipsis-vertical:</i> 选项菜单，然后选择 <i class="fa-copy">:copy:</i>**克隆**：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/2q1EZnISzEG3i8iU4vTKj6/27e654763ee9d87a53a97bc756a64e24/2026-11-09_14-34-07.png?w=1068&#x26;fm=avif" alt=""><figcaption><p>项目选项</p></figcaption></figure></div>
{% endtab %}

{% tab title="移动端" %}
点击某个项目将其打开，然后选择该项目的 <i class="fa-ellipsis-vertical">:ellipsis-vertical:</i> 选项菜单：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/6XFamLqIYX26cUY5LWQbPE/1a6000050526e7f4f9e8bfcad93619fe/2025-11-10_12-06-19.png?w=961&#x26;fm=avif" alt=""><figcaption><p>项目选项</p></figcaption></figure></div>
{% endtab %}

{% tab title="桌面端" %}
选择要复制的项目的 <i class="fa-ellipsis-vertical">:ellipsis-vertical:</i> 选项菜单，然后选择 <i class="fa-copy">:copy:</i>**克隆**：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/2CsQz1pb2n2HQ46J70UcEr/92990720145ac9b0b07e2fc0a8b91e41/2026-11-09_14-41-10.png?w=1298&#x26;fm=avif" alt=""><figcaption><p>项目选项</p></figcaption></figure></div>
{% endtab %}
{% endtabs %}

{% hint style="info" %}
克隆项目时不会复制[通行密钥](../../autofill/more-autofill-options/autofill-passkeys.md)。新项目将包含与原始项目相同的详细信息，但通行密钥字段将为空。
{% endhint %}

## 共享项目 <a href="#share-items" id="share-items"></a>

如果您是某个[共享密码库](../../../admin-console/organizations-overview.md)的成员，您可以[将密码库项目分配到您的共享文件夹中](../../organization-members/sharing.md)，从而将密码库项目的所有权转移给该组织。要与其他组织成员共享，请使用操作栏：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/stm9byteqzZn9dvqonHrc/2aa5cdc81ce2dfd67601d7393ea2fca6/2026-09-02_15-35-134.png?w=1400&#x26;fm=avif" alt=""><figcaption><p>分配到共享文件夹</p></figcaption></figure></div>

## 下一步 <a href="#next-steps" id="next-steps"></a>

现在，您已了解密码库项目使用的基础知识，我们建议：

* 了解如何使用[检索](../vault-navigation/search-vault.md)、[筛选](../vault-navigation/filter-vault.md)以及在[收藏夹](../vault-navigation/favorites.md)和[文件夹](../vault-navigation/folders.md)中组织密码库来导航您的密码库。
* 了解您还可以向项目添加哪些内容，包括[自定义字段](custom-fields.md)、[TOTP 种子](../security-tools/totp.md)和[文件附件](file-attachments.md)。
