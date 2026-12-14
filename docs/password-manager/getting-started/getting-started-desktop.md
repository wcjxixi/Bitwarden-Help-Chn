# Password Manager 桌面 App

{% hint style="success" %}
对应的[官方文档地址](https://bitwarden.com/help/article/getting-started-desktop)
{% endhint %}

Bitwarden 的桌面 App 将完整的密码库体验从浏览器直接带入您的桌面。桌面 App 支持同时登录最多 5 个账户，以便可以随时在个人账户和工作账户之间轻松切换（[了解更多](../../account/log-in-and-unlock/account-switching.md)）。

在**所有项目**视图中，您可以浏览您的所有项目，包括您所属的共享密码库中与您共享的项目。使用导航栏中的**密码库**列表来选择**所有密码库**、**我的密码库**和任何共享密码库。

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/79qrrbQ4Oi7ZGUnSrE3VpZ/348ecc7e1c40647e07736a8d312d7868/2026-11-09_13-25-38.png?w=1301&#x26;fm=avif" alt=""><figcaption><p>桌面端 Password Manager</p></figcaption></figure></div>

## 第一步 <a href="#first-steps" id="first-steps"></a>

让我们通过将一个新的登录项目添加到您的密码库并确保其安全且易于查找来开始您的 Bitwarden 桌面 App 之旅：

### 创建一个文件夹 <a href="#create-a-folder" id="create-a-folder"></a>

[文件夹](../your-vault/vault-navigation/folders.md)是确保您在需要使用时始终可以找到密码库项目的好方法。要创建一个文件夹：

1. 在桌面 App 中，选择 <i class="fa-plus">:plus:</i>**添加**然后选择**文件夹**。
2. 给您的新文件夹起个名字（例如 `Social Media`），然后选择 <i class="fa-arrow-down-to-bracket">:arrow-down-to-bracket:</i>**保存**。

### 添加一个登录 <a href="#add-a-login" id="add-a-login"></a>

现在，让我们添加一个登录到您的新文件夹中。要创建新的登录项目：

1、选择 <i class="fa-plus">:plus:</i>**添加**。添加项目面板将显示在第三列中。

2、选择要创建的项目的类型（这里我们选择**登录**）。

3、输入这个新项目的基本信息：

* 帮助您轻松识别它的**名称**（例如 `X.com Account`）
* 您的**用户名**。
* 您的当前**密码**（我们待会将用一个强大的密码替换它）。

4、选择 <i class="fa-plus">:plus:</i>**新建 URI** 按钮，然后输入您登录账户的 URL（例如 `https://x.com/i/flow/login`）。

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/5jf74Y0xH5LXouxuBLfER0/02aca3fb33feb85d0a05ecbd06e00ba5/x.comlogin_close_up.png?w=773&#x26;fm=avif" alt=""><figcaption><p>X.com 登录 URI</p></figcaption></figure></div>

5、从**我的文件夹**下拉列表中选择一个文件夹，如果您按照我们的示例进行操作，请选择我们刚刚创建的 **Social Media** 文件夹！

6、很好！选择 <i class="fa-arrow-down-to-bracket">:arrow-down-to-bracket:</i>**保存**以完成。

{% hint style="success" icon="lightbulb" %}
您还可以从桌面 App 直接将数据导入到 Bitwarden。[了解如何操作](../import-and-export/import-data.md#zhuo-mian-duan-cheng-xu)。
{% endhint %}

### 生成强大的密码 <a href="#generate-a-strong-password" id="generate-a-strong-password"></a>

现在，您已经保存了一个新的登录，让我们使用一个强大的密码替换您的密码来提高它的安全性：

1、打开网页浏览器，使用您现有的用户名和密码登录该账户。在该账户中，找到可以**更改您的密码**的位置。

2、在**更改您的密码**表单上，输入您的**当前密码**，您可以使用 <i class="fa-copy">:copy:</i>**复制**图标从 Bitwarden 复制并粘贴该密码。

3、在 Bitwarden 中，选择 <i class="fa-pen">:pen:</i>**编辑**。

4、在密码框中，选择 <i class="fa-arrows-rotate-reverse">:arrows-rotate-reverse:</i>**生成**，然后**确认**以覆盖您的旧密码。

这将使用随机生成的强密码替换您的密码。从 `Fido1234` 更改为 `X@Ln@x9J@&u@5n##B` 可以有效阻止黑客入侵。

5、选择 <i class="fa-arrow-down-to-bracket">:arrow-down-to-bracket:</i>**保存**。

6、使用之前使用的 <i class="fa-copy">:copy:</i>**复制**图标复制新的密码，然后将新的密码粘贴到网页浏览器的**新密码**和**确认新密码**字段中。

7、完成后，在网页浏览器中选择**保存**。

恭喜！您的登录现已安全且易于使用地保存在 Bitwarden 中了！

### 添加第二个账户 <a href="#add-a-second-account" id="add-a-second-account"></a>

您是否拥有多个 Bitwarden 账户？一个用于个人使用，一个用于工作。桌面 App 可以同时登录 5 个账户！

要登录第二个账户，请从桌面 App 的右上角选择当前已登录的账户，然后选择 <i class="fa-plus">:plus:</i>**添加账户**：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/7fpUmakpNIByzoWQa1cU8L/9c8cda2c8b1aaf32991475dc57af6d90/2026-10-05_10-11-28.png?w=1307&#x26;fm=avif" alt=""><figcaption><p>桌面端账户切换</p></figcaption></figure></div>

登录第二个账户后，您可以从同一菜单中快速切换它们，该菜单还将显示每个账户的密码库的当前状态（_已锁&#x5B9A;_&#x6216;_已解锁_）。如果您注销其中一个账户，该账户将从列表中移除。

## 下一步 <a href="#next-steps" id="next-steps"></a>

现在您已经掌握了基础知识，您可以自定义您的桌面 App 以使其完全按照您希望的方式工作：

{% tabs %}
{% tab title="Windows" icon="windows" %}
### 设置您的偏好设置 <a href="#set-your-preferences" id="set-your-preferences"></a>

要设置您的偏好设置，请从菜单栏中选择**文件** → **设置**。您会看到三个部分：**安全**、**偏好设置**和 **App 设置**。

{% hint style="success" icon="lightbulb" %}
**安全**和**偏好设置**适用于[活动账户](getting-started-desktop.md#add-a-second-account)，应为每个账户单独设置。**App 设置**适用于所有账户。
{% endhint %}

#### 使用生物识别解锁 <a href="#unlock-with-biometrics" id="unlock-with-biometrics"></a>

桌面 App 最受欢迎的设置之一是[使用生物识别解锁](../../account/log-in-and-unlock/more-log-in-unlock-methods/unlocking-with-biometrics.md)，它允许使用带 PIN 的 [Windows Hello](https://docs.microsoft.com/zh-cn/windows-hardware/design/device-experiences/windows-hello)、面部识别或[其他符合 Windows Hello 生物识别要求的硬件](https://docs.microsoft.com/zh-cn/windows-hardware/design/device-experiences/windows-hello-biometric-requirements)无缝访问您的桌面 App。要设置生物识别解锁：

{% hint style="success" icon="lightbulb" %}
Windows 用户可能需要先安装 [Microsoft Visual C ++ Redistributable](https://support.microsoft.com/zh-cn/topic/%E6%9C%80%E6%96%B0%E6%94%AF%E6%8C%81%E7%9A%84-visual-c-%E4%B8%8B%E8%BD%BD-2647da03-1eea-4433-9aff-95f26a218cc0)，然后才能在桌面偏好设置中开启 Windows Hello。
{% endhint %}

1、在您的计算机上启用 Windows Hello。

2、如果您的计算机支持并已启用 Windows Hello，在**安全**部分中将显示**使用 Windows Hello 解锁**选项：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/HQYTF4l5WyPbeTMHhhDnN/a1c42606ebb2144f88da3cbf975ec198/app_settings_windows.png?w=1312&#x26;fm=avif" alt=""><figcaption><p>Windows 解锁选项</p></figcaption></figure></div>

选中**使用 Windows Hello 解锁**选项以继续。您的计算机将提示您输入您的生物识别信息。

3、启用后，在解锁界面使用**使用 Windows Hello 解锁**按钮来解锁您的密码库。

<div data-with-frame="true"><figure><img src="https://bitwarden.com/assets/JSmueUxWjUGxQK0bA716O/f6bcfa6ec4523b8080a77e418e1eae8e/2025-08-13_11-20-59.png?w=939&#x26;fm=avif" alt=""><figcaption><p>使用 Windows Hello 解锁</p></figcaption></figure></div>

**安全**设置是针对每一个账户设置的，因此如果您想为另一个账户启用生物识别解锁，您需要再次执行这些步骤！

#### 自动启动 Bitwarden <a href="#start-bitwarden-automatically" id="start-bitwarden-automatically"></a>

另一个有用的功能是在启动计算机时始终启动 Bitwarden。要启用此功能，请导航到 **App 设置**部分，然后勾选**登录时自动启动**复选框。

与生物识别不同，此设置适用于所有已登录的账户！
{% endtab %}

{% tab title="macOS" icon="apple" %}
### 设置您的偏好设置 <a href="#set-your-preferences" id="set-your-preferences"></a>

要设置您的偏好设置，请从菜单栏中选择**Bitwarden** → **设置**。您会看到到三个部分：**安全**、**偏好设置**和 **App 设置**。

{% hint style="success" icon="lightbulb" %}
**安全**和**偏好设置**适用于[活动账户](getting-started-desktop.md#add-a-second-account)，应为每个账户单独设置。**App 设置**适用于所有账户。
{% endhint %}

#### 使用生物识别解锁 <a href="#unlock-with-biometrics" id="unlock-with-biometrics"></a>

桌面 App 最受欢迎的设置之一是[使用生物识别解锁](../../account/log-in-and-unlock/more-log-in-unlock-methods/unlocking-with-biometrics.md)，它允许使用**触控 ID** 技术无缝访问您的桌面 App。要设置生物识别解锁：

1、在您的计算机上启用触控 ID。请参阅 Apple 的[触控 ID 文档](https://support.apple.com/en-us/HT207054)以获取帮助。

2、如果您的计算机支持并已启用了触控 ID，在**安全**部分中将显示**使用触控 ID 解锁**选项：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/3O1If6IchE83Qb8ee0mYqx/f212b79cde0811dfc7ecc1f50e9b3826/App_settings_update_macOS.png?w=656&#x26;fm=avif" alt=""><figcaption><p>macOS 解锁选项</p></figcaption></figure></div>

选中**使用触控 ID 解锁**选项以继续。您的计算机将提示您输入您的指纹。

3、启用后，在解锁界面使用**使用触控 ID 解锁**按钮来解锁您的密码库。

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/MPQwBfgcoTZJvan99sZCZ/e7a2305ffdc24af1fc08adf466463841/mac_unlock_with_touch_id.png?w=431&#x26;fm=avif" alt=""><figcaption><p>使用触控 ID 解锁</p></figcaption></figure></div>

**安全**设置是针对每一个账户设置的，因此如果您想为另一个账户启用生物识别解锁，您需要再次执行这些步骤！

#### 自动启动 Bitwarden <a href="#start-bitwarden-automatically" id="start-bitwarden-automatically"></a>

另一个有用的功能是在启动计算机时始终启动 Bitwarden。要启用此功能，请导航到 **App 设置**部分，然后勾选**登录时自动启动**复选框。

与生物识别不同，此设置适用于所有已登录的账户账户！
{% endtab %}

{% tab title="Linux" icon="linux" %}
### Snap 预安装说明 <a href="#snap-post-installation-instructions" id="snap-post-installation-instructions"></a>

当您登录到应用程序时，Bitwarden Password Manager 桌面 App 使用安全存储来持久保存身份验证令牌。**如果您使用 Snap 安装的桌面 App**，则需要通过以下方式允许 App 访问安全存储：

1. 在所有发行版上，运行命令 `sudo snap connect bitwarden:password-manager-service` 。
2. 如果您已经登录到 Password Manager 桌面 App，请注销所有账户然后重新登录。

### 设置您的偏好设置 <a href="#set-your-preferences" id="set-your-preferences"></a>

要设置您的偏好设置，请从菜单栏中选择**文件** → **设置**。您会注意到三个部分：**安全**、**偏好设置**和 **App 设置**。

{% hint style="success" icon="lightbulb" %}
**安全**和**偏好设置**适用于[活动账户](getting-started-desktop.md#add-a-second-account)，应为每个账户单独设置。**App 设置**适用于所有账户。
{% endhint %}

#### 使用生物识别解锁 <a href="#unlock-with-biometrics" id="unlock-with-biometrics"></a>

桌面 App 最受欢迎的设置之一是[使用生物识别解锁](../../account/log-in-and-unlock/more-log-in-unlock-methods/unlocking-with-biometrics.md)，它允许无缝访问您的桌面 App。支持来自 `AppImage`、`Deb` 和 `.rpm` 软件包类型的 Bitwarden 桌面 App。此外，请确认您的系统有 polkit 代理和机密服务（如 GNOME-Keyring）。要启用生物识别解锁：

1、在您的计算机上启用系统身份验证。

2、在 Bitwarden 桌面 App 的**安全**部分，如果您的计算机支持并启用了系统身份验证，则会出现**使用系统身份验证解锁**选项：

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/2AMdLd9zqVZwkDMfS1ZW00/110ef66157f378b7c84748710d0ffd2c/unlock_options_linux.png?w=654&#x26;fm=avif" alt=""><figcaption><p>使用系统身份验证解锁</p></figcaption></figure></div>

选中**使用系统身份验证解锁**选项以继续。您的计算机将提示您输入您的验证。

3、启用后，在解锁界面使用**使用系统身份验证解锁**按钮来解锁您的密码库。

<div align="left" data-with-frame="true"><figure><img src="https://bitwarden.com/assets/6UIFh90LrxZzgrbacuMw3o/ef9b39a24775d098f1ad9825094206f0/Aug_15_Screenshot_from_Bitwarden__1_.png?w=432&#x26;fm=avif" alt=""><figcaption><p>使用系统身份验证解锁密码库</p></figcaption></figure></div>

**安全**设置是针对每一个账户设置的，因此如果您想为另一个账户启用生物识别解锁，您需要再次执行这些步骤！

#### 自动启动 Bitwarden <a href="#start-bitwarden-automatically" id="start-bitwarden-automatically"></a>

另一个有用的功能是在启动计算机时始终启动 Bitwarden。要启用此功能，请导航到 **App 设置**部分并勾选**登录时自动启动**复选框。

与生物识别不同，此设置适用于所有已登录的账户！
{% endtab %}
{% endtabs %}
