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