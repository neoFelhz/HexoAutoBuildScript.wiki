在本地安装完 Hexo 以后，配置 _config.yml 文件，尤其要配置好 Deploy 的方式。

> Hexo 可选的 Deploy 方式有 Git 部署，ftp 部署，部署到 Heroku 等。

# 使用 Git 部署
如果你要使用 Git 部署的方式，请注意 DaoCloud 仅支持 SSH 。
参考 Coding 或者 Github 的文档，在本地生成属于你的一对 SSH Key ，将公钥命名为 id_rsa.pub ，私钥命名为 id_rsa 。