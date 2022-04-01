~~~
多渠道打包，默认为jingxi，标准版本
如有定制版，提供不同的channel
~~~
~~~
node{
    def SRCDIR = env.JENKINS_HOME + '/workspace/rv1109_code_download'
    def OUTPUT = env.JENKINS_HOME + '/build/rv1109/dist'    
    def VERSION = sh(script: "cat ${SRCDIR}/svnversion", returnStdout: true)

    stage("pack res"){
        sh """
            mkdir -p ${OUTPUT}
            rm -rf temp
            cp -r ${SRCDIR}/source/intercom/build/desktop/outdoor/meta/${channel}/res temp
            cd temp
            find . -type d -name ".svn" |xargs rm -rf
            tar zcvf ${OUTPUT}/rv1109_res_${channel}_1.0.0.${VERSION}.tar.gz .
        """
    }
}
~~~