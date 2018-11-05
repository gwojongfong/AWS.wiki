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



=========================================================================================================
EFS examples

Hello,

Thank you for activating Amazon Elastic File System (EFS) service. We would like to help you get started to make your experience with EFS better. We have put together few notes, getting started resources which we think will be useful as you familiarize yourself with this product.

Creating your first Elastic File System:
Getting Started: https://docs.aws.amazon.com/efs/latest/ug/gs-step-two-create-efs-resources.html

A few How-Tos which will help you setup your EFS environment initially:
Creating Mount Targets: https://docs.aws.amazon.com/efs/latest/ug/accessing-fs.html

Mounting Your File Systems: https://docs.aws.amazon.com/efs/latest/ug/gs-step-three-connect-to-ec2-instance.html

List of Walkthroughs that includes AWS CLI, Apache and User directories: https://docs.aws.amazon.com/efs/latest/ug/walkthroughs.html

After getting your EFS setup check out these other available resources:
Mount your file systems automatically on boot: http://docs.aws.amazon.com/efs/latest/ug/mount-fs-auto-mount-onreboot.html

Monitoring your file systems with CloudWatch Metrics: http://docs.aws.amazon.com/efs/latest/ug/monitoring-cloudwatch.html

Troubleshooting EFS in detail: http://docs.aws.amazon.com/efs/latest/ug/troubleshooting.html

We hope these resources will answer your questions and help you get started using Amazon Elastic File System. If you have additional questions or concerns, please reach out to us on the AWS EFS forum: https://forums.aws.amazon.com/forum.jspa?forumID=222

For Premium Support subscribers, please open a support case: https://console.aws.amazon.com/support/home?#/case/create

Regards,
Amazon Web Services

Amazon Web Services, Inc. is a subsidiary of Amazon.com, Inc. Amazon.com is a registered trademark of Amazon.com, Inc. This message was produced and distributed by Amazon Web Services Inc., 410 Terry Ave. North, Seattle, WA 98109-5210
