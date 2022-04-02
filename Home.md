# jenkins
~~~
将 jenkins 用户添加到 docker 用户组, 否则，没法调用docker命令
sudo usermod -a -G docker jenkins
~~~
# 代码更新  
~~~
目前只有两个仓库：
ssc_code_update:软通仓库
jingxi_code_update:京希仓库
每次构建之前，需要考虑是否需要更新代码，一般来说，这是必须的，否则构建没有意义。
代码只更新一次，其他的工程只是根据这个版本的代码构建打包
~~~
# ssc server 打包  
~~~
ssc 服务器包含一组即时通讯的组件，步骤如下：
1. 如果第三方库更新了，需要执行 ssc_third_party_build
2. 编译服务器程序， ssc_server_build
3. 发布镜像： ssc_server_docker_build
~~~

# jingxi server 打包
~~~
这里是门禁通讯服务器，依赖ssc_third_party_build
1. 如果第三方库变更，先执行 ssc_third_party_build
2. 执行 jingxi_intercom_server_build，编译二进制
3. 执行jingxi_server_docker_build ，发布镜像
~~~

# android SDK 打包
~~~
这是门禁Android sdk 编译
1.如果第三方库更变，先执行 android_third_party_build
2.执行 android_sdk_4_build，编译sdk
~~~

# rv1109室外机版本编译
~~~
1. 如果第三方库变更，rv1109_third_party_build
2. 编译主程序以及相关动态库： rv1109_app_build
3. 主程序打包： rv1109_bin_package
4. 第三方库打包： rv1109_lib_package
4. 资源打包，rv1109_res_package， 这里是需要提供编译参数，对应与svn上的目录。默认为jingxi,表示是标准版本资源
5. 打包程序在共享目录输出python.dev.tar.gz,和 python.tar.gz，前者用于开发，后者用于生产环境，需要安装到固件中
~~~

# 镜像制作  
~~~
这个目录下的几个镜像制作脚本，是用于自动构建环境的编译。目前有： 
linux, android, rv1109
其他的服务器镜像脚本，都在svn上。
~~~
