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
           
            name=ssc_server_build
            delimage $name || true
        '''
    }
    stage("build"){
        sh """
            docker run -dit -v ${env.JENKINS_HOME}/workspace/ssc_server_code_download:/data --name ssc_server_build cdev:v1
            docker exec ssc_server_build /bin/bash -c "source /etc/bashrc && chmod +x /data/source/server/linux/coocare_build.sh && cd /data/source/server/linux && ./coocare_build.sh /data/source/server/third_party_build/linux/dist /data/source/server/build"
            docker stop ssc_server_build
            docker rm ssc_server_build
        """
    }
}
~~~