# 关于 Privileged Controls

{% hint style="success" %}
对应的[官方文档地址](https://bitwarden.com/help/about-privileged-controls/)
{% endhint %}

Privileged Controls 可保护您最敏感的共享凭据，例如数据库密码和管理员账户。访问规则控制成员何时以及使用每个凭据的时长，只有在成员满足规则要求并开始访问后才会释放它。为了进一步增强安全性，某些密码还可以被自动轮换，使其在不再需要时失效。Privileged Controls 包含三个主要组件：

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

3、使用 <i class="fa-ellipsis-vertical">:ellipsis-vertical:</i> **选项图标**选择用户的**成员角色**。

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

密码轮换会更改凭据的密码，并将新密码保存到其对应的密码库项目中，从而使旧密码失效。轮换可以按计划进行，也可以在成员访问结束时进行，或者按需进行。通过自动轮换，Access Connector 会在账户所在的系统上更改密码。通过[手动轮换](password-rotation/password-rotation.md#automatic-versus-manual-rotation)，Bitwarden 会在需要更改密码时通知成员。

拥有**管理轮换**权限的所有者、管理员和自定义角色成员可以设置密码轮换。具体细节取决于目标系统，但设置自动密码轮换遵循相同的基本流程：

1. 设置 Bitwarden [访问连接器](password-rotation/access-connector-setup.md)。
2. 准备目标系统，例如在 [Microsoft Entra ID](password-rotation/rotate-entra-id-passwords.md) 中注册 App 或编写[自定义脚本](password-rotation/rotate-passwords-with-a-custom-script.md)。
3. 在 Admin Console 中创建[目标系统](password-rotation/password-rotation.md#create-a-target-system)。
4. [授予访问连接器对目标系统的访问权限](password-rotation/password-rotation.md#give-access-connector-access)。
5. 为要轮换的账户[添加托管凭据](password-rotation/password-rotation.md#add-managed-credentials)。<br>

## 工作原理 <a href="#how-it-works" id="how-it-works"></a>

{% hint style="info" %}
以下信息涉及[哈希、密钥派生和加密](../security/bitwarden-security-whitepaper.md#user-account-architecture)等章节中讨论的加密密钥名称和过程。建议先阅读这些章节的详细内容。
{% endhint %}

访问规则和密码轮换都能确保 Bitwarden 的零知识加密安全。Bitwarden 服务器决定何时释放加密凭据，成员的设备会在本地解密这些凭据，以及轮换在您自己的访问连接器主机上进行。

### 访问规则 <a href="#access-rules" id="access-rules"></a>

共享文件夹的成员已经拥有解密文件夹内项目所需的**组织对称密钥**。Privileged Controls 不会增加额外的加密层。相反，Bitwarden 服务器会保留特权项目的加密凭据字段，直到成员拥有有效的访问会话为止：

1. 组织所有者或管理员为共享文件夹创建访问规则，使其中的项目具有特权。
2. 当成员的密码库同步时，Bitwarden 服务器只会发送每个特权项目的部分版本，其中包含加密后的名称（对于登录项目），以及加密后的网站 URI。成员的客户端会使用项目的**项目密钥** （如果项目没有密钥，则使用**组织对称密钥**） 在本地解密这些字段，就像解密任何共享项目一样。加密后的密码、验证码和其他凭据字段会被隐藏。
3. 成员提交访问请求。根据访问规则，请求将自动批准或发送给审批人，并且可能仅接受来自特定 IP 地址的请求。
4. 具有共享文件夹管理权限的审批人批准或拒绝该请求。
5. 当成员发起访问时，Bitwarden 服务器会启动一个访问会话，并将完整的加密项目释放给成员的客户端，客户端会在本地以相同的方式对其进行解密。如果没有活动的会话，则无法编辑项目。
6. 当访问会话过期、结束或被撤销时，Bitwarden 服务器会再次保留凭据字段。如果托管凭据设置为在访问结束时轮换，则访问连接器会轮换其密码。

### 密码轮换 <a href="#password-rotation" id="password-rotation"></a>

密码轮换使用访问连接器，它会在您自己的主机上解密和更新密码库项目，这样 Bitwarden 就永远看不到新密码。访问连接器只能访问它正在轮换的单个项目，并且仅在轮换运行时才能访问：

1. 组织所有者或管理员注册一个访问连接器。其访问令牌包含一个用于向 Bitwarden 服务器进行身份验证的 **API 密钥**和一个唯一的加密密钥。
2. 当所有者或管理员创建目标系统或托管凭据时，其客户端会使用内容密钥加密其设置，例如集成类型、密码策略和账户 ID。内容密钥使用**组织对称密钥**进行加密，两者都存储在 Bitwarden 服务器上。
3. 访问连接器使用其 **API 密钥**进行身份验证，Bitwarden 服务器会返回一个包含**组织对称密钥**的加密有效负载。访问连接器使用其令牌的唯一加密密钥在本地解密该有效负载。每个访问令牌会在 15 分钟后过期，因此已禁用或已删除的访问连接器将无法继续工作。
4. 当需要进行密码轮换时，访问连接器会解密目标系统和托管凭据设置并验证它们。然后，它会根据密码策略生成新的密码，使用仅存储在访问连接器主机上的凭据重置目标系统上的密码，并确认新密码有效。
5. 访问连接器认领了轮换任务后，Bitwarden 服务器就会释放该任务对应的加密的密码库项目，且仅在任务运行时才会释放。访问连接器无法获取任何其他项目，包括其他目标系统上的项目、无需轮换的项目以及非特权项目。它会使用**项目密钥**（如果项目没有密钥，则使用**组织对称密钥**） 解密项目、设置新密码，以及将旧密码记录到项目的密码历史记录中。然后，它使用相同的密钥重新加密项目并将其发送回 Bitwarden 服务器，服务器会确认项目密钥未发生更改。
