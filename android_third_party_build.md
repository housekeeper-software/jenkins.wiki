~~~
参数化编译：
cloud_key: tErnfEBK9gyhSilgN0k2uz2cOpU62zGRIsSPpZrwga81LkZjIifUyGANKdXx0gVSZGEh8DWuSyc=
white_list: Zg2vhkbmTbkAahp/oSCP7e/GC5b36ys1pLdqY8wJr7mWXscAJ6rb4Bxs7ZP/iWM9rAd1nzZomN+z3NFnpoocrYHfsNjjvDHHKJr54Cddg8insTwQpSmP2Q==
包含： com.hachismart.iot.iohapp;com.jingxi.smartlife;com.smartlife.door_manager_application;
~~~
~~~
node{
    def SRCDIR = env.JENKINS_HOME + '/workspace/jingxi_code_update'
    def OUTPUT = env.JENKINS_HOME + '/build/android/intercomsdk'
    def VERSION = sh(script: "cat ${SRCDIR}/svnversion", returnStdout: true)
    
    stage("prepare"){
        sh '''#!/bin/bash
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
            docker exec intercom_third_party_android_build /bin/bash -c "source /etc/profile && chmod -R +x /data/source/third_party_build/android/ && cd /data/source/third_party_build/android && ./build-all.sh"
            docker stop intercom_third_party_android_build
            docker rm intercom_third_party_android_build
        """
    }
    stage("deploy"){
        sh """
            mkdir -p dist
            mkdir -p ${OUTPUT}
            
            cd ${SRCDIR}/source/third_party_build/android
            ./dist-header.sh ${env.WORKSPACE}/dist/include
            ./dist-lib.sh ${env.WORKSPACE}/dist/jniLibs
            
            cd ${env.WORKSPACE}/dist
            find . -type d -name ".svn" |xargs rm -rf
            tar zcvf ${OUTPUT}/android_third_party_for_dev_version_4_0_${VERSION}.tar.gz .
            cd ..
            rm -rf dist
        """
    }
}
~~~