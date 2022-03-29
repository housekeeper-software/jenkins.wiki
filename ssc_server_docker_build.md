# 编译脚本
~~~
node{
    def SRCDIR = env.JENKINS_HOME + '/workspace/ssc_server_code_download'
 
    stage("build"){
        sh """
            rm -rf lib
            rm -rf bin
            mkdir lib
            mkdir bin
            cp ${SRCDIR}/source/server/third_party_build/linux/dist/lib/* ./lib
            cp ${SRCDIR}/source/server/build/* ./bin
            cp ${SRCDIR}/source/server/docker/server_image/dockerfile .
  
            docker build -t registry.cn-shanghai.aliyuncs.com/smartlife-docker/coocare_release:latest .
        """
    }
    stage("upload"){
        sh'''
            docker login -u jingxi@starsoftcomm.com -p Jx5100061000 registry.cn-shanghai.aliyuncs.com
            docker push registry.cn-shanghai.aliyuncs.com/smartlife-docker/coocare_release:latest
        '''
    }
}
~~~

# dockerfile
~~~
FROM centos:7
USER root

RUN yum install -y centos-release-scl-rh && \
	yum install -y devtoolset-7-libatomic-devel && \
	yum -y clean all && \
	rm -rf /var/cache

	
WORKDIR /app
COPY lib /app/lib
COPY bin /app

ENV LIBDIR /app/lib
ENV LD_LIBRARY_PATH ${LD_LIBRARY_PATH:+$LD_LIBRARY_PATH:}$LIBDIR
~~~
