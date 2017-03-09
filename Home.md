###Unix-Privesc-checker
在UNIX系统上检测提权向量的shell脚本，它可以在UNIX和Linux系统上运行。寻找配置错误用以为非授权用户提升权限或者访问本地应用。
它被编写为单个shell脚本所以可以很容易上传和执行。它可以被普通用户或者root用户执行。当它发现一个组可写的文件或目录时，如果这个组包有超过一个的非root用户，它只标记一个结果。

> 使用下列命令下载

`Git clone https://github.com/pentestmonkey/unix-privesc-check.git`

> 解压文件，键入以下命令执行

`unix-privesc-check standard`

> 当然你也可以使用以下命令实现同样目的。

`unix-privesc-check detailed`
