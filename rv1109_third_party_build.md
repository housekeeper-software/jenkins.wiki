~~~
node{
    def SRCDIR = env.JENKINS_HOME + '/workspace/rv1109_code_download'
    def OUTPUT = env.JENKINS_HOME + '/build/rv1109/dev'
    def VERSION = sh(script: "cat ${SRCDIR}/svnversion", returnStdout: true)
    
    stage("prepare"){
        sh '''#!/bin/bash
            del_container(){
                m=$(docker ps --filter="name=$1" -q | xargs)
                [[ -n $m ]] && docker stop $m

                i=$(docker ps -a --filter="name=$1" -q | xargs)
                [[ -n $i ]] && docker rm $i  
            }
            name=rv1109_third_party_build
            del_container $name || true
        '''
    }
    stage("build"){
       sh """
            docker run -dit -v ${SRCDIR}:/data --name rv1109_third_party_build rv1109:v1
            docker exec rv1109_third_party_build /bin/bash -c "source /etc/profile && chmod -R +x /data/source/third_party_build/rv1109/ && cd /data/source/third_party_build/rv1109 && ./build-all.sh"
            docker stop rv1109_third_party_build
            docker rm rv1109_third_party_build
        """
    }
    stage("deploy"){
        sh """
            mkdir -p dist
            mkdir -p ${OUTPUT}
            
            cd ${SRCDIR}/source/third_party_build/rv1109
            ./dist-header.sh ${env.WORKSPACE}/dist/include
            ./dist-lib.sh ${env.WORKSPACE}/dist/lib
            cd ${env.WORKSPACE}/dist
            find . -type d -name ".svn" |xargs rm -rf
            tar zcvf ${OUTPUT}/rv1109_third_party_for_dev_1.0.0.${VERSION}.tar.gz .
            cd ..
            rm -rf dist
            cp ${SRCDIR}/source/third_party_build/rv1109/python/python_dev.tar.gz ${OUTPUT}/python_dev.tar.gz
            cp ${SRCDIR}/source/third_party_build/rv1109/python/python.tar.gz ${OUTPUT}/python.tar.gz
        """
    }
}
~~~