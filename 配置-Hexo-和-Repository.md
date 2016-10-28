在本地安装完 Hexo 以后，配置 _config.yml 文件，尤其要配置好 Deploy 的方式。

> Hexo 可选的 Deploy 方式有 Git 部署，ftp 部署，部署到 Heroku 等。

# 使用 Git 部署
如果你要使用 Git 部署的方式，请注意 DaoCloud、Flows.CI 仅支持 SSH 的方式连接你的 Repository。
参考 Coding 或者 Github 的文档，在本地生成属于你的一对 SSH Key ，将公钥命名为 id_rsa.pub ，私钥命名为 id_rsa 。

> [Coding 的关于 SSH 的文档](https://coding.net/help/doc/git/ssh-key.html)

- 配置你的 ssh.config 文件，以便 DaoCloud 能够连接到 Git。

> 现成的 Github 和 Coding 的 SSH.config 文件可以在 branch:SSH-config 里下载。 

- 将你的公钥部署在Github 或者 Coding 账户上。
- 在 Hexo 文件夹下新建一个 .daocloud 文件夹。

> Windows 不允许创建名字以 **.** 开头的文件夹，这时请使用 Git Bash 的 `mkdir` 指令创建该文件夹。
