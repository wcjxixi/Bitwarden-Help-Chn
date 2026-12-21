# 从 Android App 自动填充

{% hint style="success" %}
对应的[官方文档地址](https://bitwarden.com/help/article/auto-fill-android/)
{% endhint %}

Bitwarden 可以在 Android App 和网站中自动填充您的登录，让您既能快速登录，又能使用强大且唯一的密码。当您点击某个字段时，Bitwarden 会推荐与您当前使用的 App 或网站匹配的密码库项目。此外，您还可以[自动填充支付卡和身份](../more-autofill-options/auto-fill-cards-and-identities.md)，从而加快结账流程或表单填写速度。

目前，移动端自动填充尚不支持自定义字段和拆分登录工作流程（当用户名和密码字段显示在单独的界面上时）。

{% hint style="warning" %}
对于要安装的应用程序，请务必**仅安装并自动填充来自受信任来源**（例如 Google Play Store 或 F-Droid）**的应用程序**，因为恶意应用程序可能会伪造知名应用程序的包名称。[了解更多](../troubleshoot-autofill/forming-uris-for-autofill.md#android)。
{% endhint %}

## 设置自动填充 <a href="#set-up-autofill" id="set-up-autofill"></a>

根据您设备上所运行的 Android 版本，有几种不同的方式来启用 Bitwarden 上的自动填充功能。要设置自动填充：

1、导航至**设置** → **自动填充**。

2、点击**自动填充服务**以允许 Bitwarden 使用您保存的登录信息登录您设备上的 App。

3、当您的设备要求您提供用于密码、通行密钥和自动填充的首选服务时，请选择 **Bitwarden**。

4、返回 Bitwarden **设置** → **自动填充**界面，选择以下**显示自动填充建议**选项之一：

* **内嵌**：此选项将在键盘中建议自动填充的凭据。
* **弹窗**：此选项将在输入字段的弹出窗口中建议自动填充的凭据。

5、如果您使用 Brave 或 Chrome 作为网页浏览器，请打开**使用 Brave 自动填充集成**或**使用 Chrome 自动填充集成**选项，以确保自动填充功能在这些浏览器中能正常工作。更多信息，请参阅[下文](autofill-from-android.md#browser-integrations)。

{% hint style="info" %}
由于 Brave 和 Chrome Android App 的运行机制，除非手动启用浏览器标志，否则自动填充功能在使用 HTTP 的网站上将无法正常工作。要在 Brave/Chrome 上为 HTTP 网站启用自动填充功能：

1. 导航至 `brave://flags`
2. 搜索**被视为安全的不安全来源** ，然后启用该标志
3. 添加所需的 HTTP 域名/IP 地址，例如：`http://192.0.2.0/24` 或 `http://myserver.local`
4. 重启 Brave 浏览器
{% endhint %}

6、如果您想使用快速操作磁贴，请打开**使用无障碍**。当您的设备将您带到**无障碍**菜单时，也请在该位置打开 Bitwarden。

{% hint style="success" icon="lightbulb" %}
快速操作磁贴不需要在 Bitwarden 中打开**自动填充服务**，这意味着如果这是您的首选方式，您可以跳过前面的步骤，但您需要使用 <i class="fa-pen">:pen:</i> 图标编辑磁贴，以将 Bitwarden 磁贴选项放置在符合您使用习惯的位置。
{% endhint %}

{% hint style="info" %}
遇到问题了吗？请参阅我们的 [Android 自动填充故障排除](../troubleshoot-autofill/troubleshooting-android-auto-fill.md)指南。如果您仍然无法使用 Android 自动填充功能，请[联系我们](https://bitwarden.com/contact/)。
{% endhint %}

## 自动填充方式 <a href="#autofill-methods" id="autofill-methods"></a>

### 内嵌 <a href="#inline" id="inline"></a>

此方式在键盘中建议自动填充的凭据：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/2LxDxR7KcVd68U9UydYxat/e02408654528f4262a293de61e1439bb/2025-07-30_10-56-55.png?w=771&#x26;fm=avif" alt=""><figcaption><p>Android 内嵌自动填充</p></figcaption></figure></div>

如果您没有看到建议：

* 确保您使用的是 Android 11+ 和兼容的 IME (Input Method Editor)。
* 检查您使用的键盘 IME 是否支持内嵌。

### 弹窗 <a href="#popup" id="popup"></a>

当设备聚焦于包含[匹配登录项目](../troubleshoot-autofill/forming-uris-for-autofill.md)的输入框时，此方法会叠加显示弹出菜单。若密码库处于解锁状态，您将获得立即自动填充或打开密码库的选项：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/1fIoPhOLMcXzvd0Y8aw1pm/642f9f722291f2de3daf93f2fd9a6450/2025-07-30_10-59-13.png?w=705&#x26;fm=avif" alt=""><figcaption><p>Android 弹窗自动填充</p></figcaption></figure></div>

\
您将看到两个选项。第一个（上面的我的登录项目）将使用匹配的 URI 自动填充第一个登录（上面的 `my_username`）。第二个（上面的 **Bitwarden**）将允许您从具有匹配 URI 的登录列表中进行选择。

此方式要求 Android 8+。

### 浏览器集成 <a href="#browser-integrations" id="browser-integrations"></a>

如果您使用 Brave、Chrome 或 Vivaldi 作为您的网页浏览器，请打开**使用 Brave \<browser> 集成**选项（其中 **\<browser>** 是浏览器的名称），以确保自动填充功能在这些浏览器中能正常工作。此操作将引导您进入相应浏览器的设置界面，您需在此启用此选项以使用第三方服务。

这是 Chrome 所必需的，以便它能够安全地使用 Bitwarden 通过其受保护的自动填充系统自动填充密码，并且要求在 Bitwarden 中启用**自动填充服务**，并且安装的 Chrome App 版本至少为 135。这些选项将禁用浏览器内置的自动填充功能，转而使用 Bitwarden。

{% hint style="warning" %}
Bitwarden 会自动检测您是否正在使用 **Edge、Opera 或 Samsung Internet**，无需为这些浏览器启用集成选项，并且会在这些浏览器中使用改进后的自动填充逻辑。

在使用 Edge、Opera 或 Samsung Internet 时，请务必仅自动填充受信任且合法的网站，因为存在一个可能导致凭据被自动填充到恶意网站的嵌入式或隐藏的 iframe 中的漏洞。
{% endhint %}

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/1Qm4g428OlYOBvzAxKwUNU/77106f75d8f5af42bed8bde4db9dc325/2025-07-30_13-14-04.png?w=892&#x26;fm=avif" alt=""><figcaption><p>启用 Android 集成</p></figcaption></figure></div>

### 快速操作磁贴 <a href="#quick-action-tiles" id="quick-action-tiles"></a>

快速操作磁贴使用 Android 无障碍服务，让您能在通知下拉设置菜单中直接访问自动填充操作。快速操作磁贴不需要在 Bitwarden 中打开**自动填充服务**，但您需要使用 <i class="fa-pen">:pen:</i> 图标编辑磁贴，以将 Bitwarden 磁贴选项放置在符合您使用习惯的位置。

{% hint style="info" %}
在运行 Android 17 的设备上，启用「高级保护」会阻止 Bitwarden 访问辅助功能服务。因此，快速操作磁贴将无法使用。您可以改用其他[自动填充方式](autofill-from-android.md#autofill-methods)。
{% endhint %}

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/7MHfjTUrRjdLtBoyL3Ukz2/7980adfc9de7b6b2659f1955d3d987fd/2025-07-30_11-07-51.png?w=745&#x26;fm=avif" alt=""><figcaption><p>Android 快速操作自动填充</p></figcaption></figure></div>

要使用快速操作磁贴，请导航至需要自动填充的页面或 App，向下滑动以访问磁贴，然后点击要使用的磁贴。

## ~~兼容模式~~ <a href="#compatibility-mode" id="compatibility-mode"></a>

~~启用**为浏览器自动填充使用兼容模式**选项后，将启用一种安全性较低的自动填充逻辑，该逻辑与更多浏览器兼容，尤其是 Edge、Opera 和 Samsung Internet 浏览器。~~

~~兼容模式允许 Bitwarden 从地址栏检测匹配的 URI 来进行自动填充，而不仅仅是从表单的属性（例如用户名或密码）中检测。这有助于自动填充在更广泛的场景下工作，但也会在某些浏览器中引入风险。~~

{% hint style="warning" %}
~~在某些浏览器中启用兼容模式会引入一个漏洞，该漏洞可能允许恶意网站将凭据自动填充到嵌入式或隐藏的 iframe 中：~~

* ~~Chrome、Brave 和 Firefox 将始终使用标准的自动填充逻辑，无论是否启用此选项，从而确保您获得最大程度的保护。~~
* ~~Edge、Opera 和 Samsung Internet 将使用安全性较低的自动填充逻辑。如果您启用此选项，请务必仅在受信任的合法网站上使用自动填充功能。~~
{% endhint %}

## 自动填充通行密钥 <a href="#autofill-passkeys" id="autofill-passkeys"></a>

Bitwarden Android App 可用于存储和自动填充通行密钥。要启用自动填充通行密钥，请导航至**设置** → **自动填充**，然后点击**通行密钥管理**以访问 Android 设置，将 Bitwarden 配置为您的通行密钥提供程序。请注意，Android 系统不允许 Bitwarden 等第三方通行密钥提供程序支持基于通行密钥的 2FA（又称「不可发现凭据」）；Bitwarden 存储的通行密钥只能用作主要登录凭据。了解更多有关[在 Android 上存储和自动填充通行密钥](../more-autofill-options/autofill-passkeys.md#android)的信息 。

## 自动填充期间切换账户 <a href="#switch-accounts-during-autofill" id="switch-accounts-during-autofill"></a>

如果您[登录了多个账户](../../../account/log-in-and-unlock/account-switching.md)，您的移动 App 将默认尝试自动填充当前活动账户的凭据。在自动填充过程中，您可以通过轻按头像气泡来切换账户。
