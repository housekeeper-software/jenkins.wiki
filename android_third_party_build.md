~~~
node{
    def SRCDIR = env.JENKINS_HOME + '/workspace/intercom_android_code_download'
    def VERSION = sh(script: "cat ${SRCDIR}/svnversion", returnStdout: true)
    
    stage("prepare"){
        sh '''
            del_container(){
                m=$(docker ps --filter="name=$1" -q | xargs)
                [[ -n $m ]] && docker stop $m

                i=$(docker ps -a --filter="name=$1" -q | xargs)
                [[ -n $i ]] && docker rm $i  
            }
            name=intercom_third_party_android_build
            del_container $name || true
        '''
    }
    stage("build"){
       sh """
            docker run -dit -v ${SRCDIR}:/data --name intercom_third_party_android_build android:v1
            docker exec intercom_third_party_android_build /bin/bash -c "source /etc/bashrc && chmod -R +x /data/source/third_party_build/android/ && cd /data/source/third_party_build/android && ./build-all.sh"
            docker stop intercom_third_party_android_build
            docker rm intercom_third_party_android_build
        """
    }
    stage("deploy"){
        sh """
            mkdir -p dist
            mkdir -p pack
            
            cd ${SRCDIR}/source/third_party_build/android
            ./dist-header.sh ${env.WORKSPACE}/dist/include
            ./dist-lib.sh ${env.WORKSPACE}/dist/jniLibs
            cd ${env.WORKSPACE}
    
            tar zcvf ./pack/android_third_party_version_4_0_${VERSION}.tar.gz dist
            rm -rf dist
        """
    }
}
~~~