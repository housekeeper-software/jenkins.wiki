# 编译脚本
~~~
node{
    stage("prepare"){
        sh '''
            delimage(){
                m=$(docker ps --filter="name=${1}" -q | xargs)
                [[ -n $m ]] && docker stop $m

                i=$(docker ps -a --filter="name=$1" -q | xargs)
                [[ -n $i ]] && docker rm $i  
            }
           
            name=coocare:latest
            delimage $name || true
        '''
    }
    stage("build"){
        sh """
            rm -rf lib
            rm -rf bin
            mkdir lib
            mkdir bin
            cp ${env.JENKINS_HOME}/workspace/ssc_server_code_download/source/server/third_party_build/linux/dist/lib/* ./lib
            cp ${env.JENKINS_HOME}/workspace/ssc_server_code_download/source/server/build/* ./bin
            cp ${env.JENKINS_HOME}/workspace/ssc_server_code_download/source/server/docker/server_image/dockerfile .
  
            docker build -t coocare:latest .
        """
    }
    stage("upload"){
        sh'''
           echo "conitnue"
        '''
    }
}
~~~

# dockerfile
~~~
FROM centos:7
USER root

#RUN yum install -y gdb


WORKDIR /app
COPY lib /app/lib
COPY bin /app

ENV LIBDIR /app/lib
ENV LD_LIBRARY_PATH ${LD_LIBRARY_PATH:+$LD_LIBRARY_PATH:}$LIBDIR



~~~
