# 登录到多个账户

{% hint style="success" %}
对应的[官方文档地址](https://bitwarden.com/help/account-switching/)
{% endhint %}

您可以在 Bitwarden 浏览器扩展、桌面 App 和移动 App 中同时登录**最多 5 个** Bitwarden 账户。这样，您可以快速访问所有已保存的项目，同时又能将它们分别存储在不同的账户中，例如个人账户和工作账户。登录后，您可以无缝切换 Bitwarden 账户以访问不同的密码库。

{% hint style="info" %}
登录多个账户不会在账户之间转移项目。如果您想将保存的项目从一个 Bitwarden 账户移动到另一个账户，请[导入您的数据](../../password-manager/import-and-export/import-data.md)。
{% endhint %}

{% tabs %}
{% tab title="浏览器扩展" %}
要登录更多账户，请从顶部菜单栏中选择当前已登录的账户：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/7xbbMZ89zcTHz6ee0cA1MK/0065d7530679988f5e30bc56249ca22a/2026-10-05_09-45-54.png?w=1100&#x26;fm=avif" alt=""><figcaption><p>浏览器扩展账户切换</p></figcaption></figure></div>

选择账户图标后，从账户切换菜单中选择 <i class="fa-plus">:plus:</i>**添加账户**：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/343trVk3zLCF7Z12uA5wjO/4ac4f579aa638d4e6f91a01078bf8385/2026-10-05_09-52-50.png?w=1100&#x26;fm=avif" alt=""><figcaption><p>浏览器扩展添加账户</p></figcaption></figure></div>

{% hint style="success" icon="lightbulb" %}
如果您在多个服务器上拥有账户，例如，如果您的雇主自行托管 Bitwarden 并已向您发放了[家庭赞助](../../admin-console/manage-members/sponsored-families/sponsored-families-for-members.md)，请使用登录界面上的**服务器选择器**下拉菜单 ，然后选择**自托管**菜单，将**服务器 URL** 更改为此账户的 URL。

<img src="https://bitwarden.com/assets/1Bc4QseUed27nuuhbeD7WR/e5dbca7997cb8efe1ebbff001813354e/2026-01-28_09-16-56.png?w=1001&#x26;fm=avif" alt="桌面端服务器选择器" data-size="original">

在这个例子中，您的工作账户可能会使用类似 `https://your.company.bitwarden.com` 的地址，而您的家庭密码库可能会使用 `https://vault.bitwarden.com`。
{% endhint %}

登录第二个账户后，您可以从同一菜单中快速切换它们，该菜单还将显示每个账户的密码库的当前状态（已锁定或已解锁）。如果您注销其中一个账户，它将从列表中移除。

## 自动填充 <a href="#auto-fill" id="auto-fill"></a>

如果您正使用账户切换，浏览器扩展将默认自动填充当前活动账户账户的凭据。
{% endtab %}

{% tab title="移动端" %}
要登录更多账户，请从顶部菜单栏中选择当前已登录的账户，然后选择 <i class="fa-plus">:plus:</i>**添加账户**。

<div data-with-frame="true"><figure><img src="https://bitwarden.com/assets/56xAZhiS6wZqKktMlFwbVn/9af5d0ce782af44fc48ebfd8057ddc4c/2025-01-21_14-58-15.png?w=713&#x26;fm=avif" alt=""><figcaption><p>移动端账户切换</p></figcaption></figure></div>

选择 <i class="fa-plus">:plus:</i>**添加账户**将带您进入登录界面：

<div data-with-frame="true"><figure><img src="https://bitwarden.com/assets/112EwzW6sPKPGu65R8rKHc/679b2686d9b67e5ccb37a2ebf56ea062/2025-01-21_15-04-00.png?w=710&#x26;fm=avif" alt=""><figcaption><p>移动端登录</p></figcaption></figure></div>

{% hint style="success" icon="lightbulb" %}
如果您在多个服务器上拥有账户，例如，如果您的雇主自行托管 Bitwarden 并已向您发放了[家庭赞助](../../admin-console/manage-members/sponsored-families/sponsored-families-for-members.md)，请使用登录界面上的**服务器选择器**下拉菜单 ，然后选择**自托管**菜单，将**服务器 URL** 更改为此账户的 URL。

<img src="https://bitwarden.com/assets/1Bc4QseUed27nuuhbeD7WR/e5dbca7997cb8efe1ebbff001813354e/2026-01-28_09-16-56.png?w=1001&#x26;fm=avif" alt="桌面端服务器选择器" data-size="original">

在这个例子中，您的工作账户可能会使用类似 `https://your.company.bitwarden.com` 的地址，而您的家庭密码库可能会使用 `https://vault.bitwarden.com`。
{% endhint %}

登录第二个账户后，您可以从同一菜单中快速切换它们，该菜单还将显示每个账户的密码库的当前状态（已锁定或已解锁）。如果您注销其中一个账户，它将从列表中移除，除非[密码库超时](vault-timeout-options.md)设置为注销。

{% hint style="info" %}
大多数密码库操作，包括添加新项目或文件夹、同步、自动填充以及[密码库超时](vault-timeout-options.md)和解锁（[PIN 码](more-log-in-unlock-methods/unlock-with-pin.md) 或[生物识别](more-log-in-unlock-methods/unlocking-with-biometrics.md)）等设置仅适用于活动账户，您可以通过 App 顶部菜单栏中显示的图标来确定活动账户。

但某些选项，例如[主题](../../password-manager/your-vault/appearance/change-app-appearance.md)，则适用于所有账户。
{% endhint %}

## 自动填充 <a href="#auto-fill" id="auto-fill"></a>

如果您正使用账户切换，您的移动 App 将默认自动填充当前活动账户账户的凭据，但是，您可以在自动填充期间从一个账户切换到另一个账户。
{% endtab %}

{% tab title="桌面端" %}
要登录更多账户，请从桌面 App 的右上角选择当前已登录的账户，然后选择 <i class="fa-plus">:plus:</i>**添加账户**。

<div data-with-frame="true"><figure><img src="https://bitwarden.com/assets/7fpUmakpNIByzoWQa1cU8L/9c8cda2c8b1aaf32991475dc57af6d90/2026-10-05_10-11-28.png?w=1307&#x26;fm=avif" alt=""><figcaption><p>桌面 App 账户切换</p></figcaption></figure></div>

选择 <i class="fa-plus">:plus:</i>**添加账户**将带您进入登录界面：

<div data-with-frame="true"><figure><img src="https://bitwarden.com/assets/6Dvz7SzKBp90RDcROWgBhW/ea3a23cee893d34d62e2086b18b90179/2026-10-05_10-16-48.png?w=1307&#x26;fm=avif" alt=""><figcaption><p>桌面 登录</p></figcaption></figure></div>

{% hint style="success" icon="lightbulb" %}
如果您在多个服务器上拥有账户，例如，如果您的雇主自行托管 Bitwarden 并已向您发放了[家庭赞助](../../admin-console/manage-members/sponsored-families/sponsored-families-for-members.md)，请使用登录界面上的**服务器选择器**下拉菜单 ，然后选择**自托管**菜单，将**服务器 URL** 更改为此账户的 URL。

<img src="https://bitwarden.com/assets/1Bc4QseUed27nuuhbeD7WR/e5dbca7997cb8efe1ebbff001813354e/2026-01-28_09-16-56.png?w=1001&#x26;fm=avif" alt="桌面端服务器选择器" data-size="original">

在这个例子中，您的工作账户可能会使用类似 `https://your.company.bitwarden.com` 的地址，而您的家庭密码库可能会使用 `https://vault.bitwarden.com`。
{% endhint %}

登录第二个账户后，您可以从同一菜单中快速切换它们，该菜单还将显示每个账户的密码库的当前状态（已锁定或已解锁）。如果您注销其中一个账户，它将从列表中移除。

{% hint style="info" %}
大多数密码库操作，包括添加新项目或文件夹、同步、搜索以及[密码库超时](vault-timeout-options.md)和解锁（[PIN 码](more-log-in-unlock-methods/unlock-with-pin.md) 或[生物识别](more-log-in-unlock-methods/unlocking-with-biometrics.md)）等设置仅适用于活动账户，您可以通过显示在 App 右上角中的电子邮件来确定活动账户。

但某些**偏好设置**，则适用于**所有账户**：

<img src="https://bitwarden.com/assets/4tZUuuDPHnHQh5RNihx0TB/63290eceefd57d9a88a3e8a34225c3f8/2026-10-05_10-20-11.png?w=1307&#x26;fm=avif" alt="适用于所有账户的桌面端设置" data-size="original">
{% endhint %}
{% endtab %}
{% endtabs %}
