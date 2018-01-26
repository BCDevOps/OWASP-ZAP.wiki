## Jenkins Example Pipeline to run a ZAP test:
```
//See https://github.com/jenkinsci/kubernetes-plugin
podTemplate(label: 'owasp-zap', name: 'owasp-zap', serviceAccount: 'jenkins', cloud: 'openshift', containers: [
  containerTemplate(
    name: 'jnlp',
    image: '172.50.0.2:5000/openshift/jenkins-slave-zap',
    resourceRequestCpu: '500m',
    resourceLimitCpu: '1000m',
    resourceRequestMemory: '3Gi',
    resourceLimitMemory: '4Gi',
    workingDir: '/tmp',
    command: '',
    args: '${computer.jnlpmac} ${computer.name}'
  )
]) {
     node('owasp-zap') {
       stage('Scan Web Application') {
         dir('/zap') {
                def retVal = sh returnStatus: true, script: '/zap/zap-baseline.py -r baseline.html -t http://platform-dev.pathfinder.gov.bc.ca/'
                publishHTML([allowMissing: false, alwaysLinkToLastBuild: false, keepAll: true, reportDir: '/zap/wrk', reportFiles: 'baseline.html', reportName: 'ZAP Baseline Scan', reportTitles: 'ZAP Baseline Scan'])
                echo "Return value is: ${retVal}"
         }
       }
     }
}
```

## Notes:
* Requires the Publish HTML Plugin to be installed in JENKINS in order to publish the results in Jenkins.
* Reports don't display 'nicely': Jenkins by default restricts what webpages are allowed to do. To relax these restrictions see https://wiki.jenkins.io/display/JENKINS/Configuring+Content+Security+Policy. One can pass the "-Dhudson.model.DirectoryBrowserSupport.CSP=" setting via environment variable. Example: Var-Name: JAVA_OPTS value: -XX:MaxMetaspaceSize=512m -Dhudson.model.DirectoryBrowserSupport.CSP=
