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
            locations: [[cancelProcessOnExternalsFail: true, credentialsId: 'ssc_svn', depthOption: 'infinity', ignoreExternalsOption: true, local: './source', remote: 'https://xxx/svn/CooCare/ncc/client/comm/v2@HEAD']],
            quietOperation: true, 
            workspaceUpdater: [$class: 'UpdateUpdater']])
        version = ret['SVN_REVISION']
        writeFile file: 'svnversion', text: version
    }
}
~~~