~~~
node{
    def SRCDIR = env.JENKINS_HOME + '/workspace/rv1109_code_download'
    def VERSION = sh(script: "cat ${SRCDIR}/svnversion", returnStdout: true)

    stage("prepare"){
        sh """
            mkdir -p packet
        """  
    }

    stage("pack third_party"){
        sh """
            rm -f temp
            cp -r ${SRCDIR}/source/third_party_build/rv1109/dist/lib temp
            cd temp
            find . -type d -name ".svn" |xargs rm -rf
            tar zcvf ../packet/rv1109_lib_1.0.0.${VERSION}_install.tar.gz .
        """
    }
    stage("pack app"){
        sh """
            rm -f temp
            cp -r ${SRCDIR}/build temp
            cd temp
            find . -type d -name ".svn" |xargs rm -rf
            tar zcvf ../packet/rv1109_bin_1.0.0.${VERSION}.tar.gz .
        """
    }
}
~~~