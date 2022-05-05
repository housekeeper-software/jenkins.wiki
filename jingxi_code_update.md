~~~
node{
    stage("code download"){
        def ret = checkout([$class: 'SubversionSCM', 
            additionalCredentials: [], 
            excludedCommitMessages: '', 
            excludedRegions: '', 
            excludedRevprop: '', 
            excludedUsers: '', 
            filterChangelog: false, 
            ignoreDirPropChanges: false, 
            includedRegions: '', 
            locations: [[cancelProcessOnExternalsFail: true, credentialsId: 'jingxi_svn', depthOption: 'infinity', ignoreExternalsOption: true, local: './source', remote: 'https://xxxx:6212/svn/smartlife/source/hw/trunk/project/jingxi@HEAD']], quietOperation: true, workspaceUpdater: [$class: 'UpdateUpdater']])
        version = ret['SVN_REVISION']
        writeFile file: 'svnversion', text: version
    }
}
~~~