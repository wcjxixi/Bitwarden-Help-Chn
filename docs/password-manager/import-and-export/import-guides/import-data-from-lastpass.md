# 从 LastPass 导入

{% hint style="success" %}
对应的[官方文档地址](https://bitwarden.com/help/import-from-lastpass/)
{% endhint %}

使用这篇文章帮助您从 LastPass 导出数据并导入到 Bitwarden。

## 从 LastPass 导出 <a href="#export-from-lastpass" id="export-from-lastpass"></a>

您可以从 LastPass 的网页密码库或从 LastPass 浏览器扩展[导出数据](https://support.lastpass.com/help/export-your-passwords-and-secure-notes-lp040004)：

{% hint style="success" icon="lightbulb" %}
您可以跳过此步骤，立即开始使用[直接导入选项](import-data-from-lastpass.md#import-to-bitwarden)导入到 Bitwarden，仅适用于 Bitwarden 浏览器扩展和桌面 App。
{% endhint %}

{% tabs %}
{% tab title="LastPass 网页密码库" %}
要从 LastPass 网页密码库导出您的数据：

1、从左侧边栏选择 <i class="fa-rocket">:rocket:</i>**Advanced Options** 选项：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/5uCdlKvfGTjYIEJvKtpbQw/14cd0e6bfb36a53b1f1d6f88d3808a90/lastpassadvancedoptions.png?w=1272&#x26;fm=avif" alt=""><figcaption><p>从网页密码库导出</p></figcaption></figure></div>

2、从「Manage your Vault」部分，选择 **Export** 选项。此时，LastPass 将向您发送一封电子邮件以确认导出。

3、在您的收件箱中，确认此导出，返回您的 LastPass 网页密码库，然后再次选择 **Export** 选项以完成导出。

根据您使用的浏览器，您的数据将自动保存为 `.csv` 文件，或以 `.csv` 格式显示在屏幕上：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/6TIRhpByBC4coLrP58zG8a/fb2da8df01a2e0f56e87f45612182e86/lastpass-copy.png?w=749&#x26;fm=avif" alt=""><figcaption><p>LastPass 导出</p></figcaption></figure></div>

4、如果您的数据显示在屏幕上，全选显示的数据，将其复制并粘贴到一个新的 `export.csv` 文件中。

{% hint style="warning" %}
一些用户报告了一个 bug：密码中的特殊字符（`&`、`<`、`>` 等）在导出时，被更改成了 HTML 编码的值（例如 `&amp;`）。

如果您在导出的数据中发现了这个 bug，请使用文本编辑器查找并替换所有被更改的值，然后再导入到 Bitwarden。
{% endhint %}
{% endtab %}

{% tab title="LastPass 浏览器扩展" %}
要从 LastPass 浏览器扩展导出您的数据：

1、在浏览器扩展中，导航到 **Account** → **Fix a problem yourself** → **Export vault items** → **Export data for use anywhere**。

{% hint style="info" %}
如果您使用旧版本的 LastPass 浏览器扩展，则可能需要导航至 **Account Options** → **Advanced** → **Export** → **LastPass CSV File**。
{% endhint %}

2、输入您的主密码以验证导出尝试。

根据您使用的浏览器，您的数据将自动保存为 `.csv` 文件，或以 `.csv` 格式显示在屏幕上：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/6TIRhpByBC4coLrP58zG8a/fb2da8df01a2e0f56e87f45612182e86/lastpass-copy.png?w=749&#x26;fm=avif" alt=""><figcaption><p>LastPass 导出</p></figcaption></figure></div>

3、如果您的数据显示在屏幕上，全选显示的数据，将其复制并粘贴到一个新的 `export.csv` 文件中。
{% endtab %}
{% endtabs %}

## 导入到 Bitwarden <a href="#import-to-bitwarden" id="import-to-bitwarden"></a>

可以从 LastPass 直接导入，也可以使用从 LastPass [导出的文件](import-data-from-lastpass.md#export-from-lastpass)导入。如果您是使用 LastPass SSO 的团队成员，在您使用**直接导入**选项导入个人数据之前，LastPass 管理员将需要完成一个简短的设置过程。无论哪种方式，数据在发送到服务器存储之前都会在本地进行[加密](../../../security/encryption/encryption-protocols.md)。

{% hint style="info" %}
虽然某些项目类型无法导入，但您仍可将其添加到密码库中：

* 将[文件附件](../../your-vault/vault-items/file-attachments.md)逐个上传到新的密码库。
* 在新的密码库中重新创建 [Send](../../bitwarden-send/about-send.md)。
* 通行密钥可以从 [Bitwarden JSON 导出](../export-vault-data.md#export-file-types)或[凭据交换 (CXP)](../../autofill/more-autofill-options/autofill-passkeys.md#export-and-import-passkeys) 导入。
{% endhint %}

{% tabs %}
{% tab title="直接导入" %}
{% hint style="success" icon="lightbulb" %}
如果您是使用 LastPass SSO 的团队成员，LastPass 管理员需要先完成一个简单的设置过程，然后您才能使用**直接导入**选项（[了解更多](import-data-from-lastpass.md#direct-import-with-sso)）。
{% endhint %}

可以使用 Password Manager **浏览器扩展和桌面 App** 直接从您的 LastPass 账户导入个人密码库数据，而无需您上传文件。要直接导入：

1、登录到 Bitwarden Password Manager 浏览器扩展或桌面 App。

2、在浏览器扩展中，选择**设置**选项卡，然后选择**密码库**，再选择**导入项目**选项。或者，在桌面 App 中，从**所有项目**列表选择**导入**。

3、从下拉菜单中完成以下字段：

* **密码库**或**导入目的地**：选择导入目的地，例如您的个人密码库或您拥有访问权限的共享密码库。
* **文件夹**或**共享文件夹**：选择您希望将导入的内容移动到的特定文件夹或您拥有访问权限的[共享文件夹](../../../admin-console/manage-shared-items/shared-folder/about-shared-folder.md)。
* [**文件格式**](../import-and-export-faqs.md#q-what-file-formats-does-bitwarden-support-for-import)：选择 **LastPass**。
* 在 LastPass 说明框中，选择**直接从 LastPass 导入**选项。
* 输入您的 **LastPass 电子邮箱地**。如果您代表企业进行导入，我们建议您使用 LastPass [管理员](https://support.lastpass.com/s/document-item?language=en_US\&bundleId=lastpass\&topicId=LastPass/uac_admin_roles.html&_LANG=enus)凭据。使用超级管理员凭据可能会导致导入失败。

4、选择**导入数据**按钮以触发导入。

5、将提示您输入 LastPass 主密码，或者如果您的 LastPass 账户使用 SSO，则会提示您登录到您的 IdP。无论哪种情况，请按照提示登录您的 LastPass 账户。

{% hint style="success" icon="lightbulb" %}
如果您的 LastPass 账户激活了多重身份验证，系统将提示您输入来自身份验证器 App 的一次性通行代码。如果您使用 Duo 方式的 MFA，则仅支持应用内审批以满足您的 MFA 要求。
{% endhint %}

[文件附件](../../your-vault/vault-items/file-attachments.md)、回收站等附加项目需要手动上传到您的密码库。
{% endtab %}

{% tab title="文件导入" %}
从大多数密码管理器 App 导出的文件都可以导入到 Bitwarden（了解如何[从 LastPass 导出文件](import-data-from-lastpass.md#export-from-lastpass)）。在本节中，我们将重点介绍使用网页 App 进行导入：

1、导航至**所有项目**视图，然后选择**导入**：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/1NbyPb9dN545ZqKGRZYB3x/97c596088abbf87d2d281adba072b29e/2026-10-06_16-40-58.png?w=1302&#x26;fm=avif" alt=""><figcaption><p>导入项目</p></figcaption></figure></div>

2、从**密码库**下拉菜单中，选择数据的保存目的地：

* 要将数据保存到您的个人密码库中，请选择**我的密码库**。（_可选_）选择一个现有[**文件夹**](../../your-vault/vault-navigation/folders.md)来整理导入的项目。

{% hint style="info" %}
如果您的数据文件包含您之前密码管理器中的文件夹，并且您从下拉菜单中选择了一个目标文件夹，则导入的文件夹将被嵌套在您选择的文件夹内。
{% endhint %}

* 要将数据保存到某个共享密码库中，请选择共享密码库的名称。（_可选_）选择一个[共享文件夹](../../../admin-console/manage-shared-items/shared-folder/add-shared-folder.md)来整理导入的项目并与其他成员共享。（您只能选择您具有[**管理**](../../../admin-console/manage-shared-items/shared-folder/shared-folder-permissions.md#permissions)权限的共享文件夹。）

3、从**文件格式**下拉菜单中，选择您的导出数据的[文件格式](../import-and-export-faqs.md#q-what-file-formats-does-bitwarden-support-for-import)。

4、要输入您的数据，请执行以下操作之一：

* 选择**选择文件**，然后从您的计算机中选择已导出的文件。
* 将已导出的文件的内容复制并粘贴到文本框中。

{% hint style="warning" %}
导入过程不会检查重复。如果您多次导入同一文件或导入已经存在于密码库中的项目，则会创建重复的项目。
{% endhint %}

5、选择**导入**。如果您正在导入受密码保护的 `.json` 文件，请在出现的**确认密码库导入**窗口中输入密码。

6、数据导入后，请从您的计算机中删除已导出的数据文件。这将在您的计算机受到威胁时为您提供保护。如果您是从其他密码管理器或浏览器导入到 Bitwarden，您可能还需要从该工具中删除数据。

[文件附件](../../your-vault/vault-items/file-attachments.md)、回收站等附加项目需要手动上传到您的密码库。
{% endtab %}

{% tab title="CLI" %}
要通过 CLI 将数据导入您的密码库，请使用以下命令：

```bash
bw import <format> <path>
```

`bw import` 命令需要格式（使用 `bw import --formats` 获取格式列表）和路径，例如：

```bash
bw import <format> /Users/myaccount/Documents/mydata.csv
```

成功导入后，从您的计算机中将导入源文件删除。这将在您的计算机受到威胁时为您提供保护。
{% endtab %}
{% endtabs %}

## 使用 SSO 直接导入 <a href="#direct-import-with-sso" id="direct-import-with-sso"></a>

{% hint style="warning" %}
以下 IdP 不支持使用 SSO 的 LastPass 账户的直接导入：

* Google Workspace
* ADFS
{% endhint %}

如果您是使用 SSO 的 LastPass 团队管理员，则您需要先完成以下操作，然后您的团队才能使用**直接导入**选项：

* 在 IdP 的 LastPass 应用程序中，添加 `bitwarden://sso-callback-lp` 和 `bitwarden://import-callback-lp` 作为允许的回调 URL（在某些 IdP 中，称为「Reply URL」或「Redirect URL」）。

如果您的用户使用 Password Manager 浏览器扩展，请添加：

* 在您的 IdP 的 LastPass 应用程序中，添加 `https://vault.bitwarden.com/sso-connector.html?lp=1`、`https://vault.bitwarden.eu/sso-connector.html?lp=1` 或 `https://your.server.com/sso-connector.html?lp=1` 作为允许的回调 URL（在某些 IdP 中，称为「Reply URL」或「Redirect URL」）。
* 在您的 IdP 的 LastPass 应用程序中，添加 `chrome-extension://nngceckbapebfimnlniiiahkandclblb` 和/或 `chrome-extension://jbkfoedolllekgbhcbcoahefnbanhhlh` 作为允许的回调 URL（在某些 IdP 中，称为「Reply URL」或「Redirect URL」）。如果您的 LastPass 组织使用 SSO，则 Firefox 扩展目前不支持直接导入。

## 导入错误故障排除 <a href="#troubleshoot-import-errors" id="troubleshoot-import-errors"></a>

如果出现「导入错误」消息，则不会有任何数据添加到您的密码库中。[修复导入文件问题](../import-data.md#troubleshoot-import-errors)然后重试。

### 共享密码库最多只能拥有俩个共享文件夹 <a href="#shared-vault-can-only-have-a-maximum-of-two-shared-folders" id="shared-vault-can-only-have-a-maximum-of-two-shared-folders"></a>

免费的 2 人共享密码库最多可以拥有两个[共享文件夹](../../../admin-console/manage-shared-items/shared-folder/about-shared-folder.md)来整理项目。导入数据时，Bitwarden 会将 LastPass  `grouping` 值视为共享文件夹。如果您的 LastPass 导出包含 3 个或更多 `grouping` 值，并且您使用的是免费的 2 人共享密码库，您将收到 「This shared vault can only have a maximum of two shared folders（该共享密码库最多只能拥有两个共享文件夹）」的导入错误。例如，下面的 `.csv` 将导致该错误：

```
url,username,password,totp,extra,name,grouping,fav
https://www.facebook.com/login.php,username,password,,,Facebook,Social,0
https://twitter.com/login,username,password,,,Twitter,Social,0
https://asana.com/,login,password,,,Asana,Productivity Tools,0
https://github.com/login,username,password,,,Github,Productivity Tools,0
https://www.paypal.com/login,username,password,,,Paypal,Finance,0
https://www.bankofamerica.com/,username,password,,,Bankofamerica,Finance,0
```

要解决此问题，请删除每个项目的 `grouping` 列和 `grouping` 基准，包括后面的逗号，例如，编辑：

```
https://github.com/login,username,password,,,Github,Productivity Tools,0
```

将其减少为：

```
https://github.com/login,username,password,,,Github,0
```
