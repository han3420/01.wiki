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
![](https://lh3.googleusercontent.com/Fegb_rGto1bb-XIeX1ppK3OlDE5vWI4_u-Yq-bmFm0hMlCsfxP402I_8_P9eM5-7IWvn7f8mcaUrUnuqWJOpISDvRXaTa---koGBzFfzkJKgzNFqpYshtLlWYXilz_L2U9IIRvOkZ6zeFteXj-ta5JC4X290QA7e9FgDnuhlwjMN8TtXoNuktZhtBYpgxJl0D16mMnWcvJES9KjFIsfKvJ3B9iyK6t-f2NI1BbjfpOUqPBB4BaI5MP7xipK88_RLFxgDWzpaY6g7_rDJK1P2BwUodXAfd1dvvm4k5_2FNhqdmQoSedUhI1_scH4heTY2VPqxkVJknWn3P-hxGYCAYk-XnDmZyiCqkZKSuqxNZHjn1RC_mi9ufodn8wQjXTRiacrY6gXjotvDNxcZ3EnmwJjjZ6ul7X0dVgq3XwYY29NyqHsXtcYtRZ-X_hmQ4aL86zJEWxs3ik1z9p0NaKBRqt07_Hi5o5lL6COoszrsYL9rA2_oLE4mJ4_jimL8JffW54pcTW5j38nC6yaDxmuVqZaPqRKfqqDL0R8KNWdh3DETf8Aq0ue17S6TcMZ97dk9o-s5NYCiiHv0-Bl2-GLyJjrALJX0eBoogOFBfNk=w1888-h930-no)
第十步：打开outline客户端 粘贴key 实现科学上网
