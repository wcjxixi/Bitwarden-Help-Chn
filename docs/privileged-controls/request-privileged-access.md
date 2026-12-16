# 请求特权访问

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

1、在网页 App 或浏览器扩展中，打开此项目，然后选择**请求访问权限**：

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

您的请求获得批准后，此项目的状态将变为**已就绪**。要开始使用此项目的凭据：

{% tabs %}
{% tab title="网页 App" %}
在网页 App 中，从您的密码库或从**访问请求** → **我的请求**中打开此项目。选择**发起访问**：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/3Jy2TCRMRu8Sro46w2wOed/12e57b89b3afd5513ed940c23ea16d42/2026-11-03_14-27-39.png?w=1400&#x26;fm=avif" alt=""><figcaption><p>通过网页 App 发起访问</p></figcaption></figure></div>

{% hint style="info" %}
某些访问规则可能还**要求**您从允许的网络（例如公司 VPN）请求、发起或延期。
{% endhint %}

发起访问后，此项目的用户名、密码和任何其他敏感凭据都可以在密码库中查看和自动填充。

您可以在[您的请求](request-privileged-access.md#id-1-request-access)中选择的时间段内的任何时间发起访问。如果您未在该时间内发起访问，则批准将过期。
{% endtab %}

{% tab title="浏览器扩展" %}
在浏览器扩展中，打开此项目，然后选择**发起访问**：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/lXrzmSLpeskrUiiza1L6i/b12012fc222b2e3d2b467c83d9e39421/Start_access_with_browser_extension.png?w=956&#x26;fm=avif" alt=""><figcaption><p>通过浏览器扩展发起访问</p></figcaption></figure></div>

{% hint style="info" %}
某些访问规则可能还**要求**您从允许的网络（例如公司 VPN）请求、发起或延期。
{% endhint %}

发起访问后，项目的用户名、密码和任何其他敏感凭据都可以在密码库中查看和自动填充。

您可以在[您的请求](request-privileged-access.md#id-1-request-access)中选择的时间段内的任何时间发起访问。如果您未在该时间内发起访问，则批准将过期。
{% endtab %}
{% endtabs %}

## 管理活动访问会话 <a href="#manage-an-active-access-session" id="manage-an-active-access-session"></a>

发起访问后，您可以在访问期限结束前使用此项目的凭据。根据访问规则，您还可以延期或提前结束访问权限。

### 延期访问权限 <a href="#extend-access" id="extend-access"></a>

某些[访问规则](access-rules.md)可能允许您一次性延长对某个项目凭据的访问期限，只要您在初始访问时间段关闭之前提交申请即可。

如果您能看到此选项，您可以选择**延期**按钮，将您的访问周期最多延长至管理员预先设定的时长：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/730RulPEPnZX8Dwi3Oplju/114090332ee7d16556d4b7beda09bef9/2026-11-03_15-43-34.png?w=1400&#x26;fm=avif" alt=""><figcaption><p>延期或结束对特权项目的访问权限</p></figcaption></figure></div>

延期访问权限时，始终需要提供**理由**，但延期无需获得批准，即使您最初的请求需要获得批准也是如此。

{% hint style="info" %}
某些访问规则可能还**要求**您从允许的网络（例如公司 VPN）请求、发起或延期。
{% endhint %}

如果您看不到**延期**选项，如果您需要更多时间使用此凭据，则需要重新请求访问权限。

### 结束访问权限 <a href="#end-access" id="end-access"></a>

您对特权项目的访问权限将在预先设定的访问时间段关闭时结束。如果您在窗时间段关闭前，已完成对这些凭据的使用，请打开此项目，然后在网页 App 或浏览器扩展中选择**结束访问**：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/730RulPEPnZX8Dwi3Oplju/114090332ee7d16556d4b7beda09bef9/2026-11-03_15-43-34.png?w=1400&#x26;fm=avif" alt=""><figcaption><p>延期或结束对特权项目的访问权限</p></figcaption></figure></div>

当您确定不再需要这些凭据时，请结束访问权限。结束访问权限会立即切断您使用这些凭据的权限，因此结束访问权限后，如果您需要再次使用这些凭据，则需要重新提交请求。

在某些情况下，如果[访问规则](access-rules.md)规定同一时间只能有 1 个人拥有此项目的访问权限，那这就特别有用。

## 特权项目状态 <a href="#privileged-item-statuses" id="privileged-item-statuses"></a>

每个特权项目都有一个状态，用于指示您可以对其执行的下一步操作，例如请求访问权限、发起访问权限或使用其凭据。在网页 App 中，状态会显示在**受控访问**列中。在浏览器扩展中，打开项目时您会看到状态。

| 状态                                                                                                                                                        | 描述                                                                             |
| --------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| <i class="fa-key">:key:</i> **特权**                                                                                                                        | 您有资格对此项目[请求访问权限](request-privileged-access.md)，但目前没有访问权限。                      |
| <i class="fa-clock">:clock:</i> **待批准**                                                                                                                   | 您已请求对此项目的访问权限，但需要获得批准后才能使用。                                                    |
| <p><i class="fa-circle-check">:circle-check:</i> <strong>已就绪</strong></p><p>（在<strong>访问请求</strong> → <strong>批准</strong>页面，此状态为<strong>已批准</strong>）</p> | 您对此项目的访问权限请求已获批准，您可以随时[发起访问](request-privileged-access.md#id-3-start-access) 。 |
| <i class="fa-lock-open">:lock-open:</i> **访问权限有效** • **剩余 x 分钟**或**即将结束** • **`x minutes left`**                                                          | 您目前拥有此项目的凭据访问权限。（在筛选列中，**有效**表示可用，其他状态按原样列出。）                                  |
| <i class="fa-lock-keyhole">:lock-keyhole:</i> **不可用**                                                                                                     | 此项目一次只能由一人访问，目前已有他人拥有有效的访问权限。                                                  |

## 访问请求跟踪器 <a href="#access-requests-tracker" id="access-requests-tracker"></a>

所有拥有特权项目访问权限的用户都将获得**访问请求跟踪器**的访问权限，该跟踪器将提供几种不同的视图来监测和管理访问请求：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/2axRVX6EoHQkadajXFaI1P/ef9f8e0f90cb498add67de327b244789/2026-11-04_08-29-24.png?w=1400&#x26;fm=avif" alt=""><figcaption><p>访问请求跟踪器</p></figcaption></figure></div>

* **批准**：如果您或您所在的[群组](../admin-console/manage-members/groups.md)，对受[访问规则](access-rules.md)约束的共享文件夹之一拥有[管理权限](../admin-console/manage-shared-items/shared-folder/shared-folder-permissions.md)，请使用此视图管理[需要您批准](grant-privileged-access.md)的请求。
* **我的请求**：当您为您自己[提交访问权限请求](request-privileged-access.md#id-1-request-access)时，请使用此视图监测其状态。在此页面，您可以查看所有待处理和已处理的请求，对于已批准的请求，您可以从此处[发起访问](request-privileged-access.md#id-3-start-access)。
* **历史记录**：此视图用于**同时**查看您的访问请求以及您的批准（如果适用）的历史记录。简而言之，**历史记录**将包含过去 90 天内，**批准**和**我的请求**视图中所有已完成事项的记录。
