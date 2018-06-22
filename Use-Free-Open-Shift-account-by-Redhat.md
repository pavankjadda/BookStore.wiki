### Using Open Shift account by Redhat to deploy the application through Jenkins
1. Go to https://manage.openshift.com/ signup/signin to your account
2. Create new project after logging in
3. Follow instructions from Open Shift [documentation](https://docs.openshift.com/dedicated/cli_reference/get_started_cli.html#installing-the-cli) to download **oc** cli tool. Usually, you can access it from your [console](https://console.starter-ca-central-1.openshift.com/console/command-line)
4. Download it and move the file to **/usr/local/bin** directory in macOS or add the path to **Path variable** in windows or 
5. Go to your console page (looks like this https://console.starter-ca-central-1.openshift.com/console/command-line) and use the command given for logging in (`oc login https://api.starter-ca-central-1.openshift.com --token=<hidden>`)