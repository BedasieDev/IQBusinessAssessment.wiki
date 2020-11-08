**A more detailed overview:** https://docs.microsoft.com/en-us/azure/devops/pipelines/agents/v2-windows?view=azure-devops

A DevOps Agent needs to be setup on a server if you want to perform tasks (like builds, releases, cmd commands, etc) on the server from Azure DevOps. For this you need: 
1. A server running Windows
1. An agent pool
1. The agent itself
1. A personal access token

# Server
The server needs to be able to access all the code and the repos. Also it (obviously) needs to have internet access.

# Agent Pool
The agent pool is a group under which the agent runs. ~~Our agent pools can be viewed here~~. You can either use one of the existing pools or create a new pool to setup the agent.

_**adding a new pool (fig 1.1)**_

![1.1.png](https://lh3.googleusercontent.com/u/0/d/1on4lH7KB5Py9SD21Y_l5RKf7HppCMlmA=w2560-h969-iv1)

_**adding a new pool (fig 1.2)**_

![1.2.png](https://lh3.googleusercontent.com/u/0/d/1u0JlLD5QpcjBpOybTZ_SefrBzyk6SGNT=w2560-h969-iv1)

# The Agent
The agent is a "service" that runs on the server which allows DevOps to communicate with the server in order to do builds, releases etc. In order to setup the agent you'll need a personal access token.

- Download [the agent setup here](https://vstsagentpackage.azureedge.net/agent/2.159.2/vsts-agent-win-x64-2.159.2.zip) (N.B. This link is for an x64 agent)
- Open up Power Shell as ADMINISTRATOR
- Make sure you're in the hard drive's root directory
`cd C:\`
- Use the following commands to create a folder and extract the agent to the folder created 

```
mkdir agent ; cd agent
Add-Type -AssemblyName System.IO.Compression.FileSystem ; [System.IO.Compression.ZipFile]::ExtractToDirectory("$HOME\Downloads\vsts-agent-win-x64-2.159.2.zip", "$PWD")
```
If you receive a file not found error here, make sure the name of the file downloaded in Step 1 is the same as in the command in Step 4.
- Configure the agent:
`.\config.cmd`
  - Enter server URL: https://****.visualstudio.com/
  - Enter authentication type (press enter for PAT): Just press ENTER here as we'll be using a personal access token as mentioned above
  - Enter personal access token: Paste the personal access token <SPAN style="font-family: &amp;quot;font-size: 14px;font-style: normal;font-weight: 400;letter-spacing: normal;text-align: left;text-indent: 0px;text-transform: none;white-space: normal;word-spacing: 0px;color: rgb(237, 92, 87)"><B>(DO NOT STORE THE PAT IN THIS WIKI OR ANYWHERE THAT IS PLAIN TEXT. THIS TOKEN ALLOWS FULL ACCESS TO THE ENTIRE DEVOPS SYSTEM)</B></SPAN>
  - Enter agent pool (press enter for default): This can be the name of the pool created in fig 1.2 or the name of an existing agent pool ~~(existing pools can be viewed here)~~
  - Enter agent name (press enter for CURRENT_COMPUTER_NAME): Give the agent a custom name or press ENTER to use the current server name
  - Enter work folder (press enter for _work): Just press ENTER
  - Enter run agent as service? (Y/N) (press enter for N): Y
  - Enter User account to use for the service (press enter for NT AUTHORITY\NETWORK SERVICE): Administrator
  - Enter Password for the account MACHINE_NAME\Administrator: Enter administrator password

If you see the following lines, the agent should be configured for the server:
* Service vstsagent.****.****Agent.MACHINE_NAME successfully installed
* Service vstsagent.****.****Agent.MACHINE_NAME successfully set recovery option
* Service vstsagent.****.****Agent.MACHINE_NAME successfully set to delayed auto start
* Service vstsagent.****.****Agent.MACHINE_NAME successfully configured
* Service vstsagent.****.****Agent.MACHINE_NAME started successfully

**_you should see the agent running under services (fig 2.1)_**

![2.1.png](https://lh3.googleusercontent.com/u/0/d/1jJhFOokQNQ8Ch_B9-BxxnO_eXW0Qyeqg=w2560-h969-iv1)

**_you should also see the agent in the agent pool (fig 2.2)_**

![2.2.png](https://lh3.googleusercontent.com/u/0/d/1rasDoidPjwL7w3ADGHCZYXWXyvvPpIuA=w2560-h969-iv1)