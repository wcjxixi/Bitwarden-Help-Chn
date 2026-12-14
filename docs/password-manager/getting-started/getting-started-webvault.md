# Password Manager 网页 App

{% hint style="success" %}
对应的[官方文档地址](https://bitwarden.com/help/article/getting-started-webvault/)
{% endhint %}

Bitwarden 网页 App 为个人用户和管理员提供了最丰富的 Bitwarden 体验。许多重要功能，例如设置[两步登录](../../account/two-step-login/setup-two-step-login/two-step-login-methods.md)或管理[共享密码库](../../admin-console/organizations-overview.md)，必须从网页 App 完成。

{% hint style="success" icon="lightbulb" %}
可以从任何流行的网页浏览器从 [vault.bitwarden.com](https://vault.bitwarden.com) 和 [vault.bitwarden.eu](https://vault.bitwarden.eu/) 访问网页 App。如果您是**自托管** Bitwarden，则为您[已配置的域名](../../self-hosting/deploy-and-configure/docker/linux-standard-deployment.md)，例如 `https://my.bitwarden.server.com`。
{% endhint %}

<div data-with-frame="true"><figure><img src="https://bitwarden.com/assets/2xTpSA11EOCzx8VIuVffcF/0fa785431000dece4cb16f84139fca3f/2026-10-12_15-45-22.png?w=1210&#x26;fm=avif" alt=""><figcaption><p>Password Manager 网页 App</p></figcaption></figure></div>

当您首次登录网页 App 时，您会进入**所有项目**视图。此空间将列出您的所有密码库项目，包括[登录、支付卡、身份和安全笔记](../your-vault/vault-items/vault-items.md)。

## 第一步 <a href="#first-steps" id="first-steps"></a>

在上面的屏幕截图中，**所有项目**视图显示所有密码库中的 <i class="fa-filter">:filter:</i>**所有项目**。但您可能还拥有一些[共享密码库](../../admin-console/organizations-overview.md)，可以从此视图访问和筛选它们。您还可以使用**收藏夹**和**文件夹**来自定义密码库的外观。

让我们设置一个新的文件夹，并向其添加一个新的登录来作为开始：

### 创建一个文件夹 <a href="#create-a-folder" id="create-a-folder"></a>

要创建文件夹：

1、从下拉菜单中选择 <i class="fa-plus">:plus:</i>**添加**按钮，然后选择**文件夹**：

<div data-with-frame="true"><figure><img src="https://bitwarden.com/assets/3BvTWidqL4xWQvFqBSiJIR/0331534b2f721b1299a4ca86cb586da9/2026-10-12_15-49-52.png?w=1210&#x26;fm=avif" alt=""><figcaption><p>新增文件夹</p></figcaption></figure></div>

2、为您的文件夹输入一个名称（例如 `Important Logins`），然后选择**保存**。

{% hint style="success" icon="lightbulb" %}
为了使密码库更清爽，您可以[将文件夹嵌套在其他文件夹中](../your-vault/vault-navigation/folders.md#nested-folders)。
{% endhint %}

### 添加一个登录 <a href="#add-a-login" id="add-a-login"></a>

要添加一个新的登录项目：

1、从下拉菜单中选择 <i class="fa-plus">:plus:</i>**添加**按钮，然后选择**登录。**

2、输入**项目名称**。名称用于帮助您轻松识别您的密码库中的项目，因此请为其指定一个可识别的名称（例如 `My Gmail Account`）。

3、从**文件夹**下拉菜单中，选择要添加此项目的文件夹名称（例如，我们之前创建的 `Important Logins` 文件夹）。

4、输入您的**用户名**和**密码**。现在，请输入您**现有的**密码，我们稍后会帮助您[用更强大的密码替换它](getting-started-webvault.md#generate-a-strong-password)。

5、在**网站 (URI)** 字段中，输入网站的 URL（例如 `https://accounts.google.com`）。如果您不知道要使用哪个 URL，请导航到网站的登录界面，然后从地址栏中复制它。

<div data-with-frame="true"><figure><img src="https://bitwarden.com/assets/62IycEwbVrumSyPjB9n5XS/0df14e819c0881be3d813e235271acaf/2025-06-02_14-31-28.png?w=956&#x26;fm=avif" alt=""><figcaption><p>定位 URI</p></figcaption></figure></div>

6、选择 <i class="fa-star">:star:</i>**收藏**图标以将此项目添加到您的收藏夹。收藏后，图标将被填充（**✰** → **★**）。

7、做得好！选择**保存**按钮完成添加此项目。

### 生成强大的密码 <a href="#generate-a-strong-password" id="generate-a-strong-password"></a>

现在新的登录项目已保存在您的密码库中，请将现有密码替换为更强大的密码，以增强其安全性：

1、在您的密码库中，选择要保护的项目以打开它，让然后选择**编辑**按钮。

2、在新的标签页或窗口中，打开相应的网站并登录您的账户。

{% hint style="success" icon="lightbulb" %}
如果您使用 URI 保存了项目，请使用 <i class="fa-arrow-up-right-from-square">:arrow-up-right-from-square:</i>**启动**快速操作直接从您的密码库打开网页，并跳过**步骤 1** 和**步骤 2**。
{% endhint %}

3、在该网站上，导航到可以**更改您的密码**的区域。

通常，您可以在**您的账户**、**安全**或**登录设置**部分中找到它。

4、大多数网站会要求您先输入**当前密码**。返回您的密码库，然后点击**密码**字段旁边的 <i class="fa-copy">:copy:</i>**复制**图标。然后，返回到该网站并将其粘贴到**当前密码**字段中。

您可能已经记住了旧的密码，但养成复制和粘贴密码是一个好的习惯，因为一旦你的密码被替换成更强的密码，你将主要以这种方式登录网站。

5、返回您的密码库，让您点击**密码**字段旁边的 <i class="fa-arrows-rotate-reverse">:arrows-rotate-reverse:</i>**生成**图标。系统会询问您是否要覆盖当前密码，单击**是**以继续。

这将使用随机生成的强大密码替换您的**密码**。从 `Fido1234` 这样的密码替换为 `X@Ln@x9J@&u@5n##B` 可以有效阻止黑客入侵。

6、使用您之前使用的相同的 <i class="fa-copy">:copy:</i>**复制**图标复制您的新密码，然后选择**保存**按钮。

{% hint style="success" icon="lightbulb" %}
不用担心会覆盖您现有的密码！如果出现问题，Bitwarden 会为每个登录项目保存最近五个密码的[**密码历史记录**](../your-vault/security-tools/password-and-generator-history.md#password-history)。
{% endhint %}

7、返回刚才的网站，然后将您的强密码粘贴到**新密码**和**确认新密码**字段中。

8、**保存**密码更改后，您就完成了！

### 导入您的数据 <a href="#import-your-data" id="import-your-data"></a>

好消息！如果已您将用户名和密码保存在网络浏览器或其他密码管理器中，则无需为每次登录重复此过程。使用我们的专业导入指南之一来帮助您将数据直接传输到 Bitwarden：

* [LastPass](../import-and-export/import-guides/import-data-from-lastpass.md)
* [1Password](../import-and-export/import-guides/import-data-from-1password.md)
* [Dashlane](../import-and-export/import-guides/import-data-from-dashlane.md)
* [macOS & Safari](../import-and-export/import-guides/import-data-from-macos-and-safari.md)
* [Google Chrome](../import-and-export/import-guides/import-data-from-chrome.md)
* [Firefox](../import-and-export/import-guides/import-data-from-firefox.md)

## 保护您的密码库 <a href="#secure-your-vault" id="secure-your-vault"></a>

现在您的密码库中已充满了数据，让我们通过设置两步登录来采取一些措施来保护它。两步登录要求您在登录账户时使用额外的「令牌」验证您的身份，该「令牌」通常是从另一台设备中获取。

两步登录有很多[可用的方式](../../account/two-step-login/setup-two-step-login/two-step-login-methods.md)，但对于免费 Bitwarden 账户，推荐的方式是使用像 [Bitwarden Authenticator](../../bitwarden-authenticator/bitwarden-authenticator.md) 这样的移动设备身份验证器 App：

1、在您的移动设备上下载 Bitwarden Authenticator。

2、在您的 Bitwarden 网页 App 中，从导航中选择**设置** → **安全** → **两步登录**：

<div data-with-frame="true"><figure><img src="https://bitwarden.com/assets/2BsKs83g4cmiCUwxf2ad83/87157659e83fe03d90e879e8f4dfc826/2026-10-12_15-54-48.png?w=1210&#x26;fm=avif" alt=""><figcaption><p>网页 App 中的两步登录</p></figcaption></figure></div>

3、定位到**验证器 App** 选项，然后选择**管理**。将提示您输入您的主密码以继续。

4、在您的移动设备上，打开 Bitwarden Authenticator，然后点击 <i class="fa-plus">:plus:</i>按钮。

5、使用 Bitwarden Authenticator 扫描您的网页 App 中的二维码。扫描完成后，Bitwarden Authenticator 将显示一个 6 位数的验证码。

6、在网页 App 的对话框中输入 6 位数验证码，然后选择**启用**按钮。

7、选择**关闭**按钮返回两步登录界面，然后选择**查看恢复代码**按钮。

如果您丢失了移动设备，可以使用您的两步登录恢复代码。**这是确保您永远不会被锁定在密码库之外的关键步骤**，所以请不要跳过这一步！

8、输入您的主密码并，然后选择**继续**按钮以获取您的恢复代码。

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/64piqJsX7vN25To16iRFIp/cfaad20276fbf9022340914a4d122299/2026-10-12_15-58-24.png?w=1152&#x26;fm=avif" alt=""><figcaption><p>示例恢复代码</p></figcaption></figure></div>

以最适合您的方式保存您的恢复代码。信不信由你，将您的恢复代码打印出来并将其保存在安全的地方，是使代码不易被盗或无意被删除的最佳方法之一。

## 下一步 <a href="#next-steps" id="next-steps"></a>

### 注册高级版 <a href="#signup-for-premium" id="signup-for-premium"></a>

恭喜您掌握了 Bitwarden 的基础知识！我们希望每个人都能安全上网，因此我们很自豪能够免费提供您在这里学到的一切。

对于个人用户，我们提供 **1.65 美元/月**~~**（10 美元/年）**~~的高级版订阅，可解锁以下高级功能：

* 高级两步登录选项，例如 [Duo](../../account/two-step-login/setup-two-step-login/two-step-login-via-duo.md) 和 [YubiKey 安全密钥](../../account/two-step-login/setup-two-step-login/two-step-login-via-yubikey.md)
* [加密文件附件](../your-vault/vault-items/file-attachments.md)的存储空间
* 集成的[临时一次性密码 (TOTP) 身份验证器](../your-vault/security-tools/totp.md)
* 通过已信任的紧急联系人[紧急访问](../../account/emergency-access/about-emergency-access.md)您的密码库
* 报告密码和安全状况的[密码库健康报告](../your-vault/security-tools/vault-health-reports.md)

要开始高级版订阅，请从**密码库**视图中选择**升级您的方案**按钮！

### 考虑使用共享密码库 <a href="#consider-a-shared-vault" id="consider-a-shared-vault"></a>

您是否需要与朋友、家人、团队或整个企业共享密码或其他密码库项目？

组织可以通过授予用户对共享密码库的访问权限来实现这一点。我们建议通过[创建一个免费的 2 人方案](../../admin-console/organizations-quick-start.md)来尝试此功能。

您测试了共享密码库后，请查看我们的 [Bitwarden 定价](https://bitwarden.com/pricing/business/)页面，了解您可能感兴趣的不同方案。
