~~~
node{
    def SRCDIR = env.JENKINS_HOME + '/workspace/jingxi_code_update'
    def OUTPUT = env.JENKINS_HOME + '/build/ios/intercomsdk'
    def VERSION = sh(script: "cat ${SRCDIR}/svnversion", returnStdout: true).trim()
    def THIRD_PARTY = SRCDIR + '/source/third_party/ios'
    
    stage("build"){
        sh"""
        
        alias nasm=/usr/local/bin/nasm
        alias yasm=/usr/local/bin/yasm
        rm -rf ${THIRD_PARTY}/include
        rm -rf ${THIRD_PARTY}/lib
        
        mkdir -p ${THIRD_PARTY}
        
        mkdir -p ${OUTPUT}
        
        cd ${SRCDIR}/source/third_party_build/ios
        rm -rf build
        chmod -R +x *
        ./build-all.sh
        ./dist-header.sh ${THIRD_PARTY}/include
        ./dist-lib.sh ${THIRD_PARTY}/lib
        tar zcvf ${OUTPUT}/ios_third_party_version_4_0_${VERSION}.tar.gz  ${THIRD_PARTY}
        """
    }
}


~~~