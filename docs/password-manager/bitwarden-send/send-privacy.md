# Send 隐私

{% hint style="success" %}
对应的[官方文档地址](https://bitwarden.com/help/article/send-privacy/)
{% endhint %}

通过配置[访问密码](send-privacy.md#send-passwords)来保护您的 Send 内容，以防止无意的接收者看到其信息，和/或[对接收者隐藏您的电子邮箱](send-privacy.md#hide-email)。对于文本 Send，您还可以选择要求接收者[切换可见性](send-privacy.md#hide-text)，以防止暴露给无意的旁人。

创建新 Send 时，或在达到 Send [删除日期](send-lifespan.md#deletion-behavior)之前的任何时候[编辑 Send](create-a-send.md#edit-a-send) 时，都可以设置**密码**、**隐藏电子邮箱**和**隐藏文本**选项。

## 电子邮箱验证接收者 <a href="#email-verified-recipients" id="email-verified-recipients"></a>

付费 Bitwarden 用户（高级版、家庭版、团队版和企业版）可以要求接收者验证电子邮箱后才能访问 Send。[创建 Send](create-a-send.md#create-a-send) 时，从**谁可以查看**菜单中选择**指定人员**。然后，将接收者添加到**电子邮箱**字段：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/9isz2fm2soiJJOau1sq7b/37b1e9530693b2cdffead7155056d303/Verified_email_Send.png?w=500&#x26;fm=avif" alt=""><figcaption><p>电子邮箱验证的 Send</p></figcaption></figure></div>

访问 Send 链接时，接收者将被要求输入他们的电子邮箱地址。如果该地址与您指定的地址匹配，系统会向接收者发送一封包含验证码的电子邮件。接收者输入验证码后，点击**查看 Send** 即可访问该 Send。

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/7qM22jPeoKCnGE6GS03wz7/4f959a8b1b7b9f13674bdda975af9a5d/2026-02-24_17-04-46.png?w=493&#x26;fm=avif" alt=""><figcaption><p>输入 Send 验证码</p></figcaption></figure></div>

## Send 密码 <a href="#send-passwords" id="send-passwords"></a>

对于任何 Send，您可以设置一个密码，接收者必须输入该密码才能访问其内容。使用密码保护 Send 是一种确保 Send 的内容不会暴露给意外的接收者的好方法：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/7DyqQ9YHNrAIvmlyDrOCmr/fd237c32480dfd1a5d8c8d911e13abff/send-password.png?w=536&#x26;fm=avif" alt=""><figcaption><p>接收受密码保护的 Send</p></figcaption></figure></div>

对 Send 进行密码保护后，您将无法再次查看已配置的密码，但是您可以随时[更改](send-privacy.md#change-send-passwords)或[移除](send-privacy.md#remove-send-passwords)它。

### 更改 Send 密码 <a href="#change-send-passwords" id="change-send-passwords"></a>

您可以随时在[编辑 Send](create-a-send.md#edit-a-send) 时更改 Send 密码。更改 Send 密码不会要求您输入以前的密码。更改 Send 密码时，**密码**字段将更改为**新密码**。

### 移除 Send 密码 <a href="#remove-send-passwords" id="remove-send-passwords"></a>

您可以随时使用 <i class="fa-arrow-u-turn-up-left">:arrow-u-turn-up-left:</i>**移除密码**菜单选项移除 Send 密码。移除 Send 密码不会要求您输入以前的密码：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/GIVACRQbGQyj0fLzLUZOc/a23214faec5191b01e5918cfda4faad0/Remove_password_from_Send.png?w=1400&#x26;fm=avif" alt=""><figcaption><p>移除 Send 密码</p></figcaption></figure></div>

## 隐藏电子邮箱 <a href="#hide-email" id="hide-email"></a>

默认情况下，Send 将对接收者显示发送者的电子邮箱地址。要在创建 Send 时移除您的电子邮箱地址：

1. 选择**选项**。
2. 勾选**对接收者隐藏我的电子邮箱地址**。

接收者仍然可以通过将 **Send 链接**与其发送者交叉对比，来验证预期 Send 对象的可信度。隐藏了电子邮箱的 Send 对象将向接收者发出警告，鼓励他们这样做：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/47RPmr6xOowzjJbG6JxVG3/42ba660b4316b57c4857ed7f7fcd58e3/Hidden_email_send.png?w=516&#x26;fm=avif" alt=""><figcaption><p>隐藏了电子邮箱的文本 Send</p></figcaption></figure></div>

{% hint style="success" icon="lightbulb" %}
企业版方案可以通过[管理 Send 和共享](../../admin-console/oversight-visibility/enterprise-policies.md#manage-send-and-share)策略来禁用**对接收者隐藏我的电子邮箱地址**选项。
{% endhint %}

## 隐藏文本 <a href="#hide-text" id="hide-text"></a>

对于文本 Send，勾选**访问 Send 时，默认隐藏文本**选项，以要求接收者 <i class="fa-eye">:eye:</i>**切换可见性**才能查看其内容。隐藏文本是一个很好的方法，它可以确保内容不会暴露给无意的旁人：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/4KcdIWqSnADnv1TMtsrSIr/f9ab606faf3e7395f25b02ed8a11fc14/hidden_text.png?w=484&#x26;fm=avif" alt=""><figcaption><p>接收隐藏文本 Send</p></figcaption></figure></div>
