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
            docker login -u userid -p password registry.cn-shanghai.aliyuncs.com
            docker push registry.cn-shanghai.aliyuncs.com/smartlife-docker/transit_release:latest
        '''
    }
}
~~~
# 镜像打包
~~~
FROM debian:10
USER root

RUN apt-get update \
	&& apt-get install -y libatomic1 \
	&& apt-get -y clean


WORKDIR /app
COPY lib /app/lib
COPY bin /app

ENV LIBDIR /app/lib
ENV LD_LIBRARY_PATH ${LD_LIBRARY_PATH:+$LD_LIBRARY_PATH:}$LIBDIR
~~~