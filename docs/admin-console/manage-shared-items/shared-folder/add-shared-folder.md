# 添加共享文件夹

{% hint style="success" %}
对应的[官方文档地址](https://bitwarden.com/help/add-shared-folders/)
{% endhint %}

从 Password Manager 网页 App 或 Admin Console 创建共享文件夹。您是否可以创建共享文件夹取决于您的角色以及组织的[共享文件夹设置](shared-folder-settings.md)。

要创建共享文件夹：

1、登录到 Bitwarden 网页 App，选择 <i class="fa-plus">:plus:</i>**添加**按钮，然后从下拉菜单选择**共享文件夹**：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/3rq5lVSQlvNT9gu2M2bCbk/259ead107d2318e22cb2d767d0683200/2026-10-05_15-37-37.png?w=1290&#x26;fm=avif" alt=""><figcaption><p>添加共享文件夹</p></figcaption></figure></div>

2、在**新增共享文件夹**面板中：

* 为您的共享文件夹指定一个**名称**。
* 选择它应属于的**组织**。
* （可选）选择一个共享文件夹来嵌套该共享文件夹。共享文件夹可以被嵌套，以逻辑地组织它们，仅用于显示目的。

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/4WE9iu5h5WwMh2hTbMV0Q6/884f63f971dfff07c1a46d092041e6af/2026-10-05_15-27-35.png?w=1291&#x26;fm=avif" alt=""><figcaption><p>嵌套共享文件夹</p></figcaption></figure></div>

3、在**编辑访问权限**选项卡中，[为现有的成员或群组分配访问权限](assign-users-to-shared-folder.md)。对于每个选择，分配适当的[权限](shared-folder-permissions.md)级别。作为共享文件夹的创建者，您将拥有**可以管理**权限。

4、选择**保存**以完成共享文件夹的创建。

{% hint style="success" icon="lightbulb" %}
**外部 ID** (External Id) 字段只有在使用 [Directory Connector](../../manage-members/directory-connector/about-directory-connector.md) 时才相关，使用 [SCIM](../../manage-members/scim/about-scim.md)、Directory Connector 或 API 进行配置时，该字段将在对话框中显示。
{% endhint %}

创建后，您可以通过菜单栏中选择**共享文件夹**，然后选择要编辑的共享文件夹，来编辑、更改访问权限或删除某个共享文件夹：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/3CBN5Em0nHhMdzbzPWoLJe/2e38525dffec235853b4a10fddfc1c8b/Edit_a_shared_folder.png?w=1400&#x26;fm=avif" alt=""><figcaption><p>删除共享文件夹</p></figcaption></figure></div>

删除共享文件夹**不会删除其中包含的任何密码库项目**。但共享文件夹本身将被永久删除。

## 下一步 <a href="#next-steps" id="next-steps"></a>

* [了解共享文件夹的基本工作原理](about-shared-folder.md)。
* [通过新的共享文件夹与成员共享项目](../../../password-manager/organization-members/sharing.md)。
* [为群组和成员分配对新的共享文件夹的访问权限](assign-users-to-shared-folder.md)。
* [配置您的群组和成员对共享文件夹的权限](shared-folder-permissions.md)。
* [配置组织的共享文件夹设置](shared-folder-settings.md)。
