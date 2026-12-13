# Password Manager 概述

{% hint style="success" %}
对应的[官方文档地址](https://bitwarden.com/help/password-manager-overview/)
{% endhint %}

Bitwarden Password Manager 使企业和个人能够在面临不断上升的网络犯罪威胁时保护其在线数据。使用 Bitwarden Password Manager 为您在线使用的每个账户生成强大且唯一的密码。这样，如果一个站点遭受数据泄露，您的其他账户都不会受到影响影响影响。Password Manager 通过创建、保存和自动填充这些强大的密码，让您可以轻松地做到这一点，这样您就不必担心记不住它们。

## 主要功能 <a href="#key-features" id="key-features"></a>

对于个人和最终用户，Bitwarden Password Manager 提供的一些最受欢迎的功能包括：

* **轻松导入**：从几乎任何密码管理解决方案中[导入](import-and-export/import-data.md)您的凭据。
* **健全的自动填充**：使用 Password Manager 从[浏览器扩展](autofill/autofill-from/autofill-from-browser-extensions.md)和[移动 App](autofill/autofill-from/autofill-from-ios.md) 更轻松地登录网站。
* **凭据生成器**：在注册新网站时，使用[用户名和密码生成器](your-vault/security-tools/generator.md)自信地创建安全凭据。
* **集成身份验证**：直接从 Bitwarden Password Manager 为两步验证 (2FA) [生成并自动填充一次性密码 (TOTP)](your-vault/security-tools/totp.md)。
* **两步登录选项**：设置多种[两步登录方式](../account/two-step-login/setup-two-step-login/two-step-login-methods.md)（包括免费选项），以确保您的重要凭据的安全。

对于企业和管理员，Bitwarden Password Manager 提供的一些最受欢迎的功能包括：

* **轻松导入**：从几乎任何密码管理解决方案[导入](../admin-console/manage-shared-items/import-organization-items/import-to-organization.md)公司的共享凭据。
* **用户管理集成**：使用多种[跨域身份管理 (SCIM)](../admin-console/manage-members/scim/about-scim.md) 或[直接到目录](../admin-console/manage-members/directory-connector/about-directory-connector.md)集成之一来将最终用户同步到您的 Bitwarden 组织。
* **SSO 登录**：通过任何 SAML 2.0 或 OIDC 身份提供程序，[使用现有 SSO 设置对最终用户进行身份验证](../admin-console/login-with-sso/about-sso.md)。
* **健全的策略**：为您的最终用户实施安全措施，例如使用[企业策略](../admin-console/oversight-visibility/enterprise-policies.md)为管理员设置恢复丢失账户的能力。

## 安全至上原则 <a href="#security-first-principles" id="security-first-principles"></a>

Bitwarden 致力于打造安全至上的产品。Password Manager 是：

* **开源**：所有源代码都托管在 GitHub 上，任何人都可以免费查看和审计。第三方审计公司和安全研究人员有偿定期进行审计。
* **端到端加密**：密码库数据的所有加密和解密均在客户端完成，这意味着任何敏感数据都不会未经加密而进入我们的服务器。
* **零知识加密**：Bitwarden 团队成员无法查看您的密码库数据，包括 Password Manager 中未加密的 URL 以及您的主密码等数据。

## 客户端 <a href="#clients" id="clients"></a>

Password Manager 为大多数设备和许多使用场景提供客户端应用程序：

* **网页 App**：Password Manager 网页 App 是您进行密码库管理和共享密码库管理的主页。[立即开始使用](getting-started/getting-started-webvault.md)。
* **浏览器扩展**：Password Manager 浏览器扩展非常适合自动填充和无缝创建凭证，使网上冲浪更加轻松。[立即开始使用](getting-started/getting-started-browserext.md)。
* **移动 App**：Password Manager 移动 App 旨在帮助您随时随地安全地携带您的凭据。[立即开始使用](getting-started/getting-started-mobile.md)。
* **桌面 App**：Password Manager 桌面 App 为您的桌面带来完整、优雅的密码库体验。[立即开始使用](getting-started/getting-started-desktop.md)。
* **CLI**：Password Manager CLI 是一款功能强大、功能齐全的工具，可用于访问和管理您的密码库，并且非常适合帮助自动化或开发工作流程。[立即开始使用](developer-tools/cli/password-manager-cli.md)。
