# Send 生命周期

{% hint style="success" %}
对应的[官方文档地址](https://bitwarden.com/help/article/send-lifespan/)
{% endhint %}

与传统的 Bitwarden 密码库项目和文件附件不同，Send 是短暂的，**默认生命周期为 7 天**，使用[删除日期](send-lifespan.md#deletion-date)选项可设置为最长 30 天。当一个 Send 达到删除日期时，它将从 Bitwarden 系统中被清除，发送者和接收者都无法再次访问。

不同的客户端 App 允许您设置额外的访问限制，例如[到期日期](send-lifespan.md#expiration-date)和/或[最大访问次数](send-lifespan.md#maximum-access-count)。您也可以在任何时候手动[停用或删除](send-lifespan.md#manually-disable-or-delete) Send。

## 删除日期 <a href="#deletion-date" id="deletion-date"></a>

默认情况下，Send 会在创建七天后自动删除。使用**删除日期**选项，您可以将其更改为一系列预先指定的选项（例如，1 小时、1 天、14 天、30 天）。

删除日期可以设置为**自创建后最多 31 天**。

### 删除行为 <a href="#deletion-behavior" id="deletion-behavior"></a>

当一个 Send 达到其删除日期时：

* 对于接收者（即任何拥有已生成的链接的人），导航到 Send 链接时将显示一个消息，报告该 Send 不存在或不再可用。
* 对于发送者，一个 <i class="fa-trash-can">:trash-can:</i>**等待删除**的图标将出现在 Send 旁边。Send 将在几分钟内等待删除，之后它将从 Bitwarden 系统和发送者的 Send 视图中永久删除。

{% hint style="info" %}
已删除的 Send 不会发送到或存储在回收站中。删除确认后，您将无法访问 Send 内容。
{% endhint %}

## 到期日期 <a href="#expiration-date" id="expiration-date"></a>

{% hint style="info" %}
仅适用于网页 App 和桌面 App。
{% endhint %}

默认情况下，Send 永远不会过期，[但会被删除](send-lifespan.md#deletion-date)。使用**到期日期**选项，您可以将其更改为一系列预先指定的选项（例如，1 小时、1 天、7 天），或使用日期选择器指定一个**自定义**时间戳（或在文本输入中使用格式 `MM/DD/YYYY HH:MM AM/PM`）。

### 到期行为 <a href="#expiration-behavior" id="expiration-behavior"></a>

当一个 Send 达到其到期日期时：

* 对于接收者（即任何拥有生成的链接的人），导航到 Send 链接时将显示一个界面，报告该 Send 不存在或不再可用。
* 对于发送者，一个 <i class="fa-clock">:clock:</i>**到期**图标将出现在 Send 旁边。在 Send 视图中，发送者仍可访问该 Send，直到达到其指定的删除日期。

## 最大访问次数 <a href="#maximum-access-count" id="maximum-access-count"></a>

默认情况下，Send 可以无限次访问。如果您想限制查看，请在**最大访问次数**字段中输入一个数字。然后，您可以在下方监控**剩余查看次数**：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/0OzPRjLVfEDJ3EIZC90Cp/c309e761f8b8c616808d3321450034a8/Maximum_access_count.png?w=1400&#x26;fm=avif" alt=""><figcaption><p>最大访问次数</p></figcaption></figure></div>

{% hint style="success" icon="lightbulb" %}
最大访问次数中的**剩余查看次数**统计如下：

* 对于文本 Send，指链接被访问的次数。
* 对于文件 Send，指内容被下载的次数。
* 对于[共享项目 Send](../organization-members/sharing.md#share-via-link)，指链接被访问的次数。
{% endhint %}

### 最大访问次数行为 <a href="#maximum-access-count-behavior" id="maximum-access-count-behavior"></a>

当一个 Send 达到其指定的最大访问次数时：

* 对于接收者（即任何拥有已生成的链接的人），导航到 Send 链接时将显示一个界面，报告该 Send 不存在或不再可用。
* 对于发送者，一个 <i class="fa-circle-exclamation">:circle-exclamation:</i>**达到最大访问次数**图标将出现在 Send 旁边。发送者仍可访问该 Send，直到达到指定的**删除日期**。

## 手动停用或删除 <a href="#manually-deactivate-or-delete" id="manually-deactivate-or-delete"></a>

可以从任何 Bitwarden App 中手动禁用或删除 Send：

{% tabs %}
{% tab title="网页 App" %}
### 从网页 App 删除 <a href="#delete-from-the-web-vault" id="delete-from-the-web-vault"></a>

要从网页 App 删除 Send，请使用 <i class="fa-ellipsis-vertical">:ellipsis-vertical:</i> **选项**菜单，然后选择 <i class="fa-trash-can">:trash-can:</i>**删除**按钮：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/1PiQrX748LtTFXChfAIbFP/84f401203cd34a91e2bde950799f64a5/Delete_Send_in_web_app.png?w=1400&#x26;fm=avif" alt=""><figcaption><p>从网页 App 删除 Send</p></figcaption></figure></div>
{% endtab %}

{% tab title="浏览器扩展" %}
### 从浏览器扩展删除 <a href="#delete-from-browser-extensions" id="delete-from-browser-extensions"></a>

要从浏览器扩展删除 Send，请选择在您要删除的 Send 旁边的 <i class="fa-trash-can">:trash-can:</i>**回收站**图标：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/74CotzsfAWKjUQkXfuu7zq/3f9283fe779fbf4ff76def59264449de/Delete_Send_in_browser_extension2.png?w=500&#x26;fm=avif" alt=""><figcaption><p>从浏览器扩展删除 Send</p></figcaption></figure></div>
{% endtab %}

{% tab title="桌面端" %}
### 从桌面 App 删除 <a href="#delete-from-desktop-apps" id="delete-from-desktop-apps"></a>

要从桌面 App 删除 Send，请使用 <i class="fa-ellipsis-vertical">:ellipsis-vertical:</i> **选项**菜单，然后选择 <i class="fa-trash-can">:trash-can:</i>**删除**按钮：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/4IgMnKAEjk16bJdbuUkVeH/795f98163fca72996158f98d984a389a/Delete_Send_in_desktop.png?w=1400&#x26;fm=avif" alt=""><figcaption><p>从桌面 App 删除 Send</p></figcaption></figure></div>
{% endtab %}

{% tab title="移动端" %}
### 从移动 App 删除 <a href="#delete-from-mobile-apps" id="delete-from-mobile-apps"></a>

要从移动 App 删除 Send，请点击 <i class="fa-ellipsis">:ellipsis:</i> 选项菜单，然后点击**删除**选项：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/4jWcljHXWnKZcSZZmVNyQo/f460782cfec20a6246b9fcab1b4d9d1e/send-delete-mobile.png?w=650&#x26;fm=avif" alt=""><figcaption><p>从移动 App 删除 Send</p></figcaption></figure></div>
{% endtab %}

{% tab title="CLI" %}
### 从 CLI 禁用 <a href="#disable-from-the-cli" id="disable-from-the-cli"></a>

要从 CLI 禁用 Send，您需要使用 `edit` 命令将 `"disabled":false` 键值对更改为 `"disabled":true`，例如：

```batch
bw send get <id> | jq '.disabled=true' | bw encode | bw send edit
```

建议阅读 [CLI 上的 Send](send-from-cli.md)，以获取有关在 CLI 上使用 Send 的更多信息。

### 从 CLI 删除 <a href="#delete-from-the-cli" id="delete-from-the-cli"></a>

要从 CLI 删除 Send，请使用 `delete` 命令，并将 Send 的唯一 `id` 作为参数：

```batch
bw send delete <id>
```
{% endtab %}
{% endtabs %}
