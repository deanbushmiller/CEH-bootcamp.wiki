Fastest lab that you own
<br>30 minutes for 5 base images
<br>Requires AWS account
<br>Login as root - due to subscription requirement
<br>Build up your attackers, victims, and a snort box from AWS marketplace subscriptions.
<br>Pick a region that has no production workloads so you can /pause/shutdown/kill them all in one click
<br>Build base lab network:
<br>single subnet VPC
<br>set of network rules that allows Attackers out, keeps Victims in, & keeps the world out of your lab
<br>single PKI key used for all
<br>Build base lab images:
<br>If you choose small instances things will go slooooowaaah & cheap
<br>Subscribe to Kali instance
<br>https://aws.amazon.com/marketplace/server/procurement?productId=804fcc46-63fc-4eb6-85a1-50e66d6c7215
<br> Make sure you have 40-80GB of storage - default is 8GB
<br>READ this https://www.kali.org/docs/cloud/aws/
<br>Subscribe to instances use AWS marketplace for as much as possible
<br>See Bootcamp mindmap for list of images
<br>Look for free subscriptions
<br>Create image from each BEFORE base configure
<br>TURN OFF AUTO UPDATES
<br>Configure instances for connectivity and software installs and document with tags
<br>Create image from each AFTER base configure- for fast resets
<br>Build or acquirer victim images and import to AWS: https://aws.amazon.com/ec2/vm-import/


