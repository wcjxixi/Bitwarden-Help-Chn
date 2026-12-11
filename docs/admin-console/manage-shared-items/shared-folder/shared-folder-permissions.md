# 共享文件夹权限

{% hint style="success" %}
对应的[官方文档地址](https://bitwarden.com/help/shared-folder-permissions/)
{% endhint %}

共享文件夹权限决定了[群组](../../manage-members/groups.md)或成员可以对特定共享文件夹中的项目进行哪些操作，比如修改项目，或更改谁拥有访问权限。

{% hint style="info" %}
这些成员权限共同决定了访问权限：

* [成员角色](../../manage-members/member-roles.md)定义谁以执行组织级别的操作。
* [共享文件夹设置](shared-folder-settings.md)指定哪些成员角色可以**在整个组织中**创建、管理或删除共享文件夹。
* [共享文件夹权限](shared-folder-permissions.md)控制特定用户或群组可以**在单个共享文件夹中**执行哪些操作。
{% endhint %}

## 分配权限 <a href="#assign-permissions" id="assign-permissions"></a>

共享文件夹权限是在首次将成员或群组[分配给共享文件夹](assign-users-to-shared-folder.md)时设置的。基于[成员角色](../../manage-members/member-roles.md)和[共享文件夹设置](shared-folder-settings.md)，三种类型的用户可以更新权限：

* 在共享文件夹中拥有**管理**权限的任何成员都可以更改分配给同一共享文件夹的群组和成员的权限。
* 被授予**编辑任何共享文件夹**权限的[自定义角色](../../manage-members/member-roles.md#custom-role)成员可以更改分配给任何共享文件夹的群组和成员的集合权限。
* 如果**所有者和管理员可以管理所有共享文件夹和项目**设置为开启，则所有所有者和管理员都可以更改任何共享文件夹的权限。

要查看或更新共享文件夹权限：

1、打开您的密码库中的共享文件夹。

2、选择共享文件夹名称旁边的  <i class="fa-ellipsis-vertical">:ellipsis-vertical:</i> **选项菜单**。

3、选择**编辑访问权限**：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/3CBN5Em0nHhMdzbzPWoLJe/2e38525dffec235853b4a10fddfc1c8b/Edit_a_shared_folder.png?w=1400&#x26;fm=avif" alt=""><figcaption><p>编辑共享文件夹</p></figcaption></figure></div>

4、从**权限**下拉菜单中，为群组或成员选择一个权限级别。

5、选择**保存**。

{% hint style="success" icon="lightbulb" %}
企业版组织可以查看[成员访问报告](../../../password-manager/your-vault/security-tools/vault-health-reports.md#member-access)，以了解成员对哪些共享文件夹拥有访问权限、他们在每个已分配的共享文件夹中的权限级别等。
{% endhint %}

## 权限 <a href="#permissions" id="permissions"></a>

您可以为单个成员或整个[群组](../../manage-members/groups.md)设置权限，这与[成员角色](../../manage-members/member-roles.md)不同，成员角色是为每个成员单独设置的。成员和群组默认拥有**查看项目**权限。如果成员单独拥有一个权限，又通过群组拥有另一个权限，则**成员级别的权限会覆盖群组级别的权限**。

如果共享文件夹具有 [Privileged Controls 访问规则](../../../privileged-controls/access-rules.md)，这些权限仍然适用，但成员（包括所有者和管理员）必须先请求并发起对项目的访问权限，才能查看其凭据、自动填充、编辑或删除项目。下表列出了每个权限允许的操作，以及共享文件夹设置或成员角色何时会影响这些权限：

<table data-search="false"><thead><tr><th>操作</th><th>查看项目</th><th>查看项目，隐藏密码</th><th>编辑项目</th><th>编辑项目，隐藏密码</th></tr></thead><tbody><tr><td>查看已分配的共享文件夹中的共享项目</td><td><i class="fa-check">:check:</i></td><td><i class="fa-check">:check:</i></td><td><i class="fa-check">:check:</i></td><td><i class="fa-check">:check:</i></td></tr><tr><td>查看已分配的共享文件夹中的共享项目的<a href="../../../password-manager/your-vault/vault-items/custom-fields.md">隐藏字段</a></td><td><i class="fa-check">:check:</i></td><td><i class="fa-xmark">:xmark:</i></td><td><i class="fa-check">:check:</i></td><td><i class="fa-xmark">:xmark:</i></td></tr><tr><td>可以自动填充共享项目，包括<a href="../../../password-manager/your-vault/vault-items/custom-fields.md">隐藏字段</a><br><br>*隐藏字段受限但不阻止访问。请将隐藏密码视为共享凭据。</td><td><i class="fa-check">:check:</i></td><td><i class="fa-check">:check:</i></td><td><i class="fa-check">:check:</i></td><td><i class="fa-check">:check:</i></td></tr><tr><td>将项目添加到已分配的共享文件夹</td><td><i class="fa-xmark">:xmark:</i></td><td><i class="fa-xmark">:xmark:</i></td><td><i class="fa-check">:check:</i></td><td><i class="fa-check">:check:</i></td></tr><tr><td>将已分配的共享文件夹中的项目添加到另一个的共享文件夹</td><td><i class="fa-xmark">:xmark:</i></td><td><i class="fa-xmark">:xmark:</i></td><td><i class="fa-check">:check:</i></td><td><i class="fa-check">:check:</i></td></tr><tr><td>编辑已分配的共享文件夹中的项目</td><td><i class="fa-xmark">:xmark:</i></td><td><i class="fa-xmark">:xmark:</i></td><td><i class="fa-check">:check:</i></td><td><i class="fa-check">:check:</i></td></tr><tr><td>编辑已分配的共享文件夹中的隐藏字段</td><td><i class="fa-xmark">:xmark:</i></td><td><i class="fa-xmark">:xmark:</i></td><td><i class="fa-check">:check:</i></td><td><i class="fa-xmark">:xmark:</i></td></tr><tr><td>从已分配的共享文件夹中移除项目</td><td><i class="fa-xmark">:xmark:</i></td><td><i class="fa-xmark">:xmark:</i></td><td><i class="fa-check">:check:</i></td><td><i class="fa-xmark">:xmark:</i></td></tr><tr><td>从已分配的共享文件夹中删除项目</td><td><i class="fa-xmark">:xmark:</i></td><td><i class="fa-xmark">:xmark:</i></td><td><i class="fa-check">:check:</i> 如果关闭了<strong>限制为具有管理权限的成员可以删除项目</strong><a href="shared-folder-settings.md#restrict-item-deletion-to-members-with-the-manage-collection-permissions">设置</a></td><td><i class="fa-check">:check:</i> 如果关闭了<strong>限制为具有管理权限的成员可以删除项目</strong><a href="shared-folder-settings.md#restrict-item-deletion-to-members-with-the-manage-collection-permissions">设置</a></td></tr><tr><td>删除已分配的共享文件夹</td><td><i class="fa-xmark">:xmark:</i></td><td><i class="fa-xmark">:xmark:</i></td><td><i class="fa-xmark">:xmark:</i></td><td><i class="fa-xmark">:xmark:</i></td></tr><tr><td>管理成员和群组对已分配的共享文件夹的​​访问权限</td><td><i class="fa-xmark">:xmark:</i></td><td><i class="fa-xmark">:xmark:</i></td><td><i class="fa-xmark">:xmark:</i></td><td><i class="fa-xmark">:xmark:</i></td></tr><tr><td>使用<a href="../../../privileged-controls/access-rules.md">访问规则</a>批准、拒绝或撤销对指定共享文件夹中项目的访问请求</td><td><i class="fa-xmark">:xmark:</i></td><td><i class="fa-xmark">:xmark:</i></td><td><i class="fa-xmark">:xmark:</i></td><td><i class="fa-xmark">:xmark:</i></td></tr><tr><td>将一个共享文件夹嵌套在另一个共享文件夹下</td><td><i class="fa-xmark">:xmark:</i></td><td><i class="fa-xmark">:xmark:</i></td><td><i class="fa-xmark">:xmark:</i></td><td><i class="fa-xmark">:xmark:</i></td></tr><tr><td>从已分配的共享文件夹导出数据</td><td><i class="fa-xmark">:xmark:</i></td><td><i class="fa-xmark">:xmark:</i></td><td><i class="fa-xmark">:xmark:</i></td><td><i class="fa-xmark">:xmark:</i></td></tr></tbody></table>

{% hint style="info" %}
以下[成员角色](../../manage-members/member-roles.md)即使没有**管理**权限，也可以[导出共享密码库数据](../export-organization-items/export-shared-vaults.md)：

* 所有者
* 管理员
* 具有**访问导入/导出**权限的自定义角色
{% endhint %}

{% hint style="warning" %}
**隐藏密码权限**：用户仍然可以通过自动填充来使用密码。虽然隐藏密码可以防止简单的复制和粘贴，但并不能完全阻止用户访问这些信息。请像对待任何共享凭据一样对待隐藏密码。
{% endhint %}

## 下一步 <a href="#next-steps" id="next-steps"></a>

* [了解共享文件夹的基本工作原理](about-shared-folder.md)。
* [通过新的共享文件夹与成员共享项目](../../../password-manager/organization-members/sharing.md)。
* [为群组和成员分配对新的共享文件夹的访问权限](assign-users-to-shared-folder.md)。
* [配置您的群组和成员对共享文件夹的权限](shared-folder-permissions.md)。
* [配置组织的共享文件夹设置](shared-folder-settings.md)。
