Welcome to the 3xui-install-scripts wiki!
# 3x-ui 安装脚本使用说明

以下是用于安装 3x-ui 面板并配置 SSL 证书的一键脚本。此脚本包括安装必要的依赖、执行 3x-ui 安装和配置 cron 任务。

## 使用脚本

运行以下命令来安装 3x-ui 面板和配置 SSL 证书：
```bash
curl -Ls https://raw.githubusercontent.com/blackone520/3xui-install-scripts/master/install_xui_with_cron.sh | bash

脚本功能
安装 cron 服务：自动安装 cron 服务并启动。

安装 acme.sh：用于生成 SSL 证书。

安装 3x-ui 面板：下载并执行 3x-ui 面板安装命令。

设置每月定时重启：每月 1 号自动重启虚拟机。

重置出站流量：重置虚拟机的出站流量计数器。

常见问题
问题 1：如何重新执行安装脚本？
如果安装过程出现问题，可以使用以下命令重新执行安装脚本：
~/.acme.sh/acme.sh --version

问题 2：如何验证是否安装成功？
执行以下命令，检查 acme.sh 和 3x-ui 是否安装成功：
~/.acme.sh/acme.sh --version

#### 5. 保存并提交修改

完成编辑后，在页面底部，你会看到 **"Save Page"** 按钮。点击 **Save Page** 按钮来保存你的更改。

#### 6. 生成和使用脚本链接

你可以通过以下链接直接访问和使用你上传的脚本：

```bash
curl -Ls https://raw.githubusercontent.com/blackone520/3xui-install-scripts/master/install_xui_with_cron.sh | bash

才能继续执行 x-ui 面板的安装或证书申请步骤，执行X-UI命令（申请SSL证书，绑定域名，需关闭小云朵）
   默认随机端口--N-指定端口8443---默认80（防火墙需提前放开）--Y--Y--