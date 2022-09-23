# 编译脚本
~~~
def buildimage(String srcdir,String name){
    sh """
        cd build
        mkdir ${name}
        cd ${name}
        mkdir lib
        mkdir bin
        cp ${srcdir}/source/server/third_party_build/linux/dist/lib/* lib
        cp ${srcdir}/source/server/build/${name} bin/${name}
        cp -r ${srcdir}/source/server/docker/${name}/* .
        docker build -t registry.cn-shanghai.aliyuncs.com/smartlife-docker/${name}:latest .
        cd ..
        cd ..
    """
}

node{
    def SRCDIR = env.JENKINS_HOME + '/workspace/ssc_code_update'

    stage("build"){
        sh ''' rm -rf build && mkdir build'''
        buildimage(SRCDIR,"servicecenter")
        buildimage(SRCDIR,"usercenter")
        buildimage(SRCDIR,"messageroute")
        buildimage(SRCDIR,"relayserver")
        buildimage(SRCDIR,"engineerproxy")
        buildimage(SRCDIR,"coocare_tester")
        buildimage(SRCDIR,"rabbit_tester")
    }
       
    stage("upload"){
        sh'''
            docker login -u user -p password registry.cn-shanghai.aliyuncs.com
            modules="servicecenter usercenter messageroute relayserver engineerproxy coocare_tester rabbit_tester"
            for m in ${modules}
            do
                docker push registry.cn-shanghai.aliyuncs.com/smartlife-docker/${m}:latest
            done
        '''
    }
}
~~~
