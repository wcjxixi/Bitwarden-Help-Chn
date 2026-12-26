# 对指定网站屏蔽自动填充

{% hint style="success" %}
对应的[官方文档地址](https://bitwarden.com/help/blocking-uris/)
{% endhint %}

Bitwarden 浏览器扩展和 Android 移动 App 的用户可以明确在某些域名或 URI 上阻止自动填充：

{% tabs %}
{% tab title="浏览器扩展" %}
{% hint style="success" icon="lightbulb" %}
被指定为屏蔽的域名将屏蔽自动填充、屏蔽通行密钥提示，以及屏蔽保存或更新凭据提示。
{% endhint %}

要为浏览器扩展指定要屏蔽的域名：

1. 在 Bitwarden 浏览器扩展中，打开 <i class="fa-gear-complex">:gear-complex:</i>**设置**选项卡。
2. 选择**自动填充**，然后滚动到屏幕底部并选择**屏蔽域名**。
3. 选择**添加域名**，然后指定要屏蔽的域名。
4. 选择**保存**。

{% hint style="info" %}
如果您的组织密码库使用单点登录 (SSO)，请勿将身份提供程序 (IdP) 凭据保存到密码库中，因为您需要这些凭据才能访问 Bitwarden。要阻止 Bitwarden 提示保存凭据，管理员可以对所有受管用户[屏蔽 IdP 域名扩展](../../../admin-console/deploy-client-apps/browserext-deploy.md)。
{% endhint %}
{% endtab %}

{% tab title="Android" %}
{% hint style="info" %}
屏蔽自动填充 URI 目前仅适用于 **Android 8.0 (Oreo)** 或更高版本。
{% endhint %}

要为 Android 指定要屏蔽自动填充的 URI：

1、在 Bitwarden Android App 中，点击 <i class="fa-gear-complex">:gear-complex:</i>**设置**。

2、点击**自动填充**。

3、向下滚动并点击**屏蔽自动填充**。

4、点击**新增屏蔽的 URI**，然后输入 URI，多个 URI 之间使用逗号分隔。例如：

```bash
https://instagram.com,androidapp://com.instagram.android,https://facebook.com
```

5、点击**保存**。

### 获取 Android App URI <a href="#getting-android-app-uris" id="getting-android-app-uris"></a>

对于通过网络浏览器访问的网站，正确的 URI 是登录页面的 `https://..` 地址，例如 `https://instagram.com` 或 `https://instagram.com/accounts/login`。

**对于 Android App**，[URI 方案](../troubleshoot-autofill/form-uris-for-autofill.md#uri-schemes)始终以 `androidapp://` 作为开头，这与典型的网页浏览器 URI 有些不一样。例如：

* Instagram Android App 的 URI 为 `androidapp://com.instagram.android`。
* Reddit Android App 的 URI 为 `androidapp://com.reddit.frontpage`。
* Bitwarden Android App 的 URI 为 `androidapp://com.x8bit.bitwarden`。

{% hint style="success" icon="lightbulb" %}
获取 Android App 正确的 URI 的一种简单方法是访问 Google PlayStore Store 中的 App 页面，点击分享按钮，然后将复制的链接粘贴到您方便阅读的地方。此链接看起来类似于 `https://play.google.com/store/apps/details?id=com.instagram.android`，`id=` 之后的值就是您的 URI，在本示例中为 `com.instagram.android`。

对于 iOS 用户，可以使用自动填充功能打开 Bitwarden 来获取 App URI。打开 Bitwarden 后，选择屏幕右上角的 <i class="fa-plus">:plus:</i> 图标。从这里复制新的密码库项目中包含的 URI。将此 URI 粘贴到此 App 的现有登录项目中。
{% endhint %}
{% endtab %}
{% endtabs %}

域名排除不会注册「完整」的 URL，只会注册域名组件。例如 `https://github.com/bitwarden/browser` 保存后将解析为 `github.com`，这意味着浏览器扩展不会明确提示保存 GitHub 凭据。
