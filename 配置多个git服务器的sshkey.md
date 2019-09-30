1. 打开Git Bash，进入用户主目录： 
    ```
    $ cd
    ``` 
1. 创建某个git服务器的SSH Key：
    ```
    $ ssh-keygen -t rsa -C "xxx@yyy.com"
    ```
    其中，xxx@yyy.com为你在该git服务器上的用户的邮件地址。

    当提示输入key文件名称时，输入：id_rsa_github。id_rsa是默认名称，后面的“github”为该git服务器的名称，可以随便指定，能区分不同的git服务器即可。

    上述命令执行完成后，当前目录下生成了id_rsa_github（私钥）和id_rsa_github.pub（公钥）两个文件。

1. 将这两个文件移动到用户主目录下的.ssh目录下：
    ```
    $ mv id_rsa_* .ssh/
    ```
1. 在.ssh目录下新建config文件（或者打开已存在文件，追加以下内容）：
    ```
    Host github.com
    HostName github.com
    User git
    IdentityFile C:/Users/zhaoguojiong/.ssh/id_rsa_github
    ```
    每个git服务器的ssh key，都需要配置上述一段内容。

    其中，Host和HostName为该git服务器的域名，User保持“git”不变，IdentityFile为上面生成的key文件名称

1. 登录git服务器，找到输入SSH Keys公钥的页面，将id_rsa_github.pub文件中的内容拷贝、粘贴到该页面中。

1. 测试ssh key是否配通：
    ```
    $ ssh -T github.com
    ```
    其中“github.com”即为上面config文件中配置的Host。

1. 之后，克隆Git项目时，即可使用ssh方式：
    ```
    $ git clone git@github.com:zhaoguojiong/jrepo.git
    ```
