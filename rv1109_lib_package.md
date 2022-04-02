~~~
node{
    def SRCDIR = env.JENKINS_HOME + '/workspace/jingxi_code_update'
    def OUTPUT = env.JENKINS_HOME + '/build/rv1109/dist'
    def VERSION = sh(script: "cat ${SRCDIR}/svnversion", returnStdout: true)

    stage("pack third_party"){
        sh """
            mkdir -p ${OUTPUT}
            rm -rf temp
            cp -r ${SRCDIR}/source/third_party_build/rv1109/dist/lib temp
            cd temp
            find . -type d -name ".svn" |xargs rm -rf
            tar zcvf ${OUTPUT}/rv1109_lib_1.0.0.${VERSION}_install.tar.gz .
        """
    }
}
~~~