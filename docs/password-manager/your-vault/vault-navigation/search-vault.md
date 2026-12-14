# 搜索密码库

{% hint style="success" %}
对应的[官方文档地址](https://bitwarden.com/help/article/searching-vault/)
{% endhint %}

通过搜索 Bitwarden 密码库，可以快速找到相关项目。[基础搜索](search-vault.md#applications-that-use-full-text-search)是每一个 Bitwarden App 的默认功能。在网页 App、浏览器扩展和桌面 App 中，您可以通过在查询前加上「大于」( `>`) 符号来执行更高级的 [Lunr 搜索](search-vault.md#lunr-search)。

任何搜索操作的结果都取决于当前通过筛选器菜单或导航打开的内容。例如：

* 如果选择了**所有项目**，搜索将检查所有密码库项目以获取结果。
* 如果选择的类型为**登录**，搜索将检查所有登录项目以获取结果。
* 如果选择了**我的文件夹**，搜索将检查「我的文件夹」中的项目以获取结果（不包括[嵌套文件夹](folders.md)中的项目）。
* 如果选择了**共享文件夹**，搜索将检查所选所选共享文件夹以获取结果。

搜索框中的占位符文本将转换为指示当前搜索的位置：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/2Mdb392zQHEfC44zhwLmGl/043910fd86c646547273502274e5bce0/2026-11-09_14-44-26.png?w=1298&#x26;fm=avif" alt=""><figcaption><p>搜索所有项目</p></figcaption></figure></div>

## 基础搜索 <a href="#basic-search" id="basic-search"></a>

基础搜索是每个 Bitwarden App 中的默认搜索模式。输入搜索的文本（例如 `Github` 或 `myusername`）将在密码库项目的以下字段中搜索输入的信息：

* 对于任何项目，其**名称**
* 对于任何项目，其 **ID**
* 对于任何项目，其**备注**字段的内容（目前移动端不支持）
* 对于登录项目，其**用户名**
* 对于登录项目，其 **URI**

搜索中的每个词条必须至少出现在一个被搜索的字段中。例如，名称为 `Email MyCompany Work` 且用户名为 `alice@example.com` 的登录项目，会被诸如 `email work`、`Work MyCompany` 或 `MyCompany alice` 之类的查询返回。

## Lunr 搜索 <a href="#lunr-search" id="lunr-search"></a>

在网页 App、浏览器扩展和桌面 App 中，您可以通过在查询前加上「大于」( `>`) 符号来执行更高级的 Lunr 搜索。Lunr 搜索涵盖更多字段，并且支持高级查询语法，如词条存在性、模糊匹配和通配符。

### 索引字段 <a href="#indexed-fields" id="indexed-fields"></a>

Lunr 搜索将针对每个密码库项目搜索以下字段：：

* `shortid`：项目 ID 的前 8 个字符。
* `organizationid`：项目的组织 ID（如果它属于某个组织）。
* `name`：项目的指定名称。
* `subtitle`：取决于项目类型；登录为**用户名**，支付卡为**品牌**或**卡号**后四位，身份为**名称**。
* `notes`：项目的备注。除非[使用通配符](search-vault.md#wildcards-and-advanced-search-parameters)，否则只会列出全词匹配。
* `fields`：名称或值。仅包含 **`文本`** 类型字段值。
* `attachments`：附件文件的名称。
* `login.username`：登录项目的用户名。
* `login.uris`：登录项目的 URI [主机名](https://developer.mozilla.org/en-US/docs/Web/API/HTMLHyperlinkElementUtils/hostname)的值。

### 搜索特定字段 <a href="#searching-specific-fields" id="searching-specific-fields"></a>

您可以通过在查询前加上「大于」( `>`) 符号，并按照以下格式指定先前列出的字段，来搜索特定字段中的数据：

* `>login.username:jsmith`：将搜索**用户名**被指定为 `jsmith` 的登录项目。
* `>+name:Turbo +name:Tax`：将搜索**名称**中包含 `Turbo` 和 `Tax` 这两个单词的所有密码库项目，但也会返回名称中包含额外单词的项目，例如 `Turbo Fast Tax Service`。
* `>+name:Turbo +name:Tax -name:Fast`：将筛选上述示例的结果，排除名称中还包含 `Fast` 一词的任何项目，例如 `Turbo Fast Tax Service`。

如果没有字段指示符，则将搜索所有已索引的字段。

### 通配符和高级搜索参数 <a href="#wildcards-and-advanced-search-parameters" id="wildcards-and-advanced-search-parameters"></a>

搜索特定字段时，您可以使用星号 (`*`) 作为通配符来指定搜索值，例如：

* `>organizationid:*`：将搜索属于组织的所有密码库项目。
* `>-organizationid:*`：将搜索不属于组织的所有密码库项目。
* `>login.username:*@gmail.com`：将搜索**用户名**以 `@gmail.com` 结尾的所有密码库项目。
* `>wild*`：将搜索包含单词 `wild` 的所有密码库项目和单词包含 `wild` 的密码库项目，例如 `wildcard`。

{% hint style="success" icon="lightbulb" %}
除通配符外，[Lunr](https://lunrjs.com/) 还提供了多种高级查询选项，包括：

* **术语组合**：使用 `+`（必须包含）或 `-`（必须不包含）前缀。基于术语组合进行搜索时，会单独处理每个术语，即使它们由连字符 (`-`) 分隔。

例如，如果你有多个 Gmail 账户，搜索 `>+name:Gmail +name:Work` 将**会**返回名为 `Work Gmail` 的密码库项目，但**不会**返回名为 `Personal Gmail` 的密码库项目。如果您在项目名称中使用连字符 (`-`)（例如 `Work-Gmail`），请勿将连字符作为为搜索词。

术语组合可用于精确搜索。例如，搜索 `>+name:5 +name:mail +name:01` 将创建 `5-mail-01` 的精确匹配。

* **模糊匹配**：使用波浪号 (`~`) 前缀结合一个编辑距离的整数。

例如，搜索 `>name:email~1` 将返回名称为 `email` 的密码库项目**以及**名称为 `gmail` 的密码库项目。

了解更多有关使用 [Lunr 搜索指南](https://lunrjs.com/guides/searching.html)编写高级搜索查询的信息。
{% endhint %}
