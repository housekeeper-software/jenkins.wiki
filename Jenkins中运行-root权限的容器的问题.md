# 问题
~~~
有许多工程通过容器以root权限编译输出到源码目录，导致源码更新的时候不能删除这些文件。
~~~

# 解决方案
~~~
docker run -dit --user=106:112 
我们指定jenkins用户和jenkins组的权限启动容器，这个设置会覆盖容器内部的用户权限。如果容器中以root运行，那么此刻root用户映射为
主机上的jenkins用户。
可以通过 id jenkins，查找jenkins用户的uid,gid
此方案对android编译容器不好用，android中的gradle需要动态更新sdk等内容，如果权限过低，则没法更新。
因而我们重置输出目录到主机的另外一个位置。不要放在源码目录即可。
~~~