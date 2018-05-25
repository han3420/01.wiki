第一步
打开网址一：https://getoutline.org/en/home

第二步：
下载outline服务器和客户端

第三步：
部署vultr服务器

第四步：
下载git bash 地址：https://git-scm.com/downloads

第五步：
复制 代码：
`ssh root@你的服务器地址`
如果此处出现了错误

    @@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
    @ WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED! @
    @@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
    IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
    Someone could be eavesdropping on you right now (man-in-the-middle attack)!
    It is also possible that a host key has just been changed.
    The fingerprint for the RSA key sent by the remote host is
    51:82:00:1c:7e:6f:ac:ac🇩🇪f1:53:08:1c:7d:55:68.
    Please contact your system administrator.
    Add correct host key in /Users/isaacalves/.ssh/known_hosts to get rid of this message.
    Offending RSA key in /Users/isaacalves/.ssh/known_hosts:12
    RSA host key for 104.131.16.158 has changed and you have requested strict checking.
    Host key verification failed.

则 复制
`ssh-keygen -R 你的服务器地址`

第六步：安装docker 粘贴代码：`curl -sS https://get.docker.com/ | sh`

第七步 启动docker 粘贴代码：`service docker start`
关闭防火墙 粘贴代码 `service firewalld stop`

第八步 打开outline manager 复制粘贴代码：
`wget -qO- https://raw.githubusercontent.com/Jigsaw-Code/outline-server/master/src/server_manager/install_scripts/install_server.sh | bash`

第九步：
复制API粘贴到outline manager并连接
![](https://lh3.googleusercontent.com/-Fvx9IIBPDes/WwgR4IAwXrI/AAAAAAAAC9Y/J8vltzENUF4hzPZ8BCxoFxsxrLRe6pMXACL0BGAs/w530-d-h261-n/QQ%25E6%2588%25AA%25E5%259B%25BE20180518192811.jpg)

第十步：打开outline客户端 粘贴key 实现科学上网
