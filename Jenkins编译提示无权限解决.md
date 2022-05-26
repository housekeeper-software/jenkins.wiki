# 编译时显示无权限删除某些文件和目录
~~~
#将jenkins用户添加到root组
gpasswd -a root jenkins

#改变Jenkins工作目录的权限
chown -R jenkins:jenkins /var/lib/jenkins

chown -R jenkins:jenkins /var/cache/jenkins

chown -R jenkins:jenkins /var/log/jenkins

#重启jenkins服务
service jenkins restart
~~~

# 本质的原因
~~~
jenkins 中调用 docker 编译二进制，docker 默认以 root运行，生成的二进制在主机中，但是权限是root用户，  
而jenkins无法删除。  
我们修改脚本，在容器中删除历史文件
~~~