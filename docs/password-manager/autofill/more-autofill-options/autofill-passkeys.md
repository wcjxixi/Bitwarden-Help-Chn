# 自动填充通行密钥

{% hint style="success" %}
对应的[官方文档地址](https://bitwarden.com/help/storing-passkeys/)
{% endhint %}

{% hint style="info" %}
Bitwarden 提供三种通行密钥功能：

* 从 Bitwarden 密码库为其他服务[保存和自动填充通行密钥](autofill-passkeys.md)
* [使用通行密钥登录和解锁](autofill-passkeys.md#log-in-and-unlock-with-your-passkey)您的 Bitwarden 账户 <mark style="color:red;">**ª**</mark>
* 使用[通行密钥 2FA](../../../account/two-step-login/setup-two-step-login/two-step-login-via-fido.md) 保护您的 Bitwarden 账户 <mark style="color:red;">**ª**</mark>

<mark style="color:red;">**ª**</mark> - 某些身份验证器，尤其是 Windows Hello，不允许您使用通行密钥进行登录和 2FA。
{% endhint %}

通行密钥是传统密码的安全替代方案，让您无需输入密码即可登录 App 和网站。通行密钥根据 [FIDO 联盟](https://fidoalliance.org/overview/)制定的标准开发，可以绕过标准密码可能存在的漏洞（如网络钓鱼攻击）。

通行密钥保存在您的 Bitwarden 密码库中，并使用浏览器扩展或移动 App 在您日常使用的 App 和网站上自动填充它们。存储的通行密钥受 Bitwarden 可信赖的端到端加密保护。

## 什么是通行密钥？ <a href="#what-are-passkeys" id="what-are-passkeys"></a>

[通行密钥](https://bitwarden.com/resources/passkeys-faq/)由一对极大的数字（即密钥）组成，它们协同工作，能够安全地验证您的身份。其中一个密钥存储在网站端，另一个则以私密方式保存在您的密码管理器或设备中。由于每个通行密钥仅适用于其创建时所对应的网站，因此即便遇到伪造的仿冒网站，对方也无法诱骗您使用它。

在登录网站或 App 时，您可以选择使用通行密钥进行登录，并确认您的身份。有些通行密钥可完全替代用户名和密码，而另一些则是在您输入密码后增加一个验证步骤。根据具体网站及通行密钥类型的不同，确认身份的方式可能包括：解锁 Bitwarden，或者使用您设备上的 PIN 码、图案、生物识别（如指纹或面部识别）等。

### 通行密钥的类型 <a href="#types-of-passkeys" id="types-of-passkeys"></a>

通行密钥会根据其存储位置和使用方式而有所不同：

* **同步型或设备绑定型**：同步型通行密钥（例如存储在 Bitwarden 中的通行密钥）可在您使用 Bitwarden 的所有设备上使用。设备绑定型通行密钥则存储在单个硬件（例如 YubiKey）上，无法复制。
* **可发现型或不可发现型**：可发现的通行密钥允许您无需输入用户名或密码即可登录。不可发现的 FIDO2 凭据通常用于在输入密码后进行双重身份验证 (2FA)。

可发现的通行密钥和不可发现的 FIDO2 凭据都可以存储在 Bitwarden 中，并用于登录具有通行密钥功能的网站。保存在 Bitwarden 中的通行密钥会在您使用 Bitwarden 的设备之间同步。

{% hint style="info" %}
部分通行密钥支持允许它们生成加密密钥的 [PRF 扩展](https://bitwarden.com/blog/prf-webauthn-and-its-role-in-passkeys/)。要[使用通行密钥而非主密码解锁 Bitwarden 密码库](../../../account/log-in-and-unlock/more-log-in-unlock-methods/log-in-with-passkeys.md)，您需要支持 PRF 的通行密钥。
{% endhint %}

## 使用 Bitwarden 保存和自动填充通行密钥 <a href="#using-passkeys-with-bitwarden" id="using-passkeys-with-bitwarden"></a>

Bitwarden 浏览器扩展、移动 App 和桌面 App 均支持存储和使用通行密钥。

{% hint style="info" %}
Bitwarden 不会提示或允许您在密码库中保存用于登录任何 Bitwarden 账户的通行密钥。这避免了需要访问您的密码库才能登录到完全相同的密码库的循环问题。
{% endhint %}

{% tabs %}
{% tab title="浏览器扩展" %}
{% hint style="info" %}
浏览器扩展不会为[**排除域名**](exclude-domains.md)列表中的任何域名提供保存或使用通行密钥的选项。
{% endhint %}

### 允许浏览器扩展使用通行密钥 <a href="#allow-passkeys-with-the-browser-extension" id="allow-passkeys-with-the-browser-extension"></a>

首先打开浏览器扩展，然后进入**设置** → **通知**，确认**询问保存和使用通行密钥**选项已勾选。

如果您不希望在某些特定站点上使用 Bitwarden 通行密钥，您可以设置[排除域名](exclude-domains.md)。

### 创建通行密钥 <a href="#create-a-passkey" id="create-a-passkey"></a>

在网站或 App 上创建新的通行密钥时，浏览器扩展将会提示您**存储通行密钥作为新的登录**：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/3kj9zFGb1nJgW236SUaBON/a242cc41d3133e1c93f36c7e3e85d0c1/43a75638-f7bd-4ca6-bc30-45d3f89c8628.png?w=946&#x26;fm=avif" alt=""><figcaption><p>保存通行密钥</p></figcaption></figure></div>

{% hint style="info" %}
如果您不希望将通行密钥存储在 Bitwarden 中，请选择**使用您的设备或硬件密钥**。
{% endhint %}

每个登录项目只能保存一个通行密钥。如果某项服务已存在通行密钥，可覆盖现有通行密钥，或选择 <i class="fa-plus">:plus:</i>**新增**来创建新的登录项目以存储额外的通行密钥：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/2GnYjzxkUFsYftwOSKz1Fi/5c5e53c87ddee706df8db07fed8e7e16/Save_passkey_with_existing_login.png?w=954&#x26;fm=avif" alt=""><figcaption><p>为现有登录保存通行密钥</p></figcaption></figure></div>

### 使用存储在 Bitwarden 中的通行密钥登录 <a href="#sign-in-using-a-passkey-stored-in-bitwarden" id="sign-in-using-a-passkey-stored-in-bitwarden"></a>

首先，请确认在**设置** → **通知**中的**询问保存和使用通行密钥**扩展程序设置已开启。然后，在网站上发起通行密钥登录。从弹出的窗口中选择已保存的通行密钥：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/5KeuUZox5shd0zDMxPHKXn/e28ff9f8b9e8716437963fb00c2aff5d/2026-10-19_15-49-23.png?w=1090&#x26;fm=avif" alt=""><figcaption><p>使用通行密钥登录</p></figcaption></figure></div>

或者，也可以使用[内嵌自动填充菜单](../autofill-from/autofill-from-browser-extensions.md#inline-auto-fill-menu)通过通行密钥进行身份验证。

{% hint style="info" %}
如果您之前选择了**使用您的设备或硬件密钥**，Bitwarden 将不会提供输入或保存通行密钥的选项。如果您误点了此选项或改变了主意，请将该网站从[屏蔽的域名](blocking-autofill.md)中移除。下次您访问该服务的登录页面时，Bitwarden 会询问是否保存您的通行密钥。
{% endhint %}
{% endtab %}

{% tab title="iOS" %}
您可以在 iOS 17.0+ 版本中通过 Bitwarden 保存和使用通行密钥。

### 设置 Bitwarden 以使用通行密钥 <a href="#setup-bitwarden-for-use-with-passkeys" id="setup-bitwarden-for-use-with-passkeys"></a>

要允许 Bitwarden 在 iOS 中存储和使用通行密钥：

1. 打开 iOS **设置** App。
2. 前往**密码** → **查看自动填充设置。**
3. 点击**自动填充密码和通行密钥**。此时将显示可存储通行密钥的 App 列表。
4. 点击 **Bitwarden**。

### 创建通行密钥 <a href="#create-a-passkey" id="create-a-passkey"></a>

在网站或 App 上创建新的通行密钥时，iOS App 将提示您存储此通行密钥：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/6rccoaRtUBbEnUjQxfSTNi/d033196df75950bae5bd7a20e8a7edd2/passkey-ios-1__1_.png?w=500&#x26;fm=avif" alt=""><figcaption><p>创建通行密钥</p></figcaption></figure></div>

选择**继续**。

{% hint style="info" %}
如果您不想将此通行密钥存储在 Bitwarden 中，请选择**其他选项**。
{% endhint %}

每个登录项目只能保存一个通行密钥。如果某项服务已存在通行密钥，可覆盖现有通行密钥，或选择 <i class="fa-plus">:plus:</i> 添加图标来创建新的登录项目以存储额外的通行密钥：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/6L5s6XBFjvaaEiDZ68m00Q/a130745c2276068fd0be066a47a34684/passkey-ios-2__1_.png?w=500&#x26;fm=avif" alt=""><figcaption><p>保存或覆盖通行密钥</p></figcaption></figure></div>

### 使用存储在 Bitwarden 中的通行密钥登录 <a href="#sign-in-using-a-passkey-stored-in-bitwarden" id="sign-in-using-a-passkey-stored-in-bitwarden"></a>

要使用 Bitwarden 中存储的通行密钥，请在网站上发起通行密钥登录。移动 App 将提供使用存储在 Bitwarden 密码库中的通行密钥登录的选项：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/b6fY5o4CBxhW4ZjDIpanR/56ffdbf1ff93b7387be273bc7df15e6b/passkey-ios-3__1_.png?w=500&#x26;fm=avif" alt=""><figcaption><p>使用通行密钥登录</p></figcaption></figure></div>

选择**继续**。

{% hint style="info" %}
如果您更倾向于使用未存储在 Bitwarden 中的通行密钥登录，请选择**其他登录选项**。
{% endhint %}
{% endtab %}

{% tab title="Android" %}
您可以在 Android 14.0+ 版本中通过 Bitwarden 保存和使用通行密钥。

{% hint style="info" %}
在 Android 中，Bitwarden 存储的通行密钥只能用作主要的登录凭据。Android 不允许像 Bitwarden 这样的第三方通行密钥提供程序支持基于通行密钥的 2FA，也称为「不可发现凭据」。
{% endhint %}

### 设置 Bitwarden 以使用通行密钥 <a href="#setup-bitwarden-for-use-with-passkeys" id="setup-bitwarden-for-use-with-passkeys"></a>

要允许 Bitwarden 在 Android 中存储和使用通行密钥：

1. 打开 Bitwarden App。
2. 前往**设置** → **自动填充。**
3. 点击**通行密钥管理**。
4. 点击**继续**。
5. 这将打开您设备的**设置** App。将 Bitwarden 配置为您的通行密钥提供程序。

### 创建通行密钥 <a href="#create-a-passkey" id="create-a-passkey"></a>

在网站或 App 上创建新的通行密钥时，Bitwarden Android App 将提示您存储此通行密钥：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/4mBZ6s599BKxzn86CDwBhH/e2a313ab3dc263cd93f5da24e7cad778/passkey-android-1__1_.png?w=500&#x26;fm=avif" alt=""><figcaption><p>创建通行密钥</p></figcaption></figure></div>

选择**创建**。

{% hint style="info" %}
如果您不想将此通行密钥存储在 Bitwarden 中，请选择**以另一种方式保存**。
{% endhint %}

每个登录项目只能保存一个通行密钥。如果某项服务已存在通行密钥，可覆盖现有通行密钥，或选择 <i class="fa-plus">:plus:</i> 添加图标来创建新的登录项目以存储额外的通行密钥：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/m8rHHqT8hmuEY7wB9WKld/573de4ef230d2d9cdbdcd94574b55168/passkey-android-2__1_.png?w=500&#x26;fm=avif" alt=""><figcaption><p>保存或覆盖通行密钥</p></figcaption></figure></div>

### 使用存储在 Bitwarden 中的通行密钥登录 <a href="#sign-in-using-a-passkey-stored-in-bitwarden" id="sign-in-using-a-passkey-stored-in-bitwarden"></a>

要使用 Bitwarden 中存储的通行密钥，请在网站上发起通行密钥登录。移动 App 将提供使用存储在 Bitwarden 密码库中的通行密钥登录的选项：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/2COiWur13OpX1QZ7Fy0tbR/65e2b4d39e2387fdcb0ba380ab52fa04/passkey-android-3__1_.png?w=500&#x26;fm=avif" alt=""><figcaption><p>使用通行密钥登录</p></figcaption></figure></div>

选择**登录**以使用您的通行密钥登录。

{% hint style="info" %}
如果您更倾向于使用未存储在 Bitwarden 中的通行密钥登录，请选择**更多已保存的登录**。
{% endhint %}
{% endtab %}

{% tab title="Windows" %}
您可以通过 Bitwarden 桌面 App 保存和使用通行密钥。

### 允许使用桌面 App 使用通行密钥 <a href="#allow-passkeys-with-the-desktop-app" id="allow-passkeys-with-the-desktop-app"></a>

要允许 Bitwarden 在 Windows 中存储和使用通行密钥：

1. 打开 Bitwarden 桌面 App。
2. 转到**文件** → **设置**。
3. 在**通行密钥提供程序**下方，选择**在系统设置中管理**。
4. 此时会弹出一个窗口，列出您可用的通行密钥管理器。选择 **Bitwarden** 旁边的滑块以将其**开启**。

### 创建通行密钥 <a href="#create-a-passkey" id="create-a-passkey"></a>

在网站或 App 上创建新的通行密钥时，将会提示您将通行密钥存储在 Bitwarden 中。选择**继续**然后按照提示操作，提示内容会根据通行密钥类型而有所不同：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/3baKU5E96m37UaicXW3fyB/ebdf212d2460fa14d0f1d9a21e5a49a0/Create_passkey_in_Windows_desktop.png?w=800&#x26;fm=avif" alt=""><figcaption><p>在 Windows 桌面端创建通行密钥</p></figcaption></figure></div>

每个登录项目只能保存一个通行密钥。如果某个服务已存在通行密钥，请覆盖现有通行密钥，或创建一个新的登录项目来存储新的通行密钥。

### 使用存储在 Bitwarden 中的通行密钥登录 <a href="#sign-in-using-a-passkey-stored-in-bitwarden" id="sign-in-using-a-passkey-stored-in-bitwarden"></a>

在网站上发起通行密钥登录。从弹出的窗口中，选择您保存的通行密钥：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/MnwSF40M8vWs1s6diioB7/8abc3b9238525a354a04e72f6049fa1a/Sign_in_with_passkey_in_Windows.png?w=800&#x26;fm=avif" alt=""><figcaption><p>在 Windows 中使用通行密钥登录</p></figcaption></figure></div>
{% endtab %}

{% tab title="macOS" %}
您可以在 macOS 中通过 Bitwarden 桌面 App 保存和使用通行密钥。

### 允许使用桌面 App 使用通行密钥 <a href="#allow-passkeys-with-the-desktop-app" id="allow-passkeys-with-the-desktop-app"></a>

要允许 Bitwarden 存储和使用通行密钥：

1. 打开 Bitwarden 桌面 App。
2. 从菜单栏中，转到 **Bitwarden** → **首选项**。
3. 在**通行密钥提供程序**下方，选择**在系统设置中管理**。
4. 此时会弹出一个窗口，询问您是否要使用 Bitwarden 的自动填充功能。选择**开启**。

### 创建通行密钥 <a href="#create-a-passkey" id="create-a-passkey"></a>

在网站或 App 上创建新的通行密钥时，将会提示您将通行密钥存储在 Bitwarden 中。选择**继续**然后按照提示操作，提示内容会根据通行密钥类型而有所不同：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/c1xX5mR7BPK06IHgd9BQd/224aaff724cf6b844d1e9355f110d186/Create_passkey_in_macOS_desktop.png?w=800&#x26;fm=avif" alt=""><figcaption><p>在 macOS 桌面端创建通行密钥</p></figcaption></figure></div>

每个登录项目只能保存一个通行密钥。如果某个服务已存在通行密钥，请覆盖现有通行密钥，或创建一个新的登录项目来存储新的通行密钥。

### 使用存储在 Bitwarden 中的通行密钥登录 <a href="#sign-in-using-a-passkey-stored-in-bitwarden" id="sign-in-using-a-passkey-stored-in-bitwarden"></a>

在网站上发起通行密钥登录。从弹出的窗口中，选择您保存的通行密钥：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/w39vqckTJBynB4d4r0SrP/2350605c13065b93456a526eb197e4f7/Sign_in_with_passkey_in_macOS.png?w=800&#x26;fm=avif" alt=""><figcaption><p>在 macOS 中使用通行密钥登录</p></figcaption></figure></div>
{% endtab %}
{% endtabs %}

## 查看 Bitwarden 中的通行密钥 <a href="#viewing-passkeys-in-bitwarden" id="viewing-passkeys-in-bitwarden"></a>

您可以在任何 Bitwarden App 中访问已保存的通行密钥。在登录项目内，**通行密钥**字段会显示该通行密钥的创建日期和时间：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/2SofQpuQstpo6gnIg9irwM/3d326558046f8652eb9983ab4b439088/Passkey_in_your_vault_.png?w=1168&#x26;fm=avif" alt=""><figcaption><p>您的密码库中的通行密钥</p></figcaption></figure></div>

{% hint style="info" %}
如果此登录项目启用了[主密码二次验证](../../your-vault/security-tools/master-password-re-prompt.md)，您需要重新输入主密码才能访问此通行密钥。
{% endhint %}

### 删除通行密钥 <a href="#deleting-passkeys" id="deleting-passkeys"></a>

要从密码库项目中删除通行密钥：

1、从 Password Manager 网页 App、浏览器扩展或桌面 App 打开项目的**编辑**界面。

2、选择**通行密钥**字段的 <i class="fa-circle-minus">:circle-minus:</i>**删除**图标。

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/448nZ5ybyis0nUEwWsq6kt/8d16b96b525ccc83cdce8a65d690469a/Delete_a_passkey.png?w=1170&#x26;fm=avif" alt=""><figcaption><p>删除通行密钥</p></figcaption></figure></div>

3、选择**删除**以确认。

4、选择**保存**。

### 导出和导入通行密钥 <a href="#export-and-import-passkeys" id="export-and-import-passkeys"></a>

通行密钥包含在 Bitwarden 生成的 [JSON 导出](../../import-and-export/export-vault-data.md)文件中，导出后即可[导入到 Bitwarden 账户](../../import-and-export/import-data.md)中。

在移动设备上，也可以使用 FIDO 凭证交换协议 (CXP) 直接[导入](../../import-and-export/import-data.md#yi-dong-duan)和[导出](../../import-and-export/export-vault-data.md#yi-dong-duan)通行密钥（适用于 iOS 26+ 和 Android 14+）。相关的应用程序都必须支持 CXP。
