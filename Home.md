AWS services https://console.aws.amazon.com/console/home?region=us-east-1

Launch a Linux Virtual Machine
https://aws.amazon.com/getting-started/tutorials/launch-a-virtual-machine/

WorkSpaces
https://console.aws.amazon.com/workspaces/home?region=us-east-1#listworkspaces:

========================================================================================================
Connect to it
    In the UI, right-click on the instance, then click Connect.

connect to instance

    Copy the Public DNS field value

    Open a command-line and connect using the rdesktop command:

  $ rdesktop xxx.xxx.xxx.xxx -u Administrator -p password -r clipboard:PRIMARYCLIPBOARD 

  $ rdesktop ec2-54-111-22-333.compute-1.amazonaws.com

  Autoselected keyboard map fr Connection established using SSL.

  WARNING: Remote desktop does not support colour depth 24; falling back to 16

========================================================================================================

AWS Cloud9 Web application example

https://docs.aws.amazon.com/cloud9/latest/user-guide/app-preview.html

https://medium.com/the-n00b-code-chronicles/how-to-deploy-a-node-js-web-app-using-express-in-cloud9-91e73910293f

Share a Running Application over the Internet
https://docs.aws.amazon.com/cloud9/latest/user-guide/app-preview.html#app-preview-share
