~~~
node{
    def SRCDIR = env.JENKINS_HOME + '/workspace/ssc_server_code_download'
    stage("prepare"){
        sh '''
            del_container(){
                m=$(docker ps --filter="name=${1}" -q | xargs)
                [[ -n $m ]] && docker stop $m

                i=$(docker ps -a --filter="name=$1" -q | xargs)
                [[ -n $i ]] && docker rm $i  
            }
           
            name=ssc_third_party_build
            del_container $name || true
        '''
    }
    stage("build"){
        sh """
            docker run -dit -v ${SRCDIR}:/data --name ssc_third_party_build cdev:v1
            docker exec ssc_third_party_build /bin/bash -c "source /etc/bashrc && chmod -R +x /data/source/server/third_party_build/linux/ && cd /data/source/server/third_party_build/linux && ./build-all.sh"
            docker stop ssc_third_party_build
            docker rm ssc_third_party_build
        """
    }
}
~~~