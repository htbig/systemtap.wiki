Welcome to the systemtap wiki!
## systemtap使用
```
遇到用户删除的类似问题，首先想到/etc/passed会被修改，所以思路应该是谁动了/etc/passwd，可能会是userdel或者deluser或者有人直接vim打开/etc/passed进行修改，所以就要追踪这个动作，有个systemtap的跟踪工具可以用，本人在centos的机器已经做了一遍实验，步骤：
```
1. 安装systemtap:yum install systemtap

2. 安装kernel-debuginfo:debuginfo-install kernel-3.10.0-693.5.2.el7.x86_64,如果这一步提示debuginfo-install命令找不到，先安装：yum install /usr/bin/debuginfo-install

3. 接下来就是写systemtap脚本，https://sourceware.org/systemtap/examples/有各种实例
```
现在是想追踪/etc/passwd的修改情况，这个网页上有类似的脚本，内容如下：

probe begin
{
    printf("%6s %6s %6s %16s %4s %s\n","PPID", "UID", "PID", "COMM", "FD", "PATH");
}

probe nd_syscall.open.return
{
    /* trace on return to ensure the pathname has faulted in */
    printf("%6d %6d %6d %16s %4d %s\n",ppid(),  uid(), pid(), execname(),
        returnval(), user_string(@entry(pointer_arg(1)), "-"));
}
暂且命名为test.stp，这个时候我们执行stap test.stp|grep "/etc/passwd"就可以看到这个文件被什么进程修改，该进程父进程多少，该进程名字是什么等信息。
```
```
所以有了这个工具，我们之前用户莫名其妙被删除的问题就很清楚了
```