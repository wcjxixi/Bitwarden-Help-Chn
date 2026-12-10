# =关于 Privileged Controls

{% hint style="success" %}
对应的[官方文档地址](https://bitwarden.com/help/about-privileged-controls/)
{% endhint %}

Privileged Controls 可保护您最敏感的共享凭据，例如数据库密码和管理员账户。访问规则控制成员何时以及使用每个凭证的时长，只有在成员满足规则要求并开始访问后才会释放它。为了进一步增强安全性，某些密码还可以被自动轮换，使其在不再需要时失效。Privileged Controls 包含三个主要组件：

* [访问规则](access-rules.md)：对共享文件夹应用特权访问，因此成员必须先请求对项目的访问权限才能查看其凭据。您还可以要求批准、将请求限制在特定 IP 地址，或一次只允许一位成员访问。
* [密码轮换](password-rotation/password-rotation.md)：在目标系统和您的密码库中自动轮换凭据密码，例如在成员访问权限结束后、按设定的计划任务或按需轮换。
* [审计日志](privileged-controls-audit-log.md)：查看何时以及由谁请求、批准和使用凭据，以及密码何时被轮换。

{% hint style="info" %}
Privileged Controls 是对共享文件夹权限的补充。[共享文件夹权限](../admin-console/manage-shared-items/shared-folder/shared-folder-permissions.md)决定谁可以看到某个项目，而 Privileged Controls 决定他&#x4EEC;_&#x4F55;时以及可以访问多长时间_。

Privileged Controls 也不同于[隐藏的自定义字段](../password-manager/your-vault/vault-items/custom-fields.md)，后者会隐藏值，但仍然允许成员自动填充这些值。
{% endhint %}

## 谁可以使用 Privileged Controls <a href="#who-can-use-privileged-controls" id="who-can-use-privileged-controls"></a>

### 为成员分配 Privileged Controls 许可证 <a href="#assign-members-a-privileged-controls-license" id="assign-members-a-privileged-controls-license"></a>

## 设置访问规则 <a href="#set-up-access-rules" id="set-up-access-rules"></a>

## 设置密码轮换 <a href="#set-up-password-rotation" id="set-up-password-rotation"></a>

## 工作原理 <a href="#how-it-works" id="how-it-works"></a>

### 访问规则 <a href="#access-rules" id="access-rules"></a>

### 密码轮换 <a href="#password-rotation" id="password-rotation"></a>
