# 两步登录 - 电子邮箱

{% hint style="success" %}
对应的[官方文档地址](https://bitwarden.com/help/article/setup-two-step-login-email/)
{% endhint %}

电子邮箱方式的两步登录对于所有 Bitwarden 用户是免费的。

{% hint style="warning" %}
如果您[使用 SSO 登录](../../log-in-and-unlock/using-single-sign-on/using-login-with-sso.md)，则**不建议**使用电子邮箱方式的两步登录，因为使用多个方式会导致错误。可以考虑改为设置使用[免费的验证器方式的两步登录](two-step-login-via-authenticator.md)。
{% endhint %}

## 设置电子邮箱验证 <a href="#setup-email-verification" id="setup-email-verification"></a>

要启用电子邮箱方式的两步登录：

{% hint style="warning" %}
**丢失对两步登录设备的访问会永久性将您锁定在您的密码库之外**，除非您将您的两步登录恢复代码写下并将其保存在安全的地方，或拥有已启用并可用的备用两步登录方式。

启用任何方式之后，应立即通过**两步登录**界面[获取您的恢复代码](../recovery-codes.md)。此外，用户还可以创建 Bitwarden [导出](../../../password-manager/import-and-export/export-vault-data.md)来备份密码库数据。
{% endhint %}

1、登录到 Bitwarden 网页 App。

2、从导航选择**设置** → **安全** → **两步登录**：

<div data-with-frame="true"><figure><img src="https://bitwarden.com/assets/2IjxRoQwl1powHRhah6Bq/d6fa71f708e99ea901a3042e1875c2be/2026-11-02_09-36-01.png?w=1116&#x26;fm=avif" alt=""><figcaption><p>两步登录设置</p></figcaption></figure></div>

3、定位到**电子邮箱**方式然后选择**管理**。

4、输入您的主密码，然后选择**继续**。

5、输入您用于接收验证码的电子邮箱地址，然后选择**发送电子邮件**。

{% hint style="success" icon="lightbulb" %}
如果您有多个电子邮箱地址，用于两步登录的地址不一定要使用与注册 Bitwarden 时使用的地址相同。
{% endhint %}

6、检查您的收件箱接收到的 6 位数验证码，将此代码填入网页密码库的对话框中输入此代码。

7、选择**开启**。一个绿色勾号 <i class="fa-check">:check:</i>  **检查图标**表明电子邮箱方式的两步登录已开启。

{% hint style="info" %}
我们建议在继续测试两步登录之前，将活动的网页密码库选项卡保持为打开状态，以避免配置错误。确认其正常工作后，请注销所有的 Bitwarden App，以要求每个 App 使用两步登录。如果您不手动注销，App 最终会自动将您注销。
{% endhint %}

## 使用电子邮箱验证 <a href="#use-email-verification" id="use-email-verification"></a>

以下内容假设**电子邮箱**是您[已启用的最高优先级方式](two-step-login-methods.md#using-multiple-methods)。完成以下步骤，以使用两步登录访问您的密码库：

1、在任一个 Bitwarden App 上输入您的电子邮箱地址和主密码以登录您的密码库。

将提示您输入发送到您配置的电子邮箱的 6 位数验证码。

2、检查您的收件箱接收到的 6 位数验证码。在**验证您的身份**界面上输入此代码：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/ewFBMVRtmfZ3fsEC7LZmG/fcda3ce63380357797c2d41987854318/2026-01-12_15-08-12.png?w=754&#x26;fm=avif" alt=""><figcaption><p>验证您的身份</p></figcaption></figure></div>

{% hint style="success" icon="lightbulb" %}
勾选**记住我**复选框，以让 Bitwarden 在接下来的 30 天内可以识别您的设备。选择此选项意味着在此期间您不会被要求完成两步登录步骤。
{% endhint %}

3、选择**继续**以完成登录。

登录后，您将不会被要求完成第二步的两步登录步骤即可**解锁**您的密码库。有关配置注销和锁定行为的帮助，请参阅[密码库超时选项](../../log-in-and-unlock/vault-timeout-options.md)。
