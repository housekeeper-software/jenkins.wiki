~~~
node{
    def SRCDIR = env.JENKINS_HOME + '/workspace/rv1109_code_download'
    stage("prepare"){
        sh '''#!/bin/bash
            del_container(){
                m=$(docker ps --filter="name=$1" -q | xargs)
                [[ -n $m ]] && docker stop $m

                i=$(docker ps -a --filter="name=$1" -q | xargs)
                [[ -n $i ]] && docker rm $i  
            }
           
            name=rv1109_app_build
            del_container $name || true
        '''
    }
    stage("build"){
        sh """
            rm -rf ${SRCDIR}/build
            docker run -dit -v ${SRCDIR}:/data --name rv1109_app_build rv1109:v1
            docker exec rv1109_app_build /bin/bash -c "source /etc/profile && chmod +x /data/source/intercom/build/desktop/rv1109/outdoor_build.sh && cd /data/source/intercom/build/desktop/rv1109 && ./outdoor_build.sh /data/source/third_party_build/rv1109/dist /data/build"
            docker stop rv1109_app_build
            docker rm rv1109_app_build
        """
    }
}
~~~