# 自动填充基本身份验证提示

{% hint style="success" %}
对应的[官方文档地址](https://bitwarden.com/help/article/basic-auth-autofill/)
{% endhint %}

有些网站会在浏览器自动弹出的提示中要求输入用户名和密码，而不是在页面上填写表单。这些提示被称为基本身份验证（或原生身份验证）提示：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/6rUtQ8FzPTPuKM0sXZ4iyc/3fc116ce5eba8bc70f8dbebfac0eafa6/basic-auth-prompt.png?w=1192&#x26;fm=avif" alt=""><figcaption><p>基本身份验证提示</p></figcaption></figure></div>

**Chrome、Edge、Firefox 和 Opera** 的 Bitwarden 浏览器扩展可以为您答复这些提示。基本身份验证自动填充**默认关闭**。

## 开启基本身份验证自动填充 <a href="#turn-on-basic-auth-autofill" id="turn-on-basic-auth-autofill"></a>

基本身份验证自动填充是**针对每一个单个登录项目单独开启的**。开启后，该状态会被保存并在 App 之间同步。要开启它：

1、打开登录项目，然后选择**编辑**。

2、在**自动填充选项**部分，检查登录是否包含显示基本身份验证提示的 URI。了解[匹配检测如何影响提供的登录位置](basic-auth-prompts.md#how-match-detection-affects-where-a-login-is-offered)。

3、在**附加选项**部分，勾选**填充浏览器登录弹出提示**复选框：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/5uLh7IOxZO7BqrpaNWWRSc/78b5a36af990bd364482cb3521809834/2026-12-01_12-50-15.png?w=1139&#x26;fm=avif" alt=""><figcaption><p>填充浏览器登录弹出提示</p></figcaption></figure></div>

4、选择**保存**。

{% hint style="info" %}
对于组织项目，有权编辑项目的任何人都可以开启基本身份验证自动填充，并且该设置适用于与该项目共享的所有人。当成员使用组织项目答复基本身份验证提示时，会在组织的[事件日志](../../../admin-console/oversight-visibility/event-logging/event-logs.md)中记录一个事件。
{% endhint %}

### 客户端和项目类型支持 <a href="#client-and-item-type-support" id="client-and-item-type-support"></a>

* 在支持基本身份验证自动填充之前的版本的 Bitwarden App 上编辑并保存登录会关闭该设置，因此请确保您的 Bitwarden App 是最新版本。
* 不支持 Safari 浏览器扩展。
* 其他项目类型无法开启基本身份验证自动填充。

## 使用基本身份验证自动填充 <a href="#use-basic-auth-autofill" id="use-basic-auth-autofill"></a>

当网站要求进行基本身份验证时，浏览器扩展会检查您已解锁的密码库中是否存在[匹配此网站](basic-auth-prompts.md#use-different-match-detection-for-basic-auth-and-form-autofill)且已开启**填充浏览器登录弹出提示**选项的登录：

* **如果此设置已开启但没有匹配的登录**，或者您的密码库已锁定，Bitwarden 将不会执行任何操作，您的浏览器将显示其常规的提示。
* **如果至少有一个**，扩展会打开一个 Bitwarden 弹出窗口，而不是浏览器原生绘制的提示框。

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/4rhv4FzecdjbDSYMdDm8ol/2287f03e974b0dce1e941297f1005d59/2026-12-01_12-53-38.png?w=1140&#x26;fm=avif" alt=""><figcaption><p>自动填充基本验证提示</p></figcaption></figure></div>

{% hint style="success" %}
要改为在浏览器自己的提示框中输入您凭据，请选择**改为使用浏览器**。如果您关闭窗口、锁定密码库或切换账户，则不会发送任何凭据。
{% endhint %}

关于此弹出窗口：

* 阅读位于弹出窗口顶部的地址（显示为**登录到 {site}**），然后[在选择登录之前检查其是否正确](basic-auth-prompts.md#checking-the-site-before-logging-in)。
* 选择您想要使用的登录。将提供匹配 URI 且启用了**填充浏览器登录弹出提示**选项的所有登录，包括共享的项目。
* 如果此登录启用了[主密码二次验证](../../your-vault/security-tools/master-password-re-prompt.md)，请在提示时输入您的主密码。

选择了要使用的登录后，Bitwarden 会将用户名和密码发送到网站并关闭弹出窗口。如果您未主动选择要自动填充的登录，Bitwarden **绝不会**将凭据发送到基本身份验证提示。

{% hint style="info" %}
使用基本身份验证登录网站后，浏览器通常会记住这些凭据并自动发送，直到您关闭浏览器。网站不会再次要求，因此 Bitwarden 也不会打开窗口。要使用其他凭据登录，请关闭然后重新打开浏览器，或使用隐私窗口。
{% endhint %}

## 更多信息 <a href="#more-information" id="more-information"></a>

### 登录前先检查网站 <a href="#checking-the-site-before-logging-in" id="checking-the-site-before-logging-in"></a>

弹出窗口会显示用于接收您凭据的地址：包括协议、主机和端口，例如 `https://router.example.com:8443`。但它不会显示页面路径。在选择登录之前，请检查以下内容：

* 主机就是您预期的，包括任何子域名。例如，`https://example.com.attacker.net` 不是 `https://example.com`。
* 地址以 `https://` 开头。如果地址以 `http://` 开头，您的用户名和密码将以未加密的方式发送。基本身份验证提示会在每次请求时发送凭据，因此请仅在您信任的网络（例如家庭网络中的设备）上使用 `http://` 进行身份验证。

如果地址看上去有任何不对，请选择**改为使用浏览器**或关闭弹出窗口。

### 匹配检测如何影响提供的登录位置 <a href="#how-match-detection-affects-where-a-login-is-offered" id="how-match-detection-affects-where-a-login-is-offered"></a>

登录页面上的每个 URI 都有一个匹配检测选项，用于决定该 URI 与哪些网站匹配。Bitwarden 使用相同的选项来决定登录时应提示进行哪些基本身份验证：

| 匹配检测      | 提供的用于基本身份验证的登录的位置                                                                           |
| --------- | ------------------------------------------------------------------------------------------- |
| **基础域名**  | 同一基础域名下的任何主机，包括其他子域名和等效域名。这是范围最广的选项。                                                        |
| **主机**    | 仅 URI 中确切的主机和端口。                                                                            |
| **开始于**   | 仅以完整 URI 开头的地址。                                                                             |
| **精确**    | 仅 URI 中的确切地址。                                                                               |
| **正则表达式** | 匹配表达式的任何地址。表达式不锚定，也不区分大小写，因此 `https://example.com` 也匹配 `https://example.com.attacker.net/`。 |
| **从不**    | 不为该 URI 提供相关服务。                                                                             |

基础域名和主机名不会考虑地址是以 `http://` 还是以 `https://` 开头，因此，使用 `https://` URI 保存的登录也可以通过 `http://` 提供给同一主机。在选择登录之前，请检查 Bitwarden 弹出窗口中的地址。

对于基本身份验证，**主机**或**精确**身份验证通常是最安全的选择，因为登录只会提供给尽可能少的地址。

### 对基本身份验证和表单自动填充使用不同的匹配检测 <a href="#use-different-match-detection-for-basic-auth-and-form-autofill" id="use-different-match-detection-for-basic-auth-and-form-autofill"></a>

URI 匹配检测既适用于基本身份验证提示，也适用于页面上的表单自动填充。如果您希望某个登录能够广泛地自动填充表单（例如使用**基础域名**），但仅在一个主机上提供基本身份验证，请使用此登录的两个副本：

1. 打开登录项目，然后[克隆它](../../your-vault/vault-items/vault-items.md#clone)。
2. 在副本项目上，将其 URI 设置为**主机**或**精确**，开启基本身份验证自动填充，然后保存。
3. 在原始项目中，保持基本身份验证自动填充关闭。

此副本用于基本身份验证提示，而原始项目仍用于页面上的表单自动填充。如果您需要更改密码，请同时更新这两个项目。
