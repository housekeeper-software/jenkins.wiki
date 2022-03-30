~~~
node{
    def SRCDIR = env.JENKINS_HOME + '/workspace/rv1109_code_download'
    def VERSION = sh(script: "cat ${SRCDIR}/svnversion", returnStdout: true)

    stage("prepare"){
        sh """
            mkdir -p packet
        """  
    }

 
    stage("pack res"){
        sh """
            rm -f temp
            cp -r ${SRCDIR}/source/intercom/build/desktop/outdoor/meta/${channel}/res temp
            cd temp
            find . -type d -name ".svn" |xargs rm -rf
            tar zcvf ../packet/rv1109_res_${channel}_1.0.0.${VERSION}.tar.gz .
        """
    }
    
}
~~~