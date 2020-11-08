**A more detailed overview:** https://docs.microsoft.com/en-us/azure/devops/pipelines/release/deployment-groups/?view=azure-devops

A deployment target is a server which builds are deployed to. Deployment targets have to be setup on the machines themselves by running a special generated command. For this you need:
1. A server running Windows
1. A deployment pool
1. The deployment target script
1. A personal access token

# Server
The server needs to be able to access the builds done prior to releases by Azure DevOps. Also it (obviously) needs to have internet access.

# Deployment Pool
A deployment pool is a group of servers to which builds can be deployed to. ~~Our deployment groups[can be viewed here~~. You can either use one of the existing pools or create a new pool to setup the agent.

_**adding a new pool (fig 1.1)**_

![1.1.jpg](https://lh3.googleusercontent.com/VKsHWenVaZLVwecxxJZot-R8_D28hRGBvS-m85Za7XyCoY_oQn1kG3bp6N_Dqv2OVlE84ezpWPMaiw=w2560-h941-rw)

_**adding a new pool (fig 1.2)**_

![1.2.jpg](https://lh3.googleusercontent.com/u/0/d/1D1C7ADFCxiZFFte45s6I1klM7Pp5c13u=w2560-h969-iv1)

When creating a new pool, don't forget to include all projects so that they can access the new pool created.

# The Deployment Target
The deployment target is the server to which the build will be relased to.
- Navigate to the Deployment Pool's details page on an organization level as shown
_**on the organization home page (fig 2.1)**_

![2.1.jpg](https://lh3.googleusercontent.com/u/0/d/1MQ5FkpqGBL24a472whXhU15rrSwovRmh=w2560-h969-iv1)

_**bottom left (fig 2.2)**_

![2.2.jpg](https://lh3.googleusercontent.com/u/0/d/1e2vUjMlkOEjIyMfMaA_VfXbSgfNenk-K=w2560-h969-iv1)

_**click on agent pool (fig 2.3)**_

![2.3.jpg](https://lh3.googleusercontent.com/u/0/d/10wVYtqVCMcI6_w5js5ecUV3euWdMMpwl=w2560-h969-iv1)

_**click on details tab (fig 2.3)**_

![2.4.jpg](https://lh3.googleusercontent.com/u/0/d/1BCsFI4hz1UyDYBgv3-KWoHwbN42oMlxa=w2560-h969-iv1)

- Ensure the _Use a personal access token in the script for authentication_ option is selected and click _Copy script to the clipboard_
- On the target machine, open up PowerShell as Administrator
- Paste the script and press ENTER (this will take some time, wait for the next prompt)
- Configure the agent:
  - Enter User account to use for the service (press enter for NT AUTHORITY\SYSTEM): ****\Administrator
  - Enter Password for the account ****\Administrator: Enter administrator password

If you see the following lines, the deployment target should be configured for the server:

* Granting file permissions to '****\Administrator'.
* Service vstsagent.****.Testing Deployment Pool.MACHINE_NAME successfully installed
* Service vstsagent.****.Testing Deployment Pool.MACHINE_NAME successfully set recovery option
* Service vstsagent.****.Testing Deployment Pool.MACHINE_NAME successfully set to delayed auto start
* Service vstsagent.****.Testing Deployment Pool.MACHINE_NAME successfully configured
* Service vstsagent.****.Testing Deployment Pool.MACHINE_NAME started successfully

**_you should see the agent setup running under services (fig 2.5)_**

![2.5.jpg](https://lh3.googleusercontent.com/u/0/d/1AGsUiDwoIGXaypPB1tmhcgSK2VhugEQ4=w2560-h969-iv1)

**_you should also see the new target in the deployment pool's targets tab (fig 2.2)_**

![2.6.jpg](https://lh3.googleusercontent.com/u/0/d/1mZuX0yWw68AXCBOB7txiaC4zFCgjEJVX=w2560-h969-iv1)