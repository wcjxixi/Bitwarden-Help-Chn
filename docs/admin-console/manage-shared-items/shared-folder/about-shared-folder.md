# 关于共享文件夹

{% hint style="success" %}
对应的[官方文档地址](https://bitwarden.com/help/about-shared-folders/)
{% endhint %}

共享文件夹将多个密码库项目分组在一起，实现安全且可扩展的共享。通过对共享文件夹（以及其中包含的密码库项目）[分配访问权限](assign-users-to-shared-folder.md)，您可以安全地凭据访问权限提供给多位用户。例如，您可以将 Hubspot、Salesforce 和其他类似凭据添加到 **Sales Tools** 共享文件夹中，并将访问权限单独或[分组](../../manage-members/groups.md)分配给您的销售团队成员。

每个共享文件夹都设置了特定的权限，用于决定谁可以对共享文件夹及其内容执行哪些操作。这些权限与成员角色不同，两者协同工作以保护您的数据。例如，您可以授予大多数销售团队成员**可以查看**权限，而仅授予团队负责人**可以管理**权限。您还可以对共享文件夹应用 [Privileged Controls 访问规则](../../../privileged-controls/access-rules.md)，这样成员必须先请求访问权限才能使用其中的项目。

关于共享文件夹，还有几点需要注意：

* 被授予共享文件夹访问权限的成员或群组，根据其权限，可以查看、编辑或管理该共享文件夹中的所有项目。如果共享文件夹设置了[访问规则](../../../privileged-controls/access-rules.md)，成员必须对每个项目先请求并发起访问，才能使用其凭据。
* 共享文件夹中的项目属于创建该共享文件夹的实体，无论是家庭版共享密码库还是企业版组织。
* 与用户的个人文件夹不同，共享文件夹对于拥有其访问权限的所有用户来说，外观相同且包含相同的凭据。
* 共享文件夹还有几个[可以全局应用的设置](shared-folder-settings.md)， 以进一步对共享凭据自定义访问权限。

成员可以从任何项目列表中查看他们拥有访问权限的共享文件夹以及[其中包含的项目](../../../password-manager/organization-members/sharing.md)：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/3uvlVv4JZdBPVkC6yQtmlB/cf896807fbeb1c4c963000e90b4ebe8a/2026-10-05_15-20-04.png?w=1400&#x26;fm=avif" alt=""><figcaption><p>查看共享文件夹内容</p></figcaption></figure></div>

## 嵌套共享文件夹 <a href="#nesting-shared-folders" id="nesting-shared-folders"></a>

创建共享文件夹时，您可以将其嵌套在另一个现有的共享文件夹中。这只会改变查看和筛选共享文件夹时的显示方式。共享文件夹不会继承其「父」共享文件夹的项目、访问权限或权限。

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/4WE9iu5h5WwMh2hTbMV0Q6/884f63f971dfff07c1a46d092041e6af/2026-10-05_15-27-35.png?w=1291&#x26;fm=avif" alt=""><figcaption><p>嵌套共享文件夹</p></figcaption></figure></div>

## 固定共享文件夹 <a href="#pinning-shared-folders" id="pinning-shared-folders"></a>

拥有共享文件夹访问权限的任何人都可以将其固定到导航栏，以便在网页 App 中快速访问。要固定共享文件夹，请打开**共享文件夹**视图，然后使用选项菜单选择**固定到侧边栏**。

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/5XvympMo4Q5uBnhq4e8vIl/9eba8255924f127093f1f71d8823abd3/2026-11-16_15-51-40.png?w=1400&#x26;fm=avif" alt=""><figcaption><p>固定共享文件夹</p></figcaption></figure></div>

## 下一步 <a href="#next-steps" id="next-steps"></a>

* [创建共享文件夹](add-shared-folder.md)以添加共享项目到其中。
* 通过新的共享文件夹[与组织成员共享项目](../../../password-manager/organization-members/sharing.md)。
* 为新共享文件夹[分配群组和成员访问权限](assign-users-to-shared-folder.md)。
* 为共享文件夹[配置群组和成员权限](shared-folder-permissions.md)。
* 为组织[配置共享文件夹设置](shared-folder-settings.md)。
