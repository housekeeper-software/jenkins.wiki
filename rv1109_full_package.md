channel = jingxi
~~~
node{
    def SRCDIR = env.JENKINS_HOME + '/workspace/jingxi_code_update'
    def OUTPUT = env.JENKINS_HOME + '/build/rv1109/dist'
    def VERSION = sh(script: "cat ${SRCDIR}/svnversion", returnStdout: true)

    stage("pack app"){
        sh """
            mkdir -p ${OUTPUT}
            rm -rf temp
            mkdir temp
            mkdir temp/bin
            mkdir temp/lib
            mkdir temp/res
            cd temp
            cp -r ${SRCDIR}/build/rv1109/. ./bin
            cp -r ${SRCDIR}/source/third_party_build/rv1109/dist/lib/. ./lib
            cp -r ${SRCDIR}/source/intercom/build/desktop/outdoor/meta/${channel}/res/. ./res
 
            find . -type d -name ".svn" |xargs rm -rf
            tar zcvf ${OUTPUT}/linux_rv1109_app_1.0.0.${VERSION}.tar.gz .
        """
    }
}
~~~