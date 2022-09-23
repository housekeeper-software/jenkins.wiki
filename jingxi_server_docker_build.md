# 编译脚本
~~~
node{
    def THIRD_PARTY = env.JENKINS_HOME + '/workspace/ssc_code_update'
    def SRCDIR = env.JENKINS_HOME + '/workspace/jingxi_code_update'
    stage("build"){
        sh"""
            rm -rf lib
            rm -rf bin
            mkdir lib
            mkdir bin
            cp ${THIRD_PARTY}/source/server/third_party_build/linux/dist/lib/* ./lib
            cp ${SRCDIR}/source/server/build/* ./bin
            cp -r ${SRCDIR}/source/server/docker/transit/* .
            
            docker build -t registry.cn-shanghai.aliyuncs.com/smartlife-docker/transit:latest .
        """
    }
    stage("upload"){
        sh'''
            docker login -u x -p y registry.cn-shanghai.aliyuncs.com
            docker push registry.cn-shanghai.aliyuncs.com/smartlife-docker/transit:latest
        '''
    }
}
~~~