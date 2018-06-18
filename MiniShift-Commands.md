## Start, Stop and Delete Minishift VM
    $minishift start
    $minishift stop
    $minishift delete
## Access docker containers via Minishift
    $minishift ssh -- docker ps

## Minishift Docker daemon
Access Docker daemon directly without specifying minishift command every time
```
$ minishift docker-env
<Excute output of above command> 
```

## Stop and Start Jenkins in mac OS X
 ```
 //start Jenkins Server
 $sudo launchctl load /Library/LaunchDaemons/org.jenkins-ci.plist

 // Stop Jenkins Server
 #sudo launchctl unload /Library/LaunchDaemons/org.jenkins-ci.plist
```