# 将用户分配到共享文件夹

{% hint style="success" %}
对应的[官方文档地址](https://bitwarden.com/help/assign-users-to-shared-folders/)
{% endhint %}

[创建共享文件夹](about-shared-folder.md)时，您可以分配现有[群组](../../manage-members/groups.md)或成员的访问权限。您可以随时通过 Password Manager 网页 App 修改共享文件夹的访问权限：

1、在网页 App 中，打开共享文件夹然后选择 <i class="fa-ellipsis-vertical">:ellipsis-vertical:</i> **选项菜单**以查看您的选项：

<div align="center" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/3CBN5Em0nHhMdzbzPWoLJe/2e38525dffec235853b4a10fddfc1c8b/Edit_a_shared_folder.png?w=1400&#x26;fm=avif" alt="管理集合"><figcaption><p>编辑共享文件夹</p></figcaption></figure></div>

2、选择**编辑访问权限**。

3、在**编辑访问权限**视图中，您可以：

* 授与其他[群组](../../manage-members/groups.md)或成员访问权限，包括他们拥有的[权限级别](shared-folder-permissions.md)。
* 更改已可以访问共享文件夹的[群组](../../manage-members/groups.md)或成员的[权限级别](shared-folder-permissions.md)。

4、选择**保存**。

{% hint style="success" icon="lightbulb" %}
**批量管理**：具有 Admin Console 访问权限的用户可以通过**共享文件夹**视图中的 <i class="fa-ellipsis-vertical">:ellipsis-vertical:</i> 菜单选项批量管理共享文件夹的访问权限：

<img src="https://bitwarden.com/assets/42edJRnvap8xiBpURskIVI/60898d676f58ef904d6d1299d81cf4a6/2026-10-05_16-01-17.png?w=1290&#x26;fm=avif" alt="批量管理共享文件夹" data-size="original">
{% endhint %}

{% hint style="warning" %}
如果共享文件夹设置了 [Privileged Controls 访问规则](../../../privileged-controls/access-rules.md)，请确保您分配的每位成员都拥有 [Privileged Controls 许可证](../../../privileged-controls/about-privileged-controls.md#assign-members-a-privileged-controls-license)。否则，他们将无法请求对文件夹内项目的访问权限。您授予其**管理**权限的成员也将成为共享文件夹访问请求的[审批人](../../../privileged-controls/grant-privileged-access.md)。
{% endhint %}

## 对非管理的共享文件夹分配访问权限 <a href="#assign-access-to-unmanaged-shared-folders" id="assign-access-to-unmanaged-shared-folders"></a>

{% hint style="info" %}
以下仅适用于[允许所有者和管理员从 Admin Console 管理所有共享文件夹和项目](shared-folder-settings.md#allow-owners-and-admins-to-manage-all-shared-folders-and-items-from-the-admin-console)设置处于**关闭**状态时。如果您的组织中此设置为**开启**状态：

* 拥有**编辑任意共享文件夹**权限的[所有者、管理员以及自定义角色成员](../../manage-members/member-roles.md)，可以随时（而非暂时）从**共享文件夹**视图修改共享文件夹的访问权限。
* 下面描述的**添加访问权限**徽标和选项卡将不会出现。
{% endhint %}

共享文件夹应始终至少分配一位具有**管理**[权限](shared-folder-permissions.md)的成员。否则在某些情况下，例如当拥有管理权限的成员离开您的组织时，共享文件夹可能会缺少具有该权限级别的成员。对于访问规则需要批准的共享文件夹，这也意味着任何人都无法批准其访问请求。

当发生这种情况时，拥有**编辑任意共享文件夹**权限的[所有者、管理员以及自定义角色成员](../../manage-members/member-roles.md)，可以通过**共享文件夹**视图的**添加访问权限**选项卡暂时获得这些共享文件夹的管理能力：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/1Nqn29nNIkKtb5HfWkfcWK/5838b604ed055a077bc2199c869b477a/2026-10-13_16-26-03.png?w=1216&#x26;fm=avif" alt=""><figcaption><p>为未管理的共享文件夹添加访问权限</p></figcaption></figure></div>

按照本文前面描述的步骤，所有者、管理员以及允许的自定义角色成员应为新成员分配**管理**[权限](shared-folder-permissions.md)。完成后，分配者将失去对该共享文件夹的管理能力，并且**添加访问权限**标签将被移除。

## 下一步 <a href="#next-steps" id="next-steps"></a>

* [了解共享文件夹的基本工作原理](about-shared-folder.md)。
* [通过新的共享文件夹与成员共享项目](../../../password-manager/organization-members/sharing.md)。
* [为群组和成员分配对新的共享文件夹的访问权限](assign-users-to-shared-folder.md)。
* [配置您的群组和成员对共享文件夹的权限](shared-folder-permissions.md)。
* [配置组织的共享文件夹设置](shared-folder-settings.md)。
