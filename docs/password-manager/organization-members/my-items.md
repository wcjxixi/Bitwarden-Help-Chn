# 我的项目

{% hint style="success" %}
对应的[官方文档地址](https://bitwarden.com/help/my-items/)
{% endhint %}

「**我的项目**」是共享密码库成员存储项目的地方，这些项目不需要与其他用户共享但仍然归组织所有。「我的项目」可供受[集中化组织所有权](../../admin-console/oversight-visibility/enterprise-policies.md#centralize-organization-ownership)策略约束的成员开放。

所有者或管理员启用该策略后，「**我的项目**」将被添加到每一位成员的密码库中，并且根据策略的设置，用户可能会被提示[将项目从「我的密码库」转移到「我的项目」](transfer-ownership.md)。

{% hint style="warning" %}
目前，Bitwarden 仅建议对尚未开始推广的组织启用[强制组织数据所有权策略](../../admin-console/oversight-visibility/enterprise-policies.md#centralize-organization-ownership)。如果您的组织在 [2025.11.0](../../release-notes.md#id-2025.11.0) 版本之前激活了该策略，将为自该版本以后确认的成员创建「**我的项目**」。现有成员将不会拥有「**我的项目**」，并且可以继续使用他们的「**我的密码库**」。
{% endhint %}

「**我的项目**」是每个成员存储项目的主要位置，特别是那些不需要与其他成员共享的项目：

* 「**我的项目**」中的项目归组织所有。这些项目除该成员外，任何人无法直接访问，但会记录[事件日志](../../admin-console/oversight-visibility/event-logging/event-logs.md)和组织[健康报告](../your-vault/security-tools/vault-health-reports.md)。
* 成员不能在[将项目分配到共享文件夹](sharing.md)之前，与其它成员共享「**我的项目**」中的项目。
* 通过[共享文件夹](../../admin-console/manage-shared-items/shared-folder/about-shared-folder.md)共享给成员的项目无法移动或添加到「**我的项目**」。
* 当成员账户被[移除](../../admin-console/manage-members/revoke-remove/permanently-remove-access.md)或[删除](../../admin-console/manage-members/revoke-remove/delete-member-accounts.md)后，「**我的项目**」中的项目将转移给组织管理员。

## 定位「我的项目」 <a href="#locating-my-items" id="locating-my-items"></a>

「**我的项目**」可作为密码库筛选器在任何 Bitwarden App 中使用，例如在网页 App 中：

<div data-with-frame="true"><figure><img src="https://bitwarden.com/assets/7f20Jamu35GDGYF4sOmsgn/95b3805a857949b8a785fa0fff1242dc/my_items_in_the_web_app.png?w=1200&#x26;fm=avif" alt=""><figcaption><p>网页 App 中的「我的项目」</p></figcaption></figure></div>

注意在这个截图中，**所有者**列指示该项目归企业组织所有。

## 使用「我的项目」 <a href="#use-my-items" id="use-my-items"></a>

### 保存到「我的项目」 <a href="#save-to-my-items" id="save-to-my-items"></a>

对于拥有访问权限的成员，「**我的项目**」将是保存新项目的默认文件夹：

<div data-with-frame="true"><figure><img src="https://bitwarden.com/assets/5Z9lis0vkv5MNSWWIy8XHW/a18d44479f4e3387f015327fb6e7c00c/Save_to_My_items.png?w=1200&#x26;fm=avif" alt=""><figcaption><p>保存到「我的项目」</p></figcaption></figure></div>

### 导入到「我的项目」 <a href="#import-to-my-items" id="import-to-my-items"></a>

对于拥有访问权限的成员，「**我的项目**」可以被选择作为文件夹来[导入数据](../import-and-export/import-data.md)到其中：

<div data-with-frame="true"><figure><img src="https://bitwarden.com/assets/3PO3iAbypeTCIXsWCu2jQ2/b2d501f51022f5b974299dd4a5dbf04a/Import_to_My_items.png?w=1200&#x26;fm=avif" alt=""><figcaption><p>导入到「我的项目」</p></figcaption></figure></div>

在任何 Bitwarden 客户端上，成员可以通过从**共享文件夹**下拉菜单中选择「**我的项目**」来[导入项目](../import-and-export/import-data.md)到其中。

{% hint style="info" %}
将文件导入到「**我的项目**」后，该文件中的任何文件夹引用都不会保留。导入完成后，您可以将导入的数据整理到[文件夹](../your-vault/vault-navigation/folders.md)中。
{% endhint %}

## 离职后 <a href="#after-offboarding" id="after-offboarding"></a>

当成员被[移除](../../admin-console/manage-members/revoke-remove/permanently-remove-access.md)或[删除](../../admin-console/manage-members/revoke-remove/delete-member-accounts.md)后，「**我的项目**」中的项目将自动转移给管理员。此后，管理员可以决定如何处理这些项目，例如将它们转移到其他成员使用的共享文件夹中，或清除它们。了解更多有关[员工离职和继任后转移项目](../../admin-console/manage-members/revoke-remove/permanently-remove-access.md)的信息。

{% hint style="info" %}
禁用**集中化组织所有权**策略不会将「**我的项目**」中已有的项目恢复为个人所有的状态。了解[禁用此策略后会发生什么情况](transfer-ownership.md)。
{% endhint %}
