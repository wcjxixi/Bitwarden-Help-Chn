# 筛选密码库

{% hint style="success" %}
对应的[官方文档地址](https://bitwarden.com/help/filter-your-vault/)
{% endhint %}

筛选您的密码库可以控制哪些项目显示在「所有项目」视图中或您当前查看的密码库中。要筛选密码库：

{% tabs %}
{% tab title="网页 App" %}
任选一个：

* 从**筛选器**行中选择一个特征（在下面的屏幕截图中，为**登录**）。
* 从**共享文件夹**或**我的文件夹**列中选择一个文件夹。

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/1UhfLlwmahJgbi0bcBtPLT/cdf3dc89af47d8617beb0608c75a7599/2026-11-09_14-47-00.png?w=1299&#x26;fm=avif" alt=""><figcaption><p>网页 App 筛选</p></figcaption></figure></div>

您可以使用**自定义**按钮来控制项目表格中显示的列。
{% endtab %}

{% tab title="浏览器扩展" %}
选择 <i class="fa-sliders">:sliders:</i> **筛选**图标，然后选择按**类型**、**密码库**、**共享文件夹**或**我的文件夹**进行筛选。

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/12UsFuA2sxbUCBMIczJsxv/ee92113837602e74df323bdeb937c0cf/2026-11-09_13-19-14.png?w=1063&#x26;fm=avif" alt=""><figcaption><p>浏览器扩展筛选</p></figcaption></figure></div>
{% endtab %}

{% tab title="移动端" %}
通过选择**密码库**选项卡上的**密码库**菜单按钮 (<i class="fa-ellipsis">:ellipsis:</i>) 来选择一个密码库：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/44WqYfqzP9JOJPSZ4Yrzjb/9167f19bc2e27a158be5ed3fc29a5689/2025-01-21_15-38-59.png?w=714&#x26;fm=avif" alt=""><figcaption><p>移动 App 筛选</p></figcaption></figure></div>
{% endtab %}

{% tab title="桌面端" %}
从筛选行中选择一个筛选条件：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/2Lng0L2TRQ177CaU8EUQ1m/b16970941ec551025a06ece59ea8d55a/2026-11-09_14-49-29.png?w=1323&#x26;fm=avif" alt=""><figcaption><p>桌面 App 筛选</p></figcaption></figure></div>

您可以使用**自定义**按钮来控制项目表格中显示的列。
{% endtab %}

{% tab title="CLI" %}
使用带有 `--organizationid` 选项（该选项可以接受组织标识符或 `null` 值）的 `bw list` 命令，可以按密码库列出项目。[了解更多](../../developer-tools/cli/password-manager-cli.md#list)。
{% endtab %}
{% endtabs %}
