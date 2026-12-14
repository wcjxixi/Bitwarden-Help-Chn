# 我的文件夹

{% hint style="success" %}
对应的[官方文档地址](https://bitwarden.com/help/article/folders/)
{% endhint %}

使用**我的文件夹**可以将您的存密码库项目按相关类别进行整理，从而方便您快速查找。任何密码库项目都可以添加到文件夹中，包括[已与您共享的组织共享密码库项目](../../organization-members/sharing.md)。

如果您拥有共享密码库的访问权限，请务必了解，**我的文件夹**仅**为您**个人整理密码库项目；其他组织成员可以设置不同的文件夹布局。此外，[共享文件夹](../../../admin-console/manage-shared-items/shared-folder/about-shared-folder.md)与**我的文件夹**是不同的。

{% hint style="success" icon="lightbulb" %}
添加到某个文件夹的项目在您查看**所有项目**时仍会出现在您的密码库中，删除文件夹并**不会**删除该文件夹中的项目。删除文件夹是永久性的，删除后，文件夹将无法恢复。
{% endhint %}

## 创建文件夹 <a href="#create-a-folder" id="create-a-folder"></a>

可以从任何 Bitwarden 客户端 App 来创建、重命名和删除文件夹：

{% tabs %}
{% tab title="网页密码库" %}
要创建文件夹，请导航至**我的文件夹**，然后选择 <i class="fa-plus">:plus:</i>**添加**，接着在打开的对话框中输入文件夹名称：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/4Da1qxe1QppsFid6Ul1bQO/5cb88849a188cfa33053716727e8f726/2026-11-11_15-56-43.png?w=1130&#x26;fm=avif" alt=""><figcaption><p>新增文件夹</p></figcaption></figure></div>

创建文件夹后，您可以随时使用其 <i class="fa-pen-to-square">:pen-to-square:</i>**编辑**图标来重命名文件夹，该图标会打开编辑对话框。您一次只能编辑一个文件夹。要删除文件夹，请从编辑对话框、文件夹选项菜单或表格中选择**删除**，然后在出现提示时确认。要一次删除多个文件夹，请选择它们然后使用批量处理栏：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/1aG4313JkmkBvot45gZvEr/fe8f14b2a431d64316dfcb8777bbccc9/2026-11-11_15-56-431.png?w=1130&#x26;fm=avif" alt=""><figcaption><p>编辑或删除文件夹</p></figcaption></figure></div>
{% endtab %}

{% tab title="浏览器扩展" %}
要创建文件夹，请选择 <i class="fa-plus">:plus:</i>**新增**按钮然后从下拉菜单选择**文件夹**：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/1aPQBd9bT7uUf20Y1fZwSB/506e7010284c1e0d83b75204bac22eaa/2024-12-02_16-13-10.png?w=1187&#x26;fm=avif" alt=""><figcaption><p>浏览器扩展新增文件夹</p></figcaption></figure></div>

创建后，可以随时从**设置** → **密码库** → **文件夹**菜单中重命名或删除文件夹。
{% endtab %}

{% tab title="桌面端" %}
要创建文件夹，请选择**新增** → **文件夹**：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/7xia34eJyx1K8Gy8IXajQ7/af2b2ef342350a68b000c405ee698ab4/2026-04-23_09-58-10.png?w=800&#x26;fm=avif" alt=""><figcaption><p>桌面端添加文件夹</p></figcaption></figure></div>

创建文件夹后，您可以随时通过悬停在 <i class="fa-pen">:pen:</i>**铅笔**图标上来重命名或删除文件夹：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/6t2aoywIMdBPMuJktnhEqA/53742fbe25b11095406c40ff6178d6c4/2026-04-23_10-46-29.png?w=800&#x26;fm=avif" alt=""><figcaption><p>桌面端编辑文件夹</p></figcaption></figure></div>
{% endtab %}

{% tab title="移动端" %}
要创建文件夹，请点击 <i class="fa-gear-complex">:gear-complex:</i>**设置**菜单，点击**密码库**选项，然后点击**文件夹**选项。点击 <i class="fa-plus">:plus:</i>**添加**图标以添加文件夹。创建后，您可以从同一菜单中通过点击文件夹来重命名文件夹，或使用 **≡**&#x83DC;单来删除文件夹：

<div data-with-frame="true"><figure><img src="https://bitwarden.com/assets/6IwzXSJHGmSeU7oIy4z8kZ/95620b58758e50fa0e8e22a65f2bfa15/2025-01-21_15-26-07.png?w=713&#x26;fm=avif" alt=""><figcaption><p>移动端上的文件夹</p></figcaption></figure></div>
{% endtab %}

{% tab title="CLI" %}
要创建文件夹，请使用命令：

```bash
bw create folder <foldername>
```

您可以使用 `bw edit <folderId>` 编辑现有文件夹，使用 `bw delete folder <folderId>` 删除文件夹。更多信息，请参阅 Bitwarden [CLI 文档](../../developer-tools/cli/password-manager-cli.md)。
{% endtab %}
{% endtabs %}

删除文件夹不会删除其中包含的任何密码库项目，也不会删除嵌套在其下的其他文件夹或及其内容。但是，文件夹本身将被永久删除。嵌套在其下的文件夹将不再嵌套；请参阅下方的嵌套文件夹部分。

{% hint style="info" %}
如果您是某个共享密码库的成员，您可以按**共享文件夹**或「我的文件夹」筛选项目。

「我的文件夹」和共享文件夹之间有一些相似之处。**「我的文件夹」用于整理您的个人密码库**（但可以包含[共享的项目](../../organization-members/sharing.md)），仅供您个人使用，而共享文件夹则用于与共享密码库成员共享。
{% endhint %}

### 嵌套文件夹 <a href="#nested-folders" id="nested-folders"></a>

文件夹可以「嵌套」，以便在密码库中合理地组织它们。嵌套文件夹的层数没有限制，但创建过多层级可能会破坏密码库的界面。

{% hint style="info" %}
在「父」文件夹中进行搜索不会将嵌套在其中的文件夹中的项目包含在潜在的搜索结果中。更多信息，请参阅[搜索密码库](search-vault.md)。
{% endhint %}

要创建嵌套文件夹，选择 <i class="fa-plus">:plus:</i>**添加**新的文件夹。在对话框中，使用**嵌套文件夹**选项以创建嵌套文件夹。

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/1wL6Ic2z7gVUvYVK2WKZZN/bd20576263b5c9ae8f73d0478d50e7cd/Nested_folder.png?w=576&#x26;fm=avif" alt=""><figcaption><p>嵌套文件夹</p></figcaption></figure></div>

重命名或删除父文件夹不会影响其下嵌套的文件夹。由于嵌套文件夹的名称与其父文件夹的名称匹配，因此，如果您重命名或删除名为 `Finance` 的文件夹，则名为 `Finance/Analysis` 的文件夹将不再嵌套，而是显示其完整名称。要重新嵌套，请将其重命名为与父文件夹的新名称匹配，或者创建一个与原父文件夹名称相同的文件夹。

## 浏览「我的文件夹」 <a href="#browse-my-folders" id="browse-my-folders"></a>

在网页 App 中，**我的文件夹**页面会列出您的顶级文件夹。如果某个文件夹内还嵌套有其他文件夹，其副标题会显示嵌套文件夹的数量。

选择一个文件夹，即可查看其内部嵌套的文件夹，它会以卡片的形式显示在页面顶部。您可以继续选择文件夹向下浏览，并使用页面顶部的面包屑导航返回上一级。

每个密码库项目只能位于一个文件夹中。

## 移动项目到文件夹 <a href="#move-items-to-a-folder" id="move-items-to-a-folder"></a>

创建文件夹后，可以通过以下几种方式将项目移动到该文件夹：

{% tabs %}
{% tab title="网页密码库" %}
对于网页密码库，可以任选其一：

* 导航到**编辑**项目界面，从**我的文件夹**下拉菜单中选择您的新文件夹，然后**保存**您的项目：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/4VfciDIbEZZFAG1AXbRf3S/ff80713d3dac82617f15f2cd16a1fd0c/Move_item_to_a_Folder.png?w=1400&#x26;fm=avif" alt=""><figcaption><p>移动项目到文件夹</p></figcaption></figure></div>

* 导航到**所有项目**视图，选择要移动的项目，然后使用操作栏选择 <i class="fa-folder">:folder:</i>**添加到文件夹**按钮。在「移动所选」对话框中，选择要将项目移动到的文件夹：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/6y6DNEI3xUKBh7BnKyNNur/d9804a9a64ee0381eca54c08607d1a26/Move_items_to_a_Folder.png?w=1400&#x26;fm=avif" alt=""><figcaption><p>移动项目到文件夹</p></figcaption></figure></div>
{% endtab %}

{% tab title="浏览器扩展" %}
打开要移动的密码库项目，选择**编辑**按钮，使用我**的文件夹**下拉菜单选择一个文件夹，完成后选择**保存**：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/6b8EOCtuuHmulnNQNJmWWk/cfb1b82bf0433e818391fb6e6fccccbf/move_item_to_a_folder_browser.png?w=475&#x26;fm=avif" alt=""><figcaption><p>移动项目到文件夹</p></figcaption></figure></div>
{% endtab %}

{% tab title="桌面端" %}
选择要移动的项目旁边的 <i class="fa-ellipsis-vertical">:ellipsis-vertical:</i> 选项菜单，然后选择 <i class="fa-pen-to-square">:pen-to-square:</i>**编辑**按钮。从**我的文件夹**下拉菜单中选择一个新文件夹，然后**保存**项目：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/63jzyM75IRzhAbw5nNzMHx/1a23717fe5e34c34e05d3674b600466f/Add_an_item_to_a_folder_desktop.png?w=1345&#x26;fm=avif" alt=""><figcaption><p>移动项目到文件夹</p></figcaption></figure></div>
{% endtab %}

{% tab title="移动端" %}
打开要移动的密码库项目，点击**我的文件夹**下拉菜单，然后选择要将项目移动到的文件夹：

<div data-with-frame="true"><figure><img src="https://bitwarden.com/assets/169hAtd0PhW3BcYlSPy6vn/2618596e36941b06dabcb766327b664b/2025-01-22_09-44-03.png?w=712&#x26;fm=avif" alt=""><figcaption><p>移动项目到文件夹</p></figcaption></figure></div>
{% endtab %}

{% tab title="CLI" %}
使用 `bw edit` 命令来操作密码库项目 JSON 对象的 `folderId` 属性，如下例所示：

```bash
bw get item 7ac9cae8-5067-4faf-b6ab-acfd00e2c328 | jq '.folderId="3d9cecac-71a2-4637-9341-acf000eedf04"' | bw encode | bw edit item 7ac9cae8-5067-4faf-b6ab-acfd00e2c328
```

{% hint style="success" %}
使用 `edit` 功能需要：

* 使用 `get` 命令并传入要编辑的项目的确切 `id` 。
* 知道要将其移动到的文件夹的确切 `folderId`。
* 使用 [jq 之类的命令行 JSON 处理器](https://stedolan.github.io/jq/)操作 JSON 对象（特别是 `folderId` 属性）。
* 使用 `encode` 命令对 JSON 对象的更改进行编码。

如果您不熟悉这些部件的使用，请参阅 Bitwarden [CLI 文档](../../developer-tools/cli/password-manager-cli.md)。
{% endhint %}
{% endtab %}
{% endtabs %}

{% hint style="success" icon="lightbulb" %}
[组织已与您共享](../../organization-members/sharing.md)的项目可以添加到您的文件夹中，这样做只会影响该项目在您的个人密码库中的显示方式（例如，将项目添加到文件夹不会授予任何人对该文件夹的访问权限，也不会改变它是否在其个人密码库中的某个文件夹中）。
{% endhint %}
