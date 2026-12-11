# 共享文件夹设置

{% hint style="success" %}
对应的[官方文档地址](https://bitwarden.com/help/shared-folder-settings/)
{% endhint %}

[共享文件夹](about-shared-folder.md)设置是一组组织范围的规则，它直接与[成员角色](../../manage-members/member-roles.md)和[共享文件夹权限](shared-folder-permissions.md)交互，以允许或限制特定用户群体执行某些操作。这些设置只能由组织所有者在 Admin Console 的**设置** → **组织信息**视图中进行设置。

{% hint style="info" %}
这些成员权限共同决定了访问权限：

* [成员角色](../../manage-members/member-roles.md)定义谁以执行组织级别的操作。
* [共享文件夹设置](shared-folder-settings.md)指定哪些成员角色可以**在整个组织中**创建、管理或删除共享文件夹。
* [共享文件夹权限](shared-folder-permissions.md)控制特定用户或群组可以**在单个共享文件夹中**执行哪些操作。
{% endhint %}

## 可用的设置 <a href="#available-settings" id="available-settings"></a>

### 允许所有者和管理员从 Admin Console 管理所有共享文件夹和项目 <a href="#allow-owners-and-admins-to-manage-all-shared-folders-and-items-from-the-admin-console" id="allow-owners-and-admins-to-manage-all-shared-folders-and-items-from-the-admin-console"></a>

此选项与[所有者和管理员成员角色](../../manage-members/member-roles.md)交互，以确定该用户群体是否具有对组织中所有共享文件夹（以及所有项目）的自动访问权限。

<table data-header-hidden><thead><tr><th width="79.5999755859375"></th><th></th></tr></thead><tbody><tr><td><strong>打开</strong></td><td><p>打开后，所有者和管理员将获得等同于<a href="shared-folder-permissions.md">管理权限</a>，适用于您组织中的所有共享文件夹。</p><p><br>在功能上，这意味着所有者和管理员可以更改或移除任何共享文件夹、更改或移除任何共享文件夹中的项目、更改或删除分配给任何共享文件夹的群组和成员，以及更改分配给任何群组或成员的共享文件夹权限。<br><br>如果您的组织使用<a href="../../oversight-visibility/enterprise-policies.md#centralize-organization-ownership">集中化组织所有权</a>策略，则这不包括对活动用户的「<a href="../../../password-manager/organization-members/my-items.md">我的项目</a>」的访问权限。</p></td></tr><tr><td><strong>关闭</strong></td><td><p>关闭后，只有被特别分配了<a href="shared-folder-permissions.md">管理集合</a>权限的成员才能以上述方式管理共享文件夹。所有者和管理员只能访问直接分配了权限的共享文件夹。这不会阻止所有者和管理员导出所有组织拥有的数据。但不包括组织成员各自的「<a href="../../../password-manager/organization-members/my-items.md">我的项目</a>」位置。</p><p></p><p>为防止出现孤立的共享文件夹，对于没有成员对其具有<a href="shared-folder-permissions.md">管理权限</a>的任何共享文件夹，共享文件夹视图中将显示一个<strong>添加访问权限</strong>徽标。所有者和管理员将<strong>临时</strong>获得对这些共享文件夹的访问权限，直到他们为该共享文件夹分配一名具有该权限的成员。</p></td></tr></tbody></table>

{% hint style="success" icon="lightbulb" %}
例如，如果您的 IT 团队需要访问与您的组织关联的所有密码库项目以进行定期审计，则开启此选项就适合您。
{% endhint %}

### 限制为仅所有者和管理员可以创建共享文件夹 <a href="#restrict-shared-folder-creation-to-owners-and-admins" id="restrict-shared-folder-creation-to-owners-and-admins"></a>

此选项与[所有者和管理员成员角色](../../manage-members/member-roles.md)交互，以确定是否**仅有**该用户群体具有创建共享文件夹的权限。

<table data-header-hidden><thead><tr><th width="79.5999755859375"></th><th></th></tr></thead><tbody><tr><td><strong>打开</strong></td><td>打开后，只有所有者和管理员可以创建共享文件夹。这些用户群体将代表您的用户创建您的组织共享文件夹结构，但在创建后，他们可以分配个人用户来管理这些共享文件夹中的项目和人员。</td></tr><tr><td><strong>关闭</strong></td><td>关闭后，任何角色的成员都可以为自己和团队创建共享文件夹。创建共享文件夹的成员将自动获得对该共享文件夹的<a href="shared-folder-permissions.md">管理</a>权限。</td></tr></tbody></table>

{% hint style="success" icon="lightbulb" %}
此选项即使**打开，**&#x4EFB;何用户仍然可以被授予共享文件夹的[管理](shared-folder-permissions.md)权限，以便他们可以管理其创建后的成员和内容。
{% endhint %}

### 限制为仅所有者和管理员可以删除共享文件夹 <a href="#restrict-shared-folder-deletion-to-owners-and-admins" id="restrict-shared-folder-deletion-to-owners-and-admins"></a>

此选项与[所有者和管理员成员角色](../../manage-members/member-roles.md)交互，以确定是否**仅有**该用户群体具有删除共享文件夹的权限。开启后，此选项还对[管理](shared-folder-permissions.md)权限产生后续影响。

<table data-header-hidden><thead><tr><th width="79.5999755859375"></th><th></th></tr></thead><tbody><tr><td><strong>打开</strong></td><td><p>打开后，仅所有者、管理员以及具有<strong>删除任意共享文件夹</strong>权限的自定义角色成员可以删除<strong>集合</strong>。</p><p></p><p>从功能上讲，此选项取代了具有<a href="shared-folder-permissions.md">管理</a>权限成员原本被授予的删除共享文件夹的能力。</p></td></tr><tr><td><strong>关闭</strong></td><td>关闭后，对要删除的集合具有<a href="shared-folder-permissions.md">管理集</a>限的任何角色的成员都可以删除共享文件夹。</td></tr></tbody></table>

### 限制为仅具有管理权限的成员可以删除项目 <a href="#restrict-item-deletion-to-members-with-the-manage-permissions" id="restrict-item-deletion-to-members-with-the-manage-permissions"></a>

此选项与[管理权限](shared-folder-permissions.md)交互，以确定是否**仅有**该用户群体具有删除项目的权限。关闭后，此选项对[可以编辑项目](shared-folder-permissions.md)权限产生后续影响。

<table data-header-hidden><thead><tr><th width="79.5999755859375"></th><th></th></tr></thead><tbody><tr><td><strong>打开</strong></td><td>打开后，只有具有<a href="shared-folder-permissions.md">管理</a>权限的用户才能删除共享文件夹项目。</td></tr><tr><td><strong>关闭</strong></td><td>关闭后，具有<a href="shared-folder-permissions.md">可以编辑和可以编辑，隐藏密码</a>权限的用户也可以删除共享文件夹项目。</td></tr></tbody></table>
