# 访问规则

{% hint style="success" %}
对应的[官方文档地址](https://bitwarden.com/help/access-rules/)
{% endhint %}

访问规则定义了成员如何获取受 [Privileged Controls](about-privileged-controls.md) 保护的特权凭据。每条规则适用于一个或多个共享文件夹，并控制共享文件夹中的每个项目。成员可以看到某个项目是否存在，但只有在他们请求访问权限、请求获得批准并[发起访问](request-privileged-access.md#id-3-start-access)后，才能使用其凭据。使用访问规则可以设置访问权限的有效期、请求是否需要批准以及请求必须满足的条件。

## 要求 <a href="#requirements" id="requirements"></a>

要创建或管理访问规则，您需要：

* 一个拥有企业版方案和 Privileged Controls 的组织。如果您的组织尚未拥有此功能， 请[联系 Bitwarden 销售团队](https://bitwarden.com/contact-sales/)。
* 所有者或管理员角色，或者具有**管理访问规则**权限的[自定义角色](../admin-console/manage-members/member-roles.md#custom-roles)。
* 一个已存在且已分配成员的[共享文件夹](../admin-console/manage-shared-items/shared-folder/about-shared-folder.md)。

## 创建访问规则 <a href="#create-an-access-rule" id="create-an-access-rule"></a>

创建访问规则：

1、登录 Bitwarden 网页 App，然后使用产品切换器打开 Admin Console：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/2uxBDdQa6lu0IgIEfcwMPP/44c91811c096d159ede1222f550f4076/2026-10-05_10-53-05.png?w=1291&#x26;fm=avif" alt=""><figcaption><p>产品间切换</p></figcaption></figure></div>

2、转到 <i class="fa-lock-a">:lock-a:</i> **Privileged Controls** → **访问规则**。

3、选择 <i class="fa-plus">:plus:</i>**创建访问规则**。

4、从下拉菜单中，选择带有预填充设置的模板或自定义规则：

* <i class="fa-lock-a">:lock-a:</i> **自定义**：组合设置以满足您组织的需求。
* <i class="fa-clock">:clock:</i> **即时批准**：自动批准每个请求，以便成员可以立即开始访问。
* <i class="fa-circle-check">:circle-check:</i> **需要批准**：将每个请求发送给审批人进行审核，然后授予访问权限。
* <i class="fa-wifi">:wifi:</i> **IP 限制**：将请求限制为已批准的 IP 地址。

5、完成或编辑显示的字段，完成后选择**保存**。如果您选择了模板，以下部分设置将已预先配置：

| 字段                    | 描述                                                                                                                           |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| 名称（**必填**）            | 显示在 Admin Console 的 **Privileged Controls** → **访问规则**页面上的名称。规则名称在组织内必须是唯一的。                                                 |
| 描述                    | 该规则的摘要，仅在 Admin Console 的 **Privileged Controls** → **访问规则**页面上查看访问规则时可见。                                                    |
| 选择共享文件夹（**必填**）       | 选择规则涵盖的共享文件夹。                                                                                                                |
| 有效（**必填**）            | 选中**有效**可在保存后强制执行规则。如果未选中，则状态为失效，规则将不会生效。                                                                                    |
| 默认持续时间（**必填**）        | 成员请求访问权限时，预先填入的持续时间，默认值为 **1 小时**。成员可以在规则允许的范围内选择其他持续时间。                                                                     |
| 最长持续时间                | 单次访问的最长持续时间，从成员发起访问之时起算。选择**无上限**则不设置任何限制。                                                                                   |
| 允许访问权限延期              | 如果选中此项，成员无需再次批准即可[延长一次其有效访问权限](request-privileged-access.md#extend-access)，只要总时长不超过**最大持续时间**即可。                             |
| 需要批准                  | 选中**需要批准**，即可将请求发送给[审批人进行审核](grant-privileged-access.md)，审核通过后成员才能访问该项目。如果未选中，则请求将自动获得批准。                                    |
| 限制 IP 地址              | 如果选中，请以 CIDR 表示法输入每个允许的 IP 地址或范围。要输入多个，请选择 <i class="fa-plus">:plus:</i>**添加 CIDR 范围**。                                      |
| 同一时间只能有 1 位用户拥有有效访问权限 | 如果选中，则允许多人同时拥有已获批准的请求。但是，同一时间只能有一人[发起或拥有访问权限](request-privileged-access.md#id-3-start-access)。其他已获批准的人员只有在当前访问结束或被撤销后才能发起访问。 |

{% hint style="info" %}
共享文件夹只能有一条访问规则。如果共享文件夹已有规则，请先删除旧规则，然后再创建新规则。
{% endhint %}

规则现在将显示在**访问规则**页面上。启用该规则后，[成员可以看到](access-rules.md)共享文件夹中的哪些项目，取决于具体的 Bitwarden App。

## 管理访问规则 <a href="#manage-access-rules" id="manage-access-rules"></a>

规则创建完成后，打开 **Admin Console**，然后转到 **Privileged Controls** → **访问规则**：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/3kchPrZXckGtWH3d6dxymm/11ea5b9bde7f59b8cd21b6d17cda0d2b/Access_rules_in_Admin_Console.jpg?w=1400&#x26;fm=avif" alt=""><figcaption><p>Admin Console 中的访问规则</p></figcaption></figure></div>

选择 <i class="fa-ellipsis">:ellipsis:</i>**选项**图标以：

* <i class="fa-pen">:pen:</i> **编辑**：更改此规则的设置，然后选择**保存**。更改仅对新请求生效。已批准的请求（包括已激活的访问权限）将保留批准时的设置。
* <i class="fa-copy">:copy:</i> **创建副本**：创建一条与现有规则设置相同的新访问规则。由于每个共享文件夹只能被一条规则覆盖，因此副本不会包含共享文件夹，请在激活规则之前选择共享文件夹。
* <i class="fa-circle-minus">:circle-minus:</i> **停用规则**：停止将此规则应用到新的请求，但保留其配置。要重新应用该规则，请选择**激活规则**。
* <i class="fa-trash-can">:trash-can:</i> **删除**：永久移除此规则。共享文件夹及其项目仍然存在，但其项目不再享有特权。任何拥有该共享文件夹访问权限的用户均可访问其中的项目。

要一次更改多条规则，请选中它们的复选框，然后使用出现的工具栏中的操作。

## 多个共享文件夹中的项目 <a href="#items-in-multiple-shared-folders" id="items-in-multiple-shared-folders"></a>

每个共享文件夹只能有一条访问规则。但是，同一个项目可以存在于多个共享文件夹中，每个文件夹可以有不同的访问规则，或者根本没有访问规则。在这种情况下，Bitwarden 会按顺序检查以下条件，第一个满足的条件决定成员如何获得该项目的访问权限：

1. **没有有效访问规则的共享文件夹**：即使项目所属的其他共享文件夹拥有有效的规则，该共享文件夹的成员也可以在无需请求访问权限的情况下查看该项目的凭据。对未设置规则的共享文件夹拥有**编辑项目**或**编辑项目，隐藏密码**[权限](../admin-console/manage-shared-items/shared-folder/shared-folder-permissions.md#permissions)的成员，还可以从他们拥有访问权限的任何其他共享文件夹中移除项目，包括移除具有访问规则的共享文件夹。
2. **自动批准请求的规则**：例如，与成员的 IP 地址匹配的 IP 限制规则。
3. **需要审批人的规则**：成员的请求将发送给审批人。
4. **自动拒绝请求的规则**：成员的请求被拒绝。

如果同一组规则包含多个规则，则以创建时间最早的规则为准。要要求每个成员都对特定项目提出请求，请确保该项目所在的每个共享文件夹都具有有效的访问规则，或者将该项目从没有访问规则的共享文件夹中移除。

## 成员可以看到的内容 <a href="#what-members-see" id="what-members-see"></a>

{% tabs %}
{% tab title="网页 App" %}
使用网页 App 时，具有有效访问规则的共享文件夹中的项目会在密码库的**受控访问**列中显示 <i class="fa-key">:key:</i>**特权**徽章：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/4P5fNuH610zRWOn75bgaS4/21e3c693a5959d9d89074d5b257fc448/2026-11-03_09-44-56.png?w=1400&#x26;fm=avif" alt=""><figcaption><p>网页密码库中的特权项目</p></figcaption></figure></div>

对于没有访问规则的项目，此列为空。成员还可以按[状态](request-privileged-access.md#privileged-item-statuses)应用**受控访问**[筛选](../password-manager/your-vault/vault-navigation/filter-vault.md)。

如果成员在获得访问权限之前打开了位于特权共享文件夹中的项目，则该成员仍然可以看到该项目的：

* 名称
* 网站
* 项目首次创建时间
* 项目上次编辑时间

只有当成员[发起已获批准的访问请求](request-privileged-access.md#id-3-start-access)后，才能查看项目的密码、验证码和其他凭据字段。项目所有者和管理员也需要请求访问权限。特权项目必须在活动的访问会话中才能编辑或删除。
{% endtab %}

{% tab title="浏览器扩展" %}
使用浏览器扩展时，具有有效访问规则的共享文件夹中的项目名称旁边会显示一个 <i class="fa-lock-a">:lock-a:</i>**锁形**图标：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/1uN1CtR0bw2FB7Q8b0FdO4/447c65d6bd04145542256d2c2336dfa5/Privileged_item_in_your_browser_vault.png?w=956&#x26;fm=avif" alt=""><figcaption><p>浏览器扩展中的特权项目</p></figcaption></figure></div>

成员还可以按[状态](request-privileged-access.md#privileged-item-statuses)应用**受控访问**[筛选](../password-manager/your-vault/vault-navigation/filter-vault.md)。

如果成员在获得访问权限之前打开了位于特权共享文件夹中的项目，则该成员仍然可以看到该项目的：

* 名称
* 网站
* 项目首次创建时间
* 项目上次编辑时间

只有当成员[发起已获批准的访问请求](request-privileged-access.md#id-3-start-access)后，才能查看项目的密码、验证码和其他凭据字段。项目所有者和管理员也需要请求访问权限。特权项目必须在活动的访问会话中才能编辑或删除。
{% endtab %}

{% tab title="移动端" %}
使用移动 App 时，具有有效访问规则的共享文件夹中的项目不会显示在成员的密码库中。请改用 Bitwarden 网页 App 或浏览器扩展。
{% endtab %}

{% tab title="桌面端" %}
使用桌面 App 时，具有有效访问规则的共享文件夹中的项目不会显示在成员的密码库中。请改用 Bitwarden 网页 App 或浏览器扩展。
{% endtab %}

{% tab title="CLI" %}
使用 Bitwarden CLI 时，具有有效访问规则的共享文件夹中的项目无法访问。请改用 Bitwarden 网页 App 或浏览器扩展。
{% endtab %}
{% endtabs %}
