# =自动填充基本验证提示

{% hint style="success" %}
对应的[官方文档地址](https://bitwarden.com/help/article/basic-auth-autofill/)
{% endhint %}

## 开启基本验证自动填充 <a href="#turn-on-basic-auth-autofill" id="turn-on-basic-auth-autofill"></a>

### 客户端和项目类型支持 <a href="#client-and-item-type-support" id="client-and-item-type-support"></a>

## 使用基本验证自动填充 <a href="#use-basic-auth-autofill" id="use-basic-auth-autofill"></a>

## 更多信息 <a href="#more-information" id="more-information"></a>

### 登录前先检查网站 <a href="#checking-the-site-before-logging-in" id="checking-the-site-before-logging-in"></a>

### 匹配检测如何影响提供的登录位置 <a href="#how-match-detection-affects-where-a-login-is-offered" id="how-match-detection-affects-where-a-login-is-offered"></a>

### 对基本验证和表单自动填充使用不同的匹配检测 <a href="#use-different-match-detection-for-basic-auth-and-form-autofill" id="use-different-match-detection-for-basic-auth-and-form-autofill"></a>

{% hint style="warning" %}
要使用此功能，请在浏览器扩展的**设置** > **自动填充**菜单中启用**浏览器登录自动填充提示**选项。此选项默认处于停用状态，因为恶意网站可能会在您不知情的情况下触发这些提示，从而可能泄露您的凭据。
{% endhint %}

如下图所示的登录提示，被称为「基本」或「原生」身份验证提示，**如果只有 1 个具有**[**匹配 URI**](../troubleshoot-autofill/forming-uris-for-autofill.md) **的登录项目**，Bitwarden 浏览器扩展将自动填充。您也可以使用浏览器扩展的 <i class="fa-arrow-up-right-from-square">:arrow-up-right-from-square:</i>**启动**按钮来自动打开并登录基本的受自治保护的资源。

默认情况下，基本验证提示的自动填充将使用[主机](../troubleshoot-autofill/forming-uris-for-autofill.md#host) URI 匹配检测选项，这样自动填充的限制性更强。可以通过设置相关密码库项目的[匹配检测选项](../troubleshoot-autofill/forming-uris-for-autofill.md)来更改。

如果发现多个登录项目有匹配的 URI，浏览器扩展将无法自动填充您的凭据，您需要手动复制/粘贴您的用户名和密码来登录。

如果只有一个有匹配 URI 的登录项目，则凭据将在后台自动填充，并且不会显示任何身份验证提示。

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/6rUtQ8FzPTPuKM0sXZ4iyc/3fc116ce5eba8bc70f8dbebfac0eafa6/basic-auth-prompt.png?w=1192&#x26;fm=avif" alt=""><figcaption><p>基本验证提示</p></figcaption></figure></div>

{% hint style="info" %}
由于基本验证提示的设计方式，自动填充必须是非交互式的。这意味着您不能使用**密码库**视图、上下文菜单或键盘快捷键在基本验证提示上进行自动填充。
{% endhint %}
