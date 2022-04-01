~~~
def copyOutput(String srcDir,String projName) {
    sh """
        mkdir -p ./android/${projName}
        find ${srcDir}/source/intercom/build/android/${projName}/app/src/main/java/ -name .svn | xargs rm -rf
        cp -r ${srcDir}/source/intercom/build/android/${projName}/app/src/main/java ./android/${projName}
        cp -r ${srcDir}/source/intercom/build/android/${projName}/app/build/intermediates/cmake ./android/${projName}
        """
    }

def compile(String rootDir,String projName){
    sh """
        cd ${rootDir}/source/intercom/build/android/${projName}
        chmod +x gradlew
        rm -rf local.properties
        touch local.properties
        echo "ndk.dir=/opt/android/sdk/ndk/20.1.5948944\nsdk.dir=/opt/android/sdk" > local.properties

        docker exec android_sdk_4_build /bin/bash -c "source /etc/profile && cd /data/source/intercom/build/android/${projName} && ./gradlew compileReleaseSources && ./gradlew compileDebugSources"
    """
}

node{
    def SRCDIR = env.JENKINS_HOME + '/workspace/android_code_download'
    def OUTPUT = env.JENKINS_HOME + '/build/android/intercomsdk'
    def VERSION = sh(script: "cat ${SRCDIR}/svnversion", returnStdout: true)

    stage("stop docker"){
        sh '''#!/bin/bash
            del_container(){
                m=$(docker ps --filter="name=$1" -q | xargs)
                [[ -n $m ]] && docker stop $m

                i=$(docker ps -a --filter="name=$1" -q | xargs)
                [[ -n $i ]] && docker rm $i  
            }
           
            name=android_sdk_4_build
            del_container $name || true
        '''
    }
    stage("copy third_party"){
        sh """
            rm -rf ${SRCDIR}/source/third_party/android-clang
            mkdir -p ${SRCDIR}/source/third_party/android-clang
            cd ${SRCDIR}/source/third_party_build/android
            ./dist-header.sh ${SRCDIR}/source/third_party/android-clang/include
            ./dist-lib.sh ${SRCDIR}/source/third_party/android-clang/jniLibs
        """
    }
    stage("prepare"){
        sh """
            rm -rf ./android
            docker run -dit -v ${SRCDIR}:/data --name android_sdk_4_build android:v1
        """
    }
    
    stage("build intercom"){ 
        compile(SRCDIR,'Intercom')
    }
    
    stage("build server"){
        compile(SRCDIR,'Server')
    }
    
    stage("build outdoor"){        
        compile(SRCDIR,'outdoor')
    }
    
    stage("pack android sdk"){
        copyOutput(SRCDIR,'Intercom')
        copyOutput(SRCDIR,'Server')
        copyOutput(SRCDIR,'outdoor')
        sh """
            mkdir -p ${OUTPUT}
            cd ./android
            find ./ -name *.a | xargs rm -rf
            find . -type d -name ".svn" |xargs rm -rf
            tar zcvf ${OUTPUT}/androidsdk_LicenseVaild_version_4_0_${VERSION}.tar.gz .
        """
    }
    stage("cleanup"){
        sh """
            docker stop android_sdk_4_build
            docker rm android_sdk_4_build
        """  
    }
}
~~~