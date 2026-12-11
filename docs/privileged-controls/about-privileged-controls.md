# =关于 Privileged Controls

{% hint style="success" %}
对应的[官方文档地址](https://bitwarden.com/help/about-privileged-controls/)
{% endhint %}

Privileged Controls 可保护您最敏感的共享凭据，例如数据库密码和管理员账户。访问规则控制成员何时以及使用每个凭证的时长，只有在成员满足规则要求并开始访问后才会释放它。为了进一步增强安全性，某些密码还可以被自动轮换，使其在不再需要时失效。Privileged Controls 包含三个主要组件：

* [访问规则](access-rules.md)：对共享文件夹应用特权访问，因此成员必须先请求对项目的访问权限才能查看其凭据。您还可以要求批准、将请求限制在特定 IP 地址，或一次只允许一位成员访问。
* [密码轮换](password-rotation/password-rotation.md)：在目标系统和您的密码库中自动轮换凭据密码，例如在成员访问权限结束后、按设定的计划任务或按需轮换。
* [审计日志](privileged-controls-audit-log.md)：查看何时以及由谁请求、批准和使用凭据，以及密码何时被轮换。

{% hint style="info" %}
Privileged Controls 是对共享文件夹权限的补充。[共享文件夹权限](../admin-console/manage-shared-items/shared-folder/shared-folder-permissions.md)决定谁可以看到某个项目，而 Privileged Controls 决定他&#x4EEC;_&#x4F55;时以及可以访问多长时间_。

Privileged Controls 也不同于[隐藏的自定义字段](../password-manager/your-vault/vault-items/custom-fields.md)，后者会隐藏值，但仍然允许成员自动填充这些值。
{% endhint %}

## 谁可以使用 Privileged Controls <a href="#who-can-use-privileged-controls" id="who-can-use-privileged-controls"></a>

Privileged Controls 包含在企业版方案中，并按用户计费。要将 Privileged Controls 添加到您的组织，[请联系 Bitwarden 销售团队](https://bitwarden.com/contact-sales/)。

组织[所有者和管理员](../admin-console/manage-members/member-roles.md#default-roles)管理 Privileged Controls 设置：[授予成员对 Privileged Controls 的访问权限](about-privileged-controls.md#assign-members-a-privileged-controls-license)、配置访问规则以及设置密码轮换。拥有[自定义角色](../admin-console/manage-members/member-roles.md#custom-roles)的成员如果拥有**管理访问规则**权限，也可以配置访问规则；如果拥有**管理轮换**权限，也可以设置密码轮换。

访问规则设置完成后，任何拥有 Privileged Controls 许可证的用户（包括所有者和管理员）都可以通过以下一种或两种方式使用这些规则：

* 拥有特权共享文件夹访问权限的**成员**可以查看其中的项目，并请求对项目凭据的访问权限。
* 拥有共享文件夹[管理权限](../admin-console/manage-shared-items/shared-folder/shared-folder-permissions.md)的**审批人**可以批准或拒绝访问请求。

{% hint style="info" %}
[批准访问请求](grant-privileged-access.md)与[创建访问规则](access-rules.md#create-an-access-rule)是两回事。拥有**管理访问规则**权限的所有者、管理员和自定义角色成员，还需要拥有共享文件夹的**管理**权限才能批准其请求。任何人，包括所有者和管理员，都无法批准自己的请求。
{% endhint %}

### 为成员分配 Privileged Controls 许可证 <a href="#assign-members-a-privileged-controls-license" id="assign-members-a-privileged-controls-license"></a>

将 Privileged Controls 添加到企业版组织后，您需要授予成员对 Privileged Controls 的访问权限。请按照以下步骤操作，以便任何成员都能获得请求或批准访问请求的权限：

1、登录 Bitwarden 网页 App，然后使用产品切换器打开 Admin Console：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/2uxBDdQa6lu0IgIEfcwMPP/44c91811c096d159ede1222f550f4076/2026-10-05_10-53-05.png?w=1291&#x26;fm=avif" alt=""><figcaption><p>产品间切换</p></figcaption></figure></div>

2、选择**成员**。

3、使用 **选项图标**选择用户的**成员角色**。

4、勾选**此用户可以访问 Privileged Controls**：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/3BdZNxIz8vZe6TMfOJJRsG/a3fce494d6415b1a798a6540d85f08b3/Add_member_to_Privileged_Controls_.png?w=1400&#x26;fm=avif" alt=""><figcaption><p>将成员添加到 Privileged Controls</p></figcaption></figure></div>

5、选择**保存**。

如果您需要从成员中移除 Privileged Controls 许可证，请按照前面的步骤取消勾选**此用户可以访问 Privileged Controls**。

## 设置访问规则 <a href="#set-up-access-rules" id="set-up-access-rules"></a>

{% hint style="warning" %}
访问规则生效后，成员必须满足规则要求才能完全访问共享文件夹中的任何项目。如果未持有 Privileged Controls 许可证的成员尝试打开某个项目，将会看到一条错误信息，提示他们向管理员申请 [Privileged Controls 许可证](about-privileged-controls.md#assign-members-a-privileged-controls-license)。为避免出现中断，请确保共享文件夹的成员在创建访问规则之前拥有许可证。
{% endhint %}

访问规则设置成员必须满足条件才能使用共享文件夹中的项目。根据规则的不同，访问权限可以限时自动授予、提交给审批人，或者仅接受来自已批准 IP 地址的访问，自定义规则也可以组合这些设置。您可以将一条访问规则应用于多个共享文件夹，从而使相关的凭据遵循相同的要求。

要使用访问规则保护凭据，并给予成员对其进行有限的访问权限：

1. 拥有**管理访问规则**权限的所有者、管理员或自定义角色成员可以[创建访问规则](access-rules.md#create-an-access-rule)并将其应用于一个或多个共享文件夹。这些共享文件夹中的每个项目都将成为特权项目。
2. 当需要时，成员可以对共享文件夹中的特权项目[请求访问权限](request-privileged-access.md)。
3. 根据访问规则的设置，请求将自动批准或由审批人[批准](grant-privileged-access.md)。
4. 获得批准后，该成员即可[发起访问](request-privileged-access.md#id-3-start-access)以显示凭据并在允许的时间内使用该凭据。
5. 成员的[访问权限终止时间](request-privileged-access.md#end-access)取决于访问规则的配置。这可能是在特定时间终止，也可能是成员选择结束访问时终止，或者审批人撤销时终止。

## 设置密码轮换 <a href="#set-up-password-rotation" id="set-up-password-rotation"></a>

## 工作原理 <a href="#how-it-works" id="how-it-works"></a>

### 访问规则 <a href="#access-rules" id="access-rules"></a>

### 密码轮换 <a href="#password-rotation" id="password-rotation"></a>
