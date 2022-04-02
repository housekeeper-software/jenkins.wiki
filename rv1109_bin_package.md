~~~
node{
    def SRCDIR = env.JENKINS_HOME + '/workspace/jingxi_code_update'
    def OUTPUT = env.JENKINS_HOME + '/build/rv1109/dist'
    def VERSION = sh(script: "cat ${SRCDIR}/svnversion", returnStdout: true)

    stage("pack app"){
        sh """
            rm -rf temp
            cp -r ${SRCDIR}/rv1109/build temp
            cd temp
            find . -type d -name ".svn" |xargs rm -rf
            tar zcvf ${OUTPUT}/rv1109_bin_1.0.0.${VERSION}.tar.gz .
        """
    }
}
~~~