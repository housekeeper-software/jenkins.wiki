# 编译脚本
~~~
node{
    def THIRD_PARTY = env.JENKINS_HOME + '/workspace/ssc_server_code_download'
    def SOURCE = env.JENKINS_HOME + '/workspace/jingxi_intercom_server_build'
    stage("build"){
        sh"""
            rm -rf lib
            rm -rf bin
            mkdir lib
            mkdir bin
            cp ${THIRD_PARTY}/source/server/third_party_build/linux/dist/lib/* ./lib
            cp ${SOURCE}/source/build/* ./bin
            cp ${SOURCE}/source/docker/dockerfile .
            
            docker build -t registry.cn-shanghai.aliyuncs.com/smartlife-docker/transit_release:latest .
        """
    }
    stage("upload"){
        sh'''
            docker login -u jingxi@starsoftcomm.com -p Jx5100061000 registry.cn-shanghai.aliyuncs.com
            docker push registry.cn-shanghai.aliyuncs.com/smartlife-docker/transit_release:latest
        '''
    }
}
~~~

# dockerfile
~~~
FROM centos:7
USER root

#RUN yum install -y gdb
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