# =请求特权访问

{% hint style="success" %}
对应的[官方文档地址](https://bitwarden.com/help/request-privileged-access/)
{% endhint %}

当您的共享密码库使用 [Privileged Controls](about-privileged-controls.md) 时，某些项目会在您的密码库中可见，但其**凭据（例如用户名和密码）在授予访问权限之前将不可见**。在您请求访问权限并获得准许后，您就可以查看和使用这些项目：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/5PKHwssym03Thf3r541YUI/56f597f1ea90123058c9dc0071040710/2026-11-03_09-33-39.png?w=1400&#x26;fm=avif" alt=""><figcaption><p>特权项目</p></figcaption></figure></div>

## 识别特权项目 <a href="#identify-privileged-items" id="identify-privileged-items"></a>

任何应用了访问规则的共享文件夹中的项目都被视为特权项目。该共享文件夹中的每个项目都遵循相同的规则。网页 App 和浏览器扩展会显示哪些项目是特权项目：

{% tabs %}
{% tab title="网页 App" %}
在网页 App 中，在密码库的**受控访问**列中，[特权项目会显示一个状态](request-privileged-access.md#privileged-item-statuses)。<i class="fa-key">:key:</i>**特权**徽章表示您可以请求访问权限：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/4P5fNuH610zRWOn75bgaS4/21e3c693a5959d9d89074d5b257fc448/2026-11-03_09-44-56.png?w=1400&#x26;fm=avif" alt=""><figcaption><p>网页密码库中的特权项目</p></figcaption></figure></div>

没有规则的项目在该列中不显示任何状态。

{% hint style="success" icon="lightbulb" %}
您可以使用**受控访问**选择器按[状态](request-privileged-access.md#privileged-item-statuses)筛选特权项目。
{% endhint %}

或者，您可以打开项目进行查看。如果您看到 <i class="fa-key">:key:</i>**您可以请求访问权限**的提示（通常情况下，您需要输入用户名或密码等凭据），则表示该项目受访问规则约束：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/4Ad2e348SGLV9JRCRVSNpq/e163460d843fdbae0cab978179aad7b6/2026-11-03_09-33-39.png?w=1400&#x26;fm=avif" alt=""><figcaption><p>使用网页 App 请求特权项目的访问权限</p></figcaption></figure></div>
{% endtab %}

{% tab title="浏览器扩展" %}
在浏览器扩展中，特权项目会在项目名称旁边显示一个 <i class="fa-key">:key:</i>**锁形**图标：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/1uN1CtR0bw2FB7Q8b0FdO4/447c65d6bd04145542256d2c2336dfa5/Privileged_item_in_your_browser_vault.png?w=956&#x26;fm=avif" alt=""><figcaption><p>浏览器密码库中的特权项目</p></figcaption></figure></div>

{% hint style="success" icon="lightbulb" %}
您可以使用**受控访问**选择器按[状态](request-privileged-access.md#privileged-item-statuses)筛选特权项目。
{% endhint %}

或者，您可以打开项目进行查看。如果您看到 <i class="fa-key">:key:</i>**您可以请求访问权限**的提示（通常情况下，您需要输入用户名或密码等凭据），则表示该项目受访问规则约束：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/7vgICHB4kFNKICrs6vM7Lc/956d06590144ad2b4e56d68a87bcd19f/Request_access_to_a_privileged_item_with_the_browser_extension.png?w=960&#x26;fm=avif" alt=""><figcaption><p>使用浏览器扩展请求特权项目的访问权限</p></figcaption></figure></div>
{% endtab %}
{% endtabs %}

{% hint style="info" %}
特权项目不会出现在移动 App、桌面 App 和 CLI 等其他 Bitwarden 客户端中。
{% endhint %}

## 获取特权项目访问权限 <a href="#get-access-to-a-privileged-item" id="get-access-to-a-privileged-item"></a>

要获取特权项目凭据的访问权限：

### 1、请求访问 <a href="#id-1-request-access" id="id-1-request-access"></a>

要请求特权项目的访问权限：

1、在网页 App 或浏览器扩展中，打开该项目，然后选择**请求访问权限**：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/4Ad2e348SGLV9JRCRVSNpq/e163460d843fdbae0cab978179aad7b6/2026-11-03_09-33-39.png?w=1400&#x26;fm=avif" alt=""><figcaption><p>使用网页 App 请求对特权项目的访问权限</p></figcaption></figure></div>

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/7vgICHB4kFNKICrs6vM7Lc/956d06590144ad2b4e56d68a87bcd19f/Request_access_to_a_privileged_item_with_the_browser_extension.png?w=960&#x26;fm=avif" alt=""><figcaption><p>使用浏览器扩展请求特权项目的访问权限</p></figcaption></figure></div>

{% hint style="info" %}
如果特权项目开启了[主密码二次验证](../password-manager/your-vault/security-tools/master-password-re-prompt.md)，则在出现**请求访问权限**之前，您需要输入主密码。

某些访问规则可能还要求您从允许的网络（例如公司 VPN）请求、发起或延期。
{% endhint %}

2、选择您需要访问项目凭据的时间段。根据项目的共享文件夹的访问规则，您可能需要输入**持续时间**、**开始日期**和**开始时间**的组合。

3、根据访问规则，您可能被要求输入访问请求的**理由**。

4、选择**请求访问权限**。

您的请求获得批准后（根据访问规则，批准可能是立即生效，也可能需要审批人），您就可以对项目的凭据[发起访问](request-privileged-access.md#id-3-start-access)了。

{% hint style="info" %}
在您[发起访问](request-privileged-access.md#id-3-start-access)之前，您可以从**访问请求** → **我的请求**取消请求。如果请求在 7 天内未获得批准或被拒绝，则会过期。被拒绝的请求会显示在**访问请求** → **历史记录**中。
{% endhint %}

### 2、批准访问 <a href="#id-2-approve-access" id="id-2-approve-access"></a>

所有访问请求都必须经过批准才能发起访问。根据访问规则，您的请求可能会自动获得批准，或者[发送给审批人](grant-privileged-access.md)，即对此项目的共享文件夹具有**管理**[权限](../admin-console/manage-shared-items/shared-folder/shared-folder-permissions.md)的成员。

如果您的请求自动获得批准，项目状态将直接变为**已就绪**。否则，在审批人审查您的请求期间，状态将显示为**待批准**。如果审批人批准了，状态将变为**已就绪**。如果审批人拒绝，请求将移至**访问请求** → **历史记录**。

您的请求获得批准后，即可[发起访问](request-privileged-access.md#id-3-start-access)。

{% hint style="warning" %}
如果您是特定访问规则的审批人，则您**无权审批您自己的访问请求**。因此，为共享文件夹指定一位分配了**管理**权限的第二个审批人可能更为合理。
{% endhint %}

### 3、发起访问 <a href="#id-3-start-access" id="id-3-start-access"></a>

您的请求获得批准后，此项目的状态将变为**已就绪**。要开始使用项目的凭据：

{% tabs %}
{% tab title="网页 App" %}
在网页 App 中，从您的密码库或从**访问请求** → **我的请求**中打开项目。选择**发起访问**：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/3Jy2TCRMRu8Sro46w2wOed/12e57b89b3afd5513ed940c23ea16d42/2026-11-03_14-27-39.png?w=1400&#x26;fm=avif" alt=""><figcaption><p>通过网页 App 发起访问</p></figcaption></figure></div>

{% hint style="info" %}
某些访问规则可能还**要求**您从允许的网络（例如公司 VPN）请求、发起或延期。
{% endhint %}

发起访问后，项目的用户名、密码和任何其他敏感凭据都可以在密码库中查看和自动填充。

您可以在[您的请求](request-privileged-access.md#id-1-request-access)中选择的时间段内的任何时间发起访问。如果您未在该时间内发起访问，则批准将过期。
{% endtab %}

{% tab title="浏览器扩展" %}
在浏览器扩展中，打开项目，然后选择**发起访问**：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/lXrzmSLpeskrUiiza1L6i/b12012fc222b2e3d2b467c83d9e39421/Start_access_with_browser_extension.png?w=956&#x26;fm=avif" alt=""><figcaption><p>通过浏览器扩展发起访问</p></figcaption></figure></div>

{% hint style="info" %}
某些访问规则可能还**要求**您从允许的网络（例如公司 VPN）请求、发起或延期。
{% endhint %}

发起访问后，项目的用户名、密码和任何其他敏感凭据都可以在密码库中查看和自动填充。

您可以在[您的请求](request-privileged-access.md#id-1-request-access)中选择的时间段内的任何时间发起访问。如果您未在该时间内发起访问，则批准将过期。
{% endtab %}
{% endtabs %}

## 管理活动访问会话 <a href="#manage-an-active-access-session" id="manage-an-active-access-session"></a>

### 延期访问权限 <a href="#extend-access" id="extend-access"></a>

### 结束访问权限 <a href="#end-access" id="end-access"></a>

## 特权项目状态 <a href="#privileged-item-statuses" id="privileged-item-statuses"></a>

## 访问请求跟踪器 <a href="#access-requests-tracker" id="access-requests-tracker"></a>
