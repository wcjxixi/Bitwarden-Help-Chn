# \*组织续费

{% hint style="success" %}
对应的[官方文档地址](https://bitwarden.com/help/article/organization-renewal/)
{% endhint %}

组织订阅按年或按月自动续订。组织所有者可以从网页 App Admin Console 中，导航到组织的**计费** → **订阅**界面来查看续费日期：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/7MT9lfZZDTOQOBmnrLGceN/1ac8c615153e35250d15ce3921148cfe/2024-12-04_10-33-12.png?w=1175&#x26;fm=avif" alt=""><figcaption><p>组织订阅视图</p></figcaption></figure></div>

随着续订日期的临近，Bitwarden 建议您通过导航至组织**计费** → **付款方式**来验证您的付款方式。了解如何[更新计费信息](update-your-billing-information.md#update-billing-information-for-organizations)。

{% hint style="warning" %}
如果我们无法处理您的付款方式，或者您取消了您的订阅，您的组织将被禁用。对于 Bitwarden Cloud 客户，在您的[许可证](../self-hosting/licensing-on-premise.md#organization-license)到期和您的组织被禁用之间有七天的宽限期，对于**自托管客户**，则有 60 天的宽限期。无论哪种情况，被禁用的组织将导致以下结果：

**组织拥有的密码库项目**

[所有者](../admin-console/manage-members/member-roles.md)将保留对[已共享密码库项目](../password-manager/organization-members/sharing.md)的访问权限，但所有其他用户将无法访问这些项目。组织密码库项目和现有[集合](../admin-console/manage-shared-items/shared-folder/about-shared-folder.md)**不会被删除**。

**组织用户**

用户和现有的[群组](../admin-console/manage-members/groups.md)**不会从组织中移除**。[重新启用](organization-renewal.md#re-enabling-a-disabled-organization)您的组织后，用户无需执行任何操作。
{% endhint %}

## 重新启用已禁用的组织 <a href="#re-enabling-a-disabled-organization" id="re-enabling-a-disabled-organization"></a>

如果您的云托管组织被禁用，在 Admin Console 的**计费** → **订阅**页面上支付未支付的账单后，将自动恢复服务。

如果您遇到任何问题，请使用主题 **Disabled Subscription Organization** [联系我们](https://bitwarden.com/contact/)。Bitwarden 团队将手动重新启用您的组织，并与应收账款团队合作提供进一步的计费协助。

如果您的自托管组织被禁用，请从您的云托管 Bitwarden 组织密码库下载新的许可证文件。下载后，打开您的自托管网页密码库，然后在 Admin Console 的**计费** → **订阅**页面更新许可证。
