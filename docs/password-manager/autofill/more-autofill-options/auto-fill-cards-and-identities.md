# 自动填充支付卡 & 身份

{% hint style="success" %}
对应的[官方文档地址](https://bitwarden.com/help/article/auto-fill-card-id/)
{% endhint %}

Bitwarden 不仅限于[自动填充用户名和密码](../autofill-from/autofill-from-browser-extensions.md)！Bitwarden 浏览器扩展和 Android App 还可以自动填充[支付卡](../../your-vault/vault-items/vault-items.md#zhi-fu-ka)和[身份](../../your-vault/vault-items/vault-items.md#shen-fen)，从而简化网上购物、账户创建等操作。

## 设置支付卡 & 身份自动填充 <a href="#set-up-card-and-identity-autofill" id="set-up-card-and-identity-autofill"></a>

对于 Android，请确认[标准自动填充设置](../autofill-from/autofill-from-android.md)已完成。自动填充支付卡和身份无需任何额外步骤。

对于浏览器扩展，有一些可自定义的选项用于自动填充支付卡和身份。要将支付卡和身份添加到列出的自动填充建议中，请转到**设置** → **自动填充**，然后选择：

* **在密码库视图中始终将支付卡显示为自动填充建议**：将支付卡包含在密码库视图的建议中。当定位于**自动填充建议**中时，点击支付卡项目即可自动填充。
* **在密码库视图中始终将身份显示为自动填充建议**：将身份包含在密码库视图的建议中。当定位于**自动填充建议**中时，点击身份项目即可自动填充。

{% hint style="info" %}
自动填充建议始终优先于[收藏](../../your-vault/vault-navigation/favorites.md)。如果您有收藏的支付卡或身份，当开启这些选项后，它们会从**收藏**跳转至**自动填充建议**中。
{% endhint %}

要将支付卡和身份包含在浏览器扩展的[内嵌自动填充菜单](../autofill-from/autofill-from-browser-extensions.md#inline-menu)中：

1. 转到**设置** → **自动填充**。
2. 勾选**在表单字段上显示自动填充建议**。
3. 请勾选要激活的设置：
   * **将身份显示为建议**
   * **将支付卡显示为建议**

## 使用支付卡 & 身份自动填充 <a href="#use-card-and-identity-autofill" id="use-card-and-identity-autofill"></a>

{% hint style="info" %}
如果您拥有共享密码库的访问权限，策略可能会[阻止使用支付卡项目](../../../admin-console/oversight-visibility/enterprise-policies.md#remove-card-item-type)，导致无法自动填充这些项目。
{% endhint %}

您可以使用几种不同的方式来自动填充支付卡或身份：

{% tabs %}
{% tab title="浏览器扩展" %}
### 使用内嵌菜单 <a href="#using-the-inline-menu" id="using-the-inline-menu"></a>

要使用内嵌自动填充菜单启用支付卡和身份自动填填充功能，请按照上一章节所述，启用**将身份显示为建议**和**将支付卡显示为建议**选项。同时，**在表单字段上显示自动填充建议**选项也必须启用。

启用后，当您点击表单时，将列出您存储的支付卡和身份。填充表单信息时，选择您希望使用的支付卡或身份：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/2IZKkQJjPBvDgT3Z6IZMoR/7a0876e25bbffe18b5068e8fb2714c93/2026-10-20_13-57-49.png?w=759&#x26;fm=avif" alt=""><figcaption><p>内嵌自动填充支付卡</p></figcaption></figure></div>

{% hint style="info" %}
如果您的 Bitwarden 密码库中没有已保存的支付卡或身份，您可以在填写信息后从内嵌菜单中选择 <i class="fa-plus">:plus:</i>**新增支付卡** / **新增身份**，以将新项目保存到您的 Bitwarden 密码库中。
{% endhint %}

### 使用浏览器扩展的密码库视图 <a href="#using-the-browser-extensions-vault-view" id="using-the-browser-extensions-vault-view"></a>

要从扩展的密码库中自动填充支付卡或身份，请按照上一章节所述，打开**在密码库视图中将支付卡显示为自动填充建议**和**在密码库视图中将身份显示为自动填充建议**选项。

打开后，您的支付卡和身份将出现在**密码库**视图的**自动填充建议**部分。点击支付卡或身份上的任意位置即可自动填充：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/6pAzbzTCQocsPHEusxtFHJ/ea23812fde63e544ef8428c86b8f3cfd/2026-10-20_14-02-02.png?w=938&#x26;fm=avif" alt=""><figcaption><p>点击支付卡以自动填充</p></figcaption></figure></div>

浏览器扩展会查找网页上与支付卡或身份相对应的任何字段，并自动填充它们。

### 使用上下文菜单 <a href="#using-the-context-menu" id="using-the-context-menu"></a>

{% hint style="info" %}
目前 Safari 浏览器扩展不支持使用上下文菜单的自动填充功能。
{% endhint %}

无需打开浏览器扩展，您可以通过右键点击输入字段，然后使用 **Bitwarden** → **自动填充**选项来自动填充支付卡和身份。如果您在尝试执行此操作时密码库已锁定，则会打开一个窗口，提示您解锁。解锁后，浏览器扩展将自动继续自动填充您的信息。

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/6GKKvIe7GwwOBtp9gmh862/4d39f59a8a862bb83d53e50f9f68d107/2024-12-03_09-12-06.png?w=823&#x26;fm=avif" alt=""><figcaption><p>浏览器扩展上下文菜单</p></figcaption></figure></div>

### 使用键盘快捷键 <a href="#using-keyboard-shortcuts" id="using-keyboard-shortcuts"></a>

可以使用键盘快捷键自动填充支付卡和身份。要使用此功能，必须手动为支付卡和身份设置键盘快捷键：

1、打开 Bitwarden 浏览器扩展，然后选择 <i class="fa-gear-complex">:gear-complex:</i>**设置**。

2、从设置菜单中选择**自动填充**，然后选择**管理快捷键**以打开浏览器自动填充设置窗口。

3、在 Bitwarden Password Manager 键盘快捷键中，配置您希望用于**为当前网站自动填充最后一次使用的支付卡**和**为当前网站自动填充最后一次使用的身份**的键盘快捷键。
{% endtab %}

{% tab title="Android App" %}
在 Android 上，支付卡和身份将自动以建议的形式内嵌（在您的键盘中），或以弹窗的形式出现在字段上方，具体取决于[激活了哪种自动填充方式](../autofill-from/autofill-from-android.md#autofill-methods)。目前，此功能适用于 Chrome 和 Chromium 浏览器。例如，以弹窗的形式：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/2ekny75ulY7xoyqz80Kz1z/f3954ac976db5283aa064efc6a78cc5e/2025-08-12_10-32-44.png?w=727&#x26;fm=avif" alt=""><figcaption><p>Android 支付卡弹窗</p></figcaption></figure></div>
{% endtab %}
{% endtabs %}
