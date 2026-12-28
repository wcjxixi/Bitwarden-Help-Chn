# 导出共享密码库

{% hint style="success" %}
对应的[官方文档地址](https://bitwarden.com/help/export-shared-vaults/)
{% endhint %}

对于共享密码库，导出数据并存储在安全位置是确保备份可以访问的一种好方法。共享密码库可以从网页 App 和 CLI 导出。密码库数据在导出前会在客户端本地解密，这意味着在创建导出时，不会在互联网上传输未加密的数据。导出共享密码库数据有两种方式：

* 具有[管理权限](../shared-folder/shared-folder-permissions.md)的成员可以按照[此流程](../../../password-manager/import-and-export/export-vault-data.md)导从他们拥有权限的共享文件夹中导出项目数据。
* [管理员、所有者和具有合适权限的自定义用户](../../manage-members/member-roles.md)可以按照本文中的说明导出所有共享密码库数据。
* 用户处于活动状态时，无法导出已启用[集中化组织所有权策略](../../oversight-visibility/enterprise-policies.md#centralize-organization-ownership)的共享密码库的成员的「我的项目」。

可以采用几种不同的格式进行导出，但 Bitwarden 推荐使用[加密的 .json 选项](../../../password-manager/import-and-export/encrypted-exports.md)以获得最佳安全性和更完整的导出，因为 `.csv` 文件当前不无法导出支付卡或身份，并且只有 `.json` 导出包含[存储的通行密钥](../../../password-manager/autofill/more-autofill-options/autofill-passkeys.md)和 [SSH 密钥](../../../password-manager/developer-tools/ssh/ssh-agent.md)。有关组织密码库导出中包含的所有项目和字段的完整列表，请参阅此 <i class="fa-arrow-down-to-bracket">:arrow-down-to-bracket:</i> [JSON 示例](https://bitwarden.com/assets/2oQPd5ZsY1N0hph4N6pBrY/b5fc7c05ac238d71d9a1902a58559cc6/Organization_vault_export.json)。

{% tabs %}
{% tab title="网页 App" %}
要从网页 App 导出您的组织数据：

1、使用产品切换器打开 **Admin Console**：

2、从导航栏选择**设置** → **导出**：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/2UQyeVwsMcc1f7vcJOnnUO/b9627d0536601133ad2cf1afd5d2e46b/2026-10-07_13-44-16.png?w=1290&#x26;fm=avif" alt=""><figcaption><p>导出共享密码库</p></figcaption></figure></div>

3、在导出页面，选择一种**文件格式**（`.json`、`.csv` 或 `.json (Encrypted)`），然后选择**确认格式**按钮。

{% hint style="warning" %}
除非您使用[加密导出](../../../password-manager/import-and-export/encrypted-exports.md)，否则请勿通过不安全的渠道（例如电子邮件）存储或发送导出的文件，用完后请立即将其删除。
{% endhint %}

4、输入您的主密码，然后选择**导出**按钮。

{% hint style="info" %}
导出共享密码库数据将被[事件日志](../../oversight-visibility/event-logging/event-logs.md)捕获。
{% endhint %}
{% endtab %}

{% tab title="CLI" %}
{% hint style="success" icon="lightbulb" %}
在导出之前请使用 `bw sync` 同步您的密码库，以确保包含最新的信息。
{% endhint %}

要通过 CLI 导出您的共享密码库，请使用带 `--organizationid <orgId>` 选项的 `export` 命令。默认情况下，`export` 导出密码库为 `.csv` 文件并保存在工作目录下，但可以通过使用选项来更改此行为：

```batch
bw export my-master-password --organizationid 7063feab-4b10-472e-b64c-785e2b870b92 --output /users/me/documents/ --format json
```

{% hint style="success" icon="lightbulb" %}
如果您不知道您的 `organizationid` 值，可以在命令行使用 `bw list organizations` 来获取它。
{% endhint %}

更多详情，请参阅 Bitwarden [CLI 文档](../../../password-manager/developer-tools/cli/password-manager-cli.md)。

{% hint style="info" %}
导出共享密码库数据将被[事件日志](../../oversight-visibility/event-logging/event-logs.md)捕获。
{% endhint %}
{% endtab %}
{% endtabs %}
