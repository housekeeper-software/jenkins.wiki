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
            docker login -u userid -p password registry.cn-shanghai.aliyuncs.com
            docker push registry.cn-shanghai.aliyuncs.com/smartlife-docker/coocare_release:latest
        '''
    }
}
~~~

# dockerfile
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
