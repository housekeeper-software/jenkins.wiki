# 编译脚本
~~~
def buildimage(String srcdir,String name){
    sh """
        cd build
        mkdir ${name}
        cd ${name}
        mkdir lib
        mkdir bin
        cp ${srcdir}/source/server/third_party_build/linux/dist/lib/* lib
        cp ${srcdir}/source/server/build/${name} bin/${name}
        cp -r ${srcdir}/source/server/docker/${name}/* .
        docker build -t registry.cn-shanghai.aliyuncs.com/smartlife-docker/${name}:latest .
        cd ..
        cd ..
    """
}

node{
    def SRCDIR = env.JENKINS_HOME + '/workspace/ssc_code_update'
    
    stage("build"){
        sh ''' rm -rf build && mkdir build'''
        buildimage(SRCDIR,"servicecenter")
        buildimage(SRCDIR,"usercenter")
        buildimage(SRCDIR,"messageroute")
        buildimage(SRCDIR,"relayserver")
        buildimage(SRCDIR,"engineerproxy")
        buildimage(SRCDIR,"coocare_tester")
    }
       
    stage("upload"){
        sh'''
            docker login -u xx -p xx registry.cn-shanghai.aliyuncs.com
            modules="servicecenter usercenter messageroute relayserver engineerproxy coocare_tester"
            for m in ${modules}
            do
                docker push registry.cn-shanghai.aliyuncs.com/smartlife-docker/${m}:latest
            done
        '''
    }
}
~~~

# 镜像打包
~~~
FROM debian:10
USER root

ENV DEBIAN_FRONTEND noninteractive
ADD sources.list /etc/apt/sources.list

RUN apt-get update \
	&& apt-get install -y libatomic1 procps \
	&& apt-get -y clean


WORKDIR /app
COPY lib /app/lib
COPY bin/servicecenter /app/servicecenter

ENV LIBDIR /app/lib
ENV LD_LIBRARY_PATH ${LD_LIBRARY_PATH:+$LD_LIBRARY_PATH:}$LIBDIR

CMD ["/app/servicecenter","--conf=/app/etc/conf.json"]
~~~
