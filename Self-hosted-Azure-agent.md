As for late 2019, Mathworks provided a CI service through Microsoft Azure DevOps. Using a Microsoft-Hosted Ubuntu agent, it is possible to run build tests (see azure-pipelines.yml). However, this service does not include code transformation and application compilers. In addition, to automatize documentation generation, we also need a matlab run with GUI enabled. To enable these, we'll use self-hosted agents, meaning that we'll configure and host a machine within our lab with such capabilities. 

This documentation guides you through neccesary steps to create and configure a self-hosted machine for qMRLab's release pipeline. 

### 1. Create an Ubuntu machine with MATLAB R2018b installed

Unless there are serious compatibility issues, it is convenient that we use a MATLAB < R2019b. This is because we'll be shipping a compiled version of qMRLab within containers, and MCR (Matlab Compile Runtime) after R2019 are quite large (>3GB). R2018b MCR is not that lightweight either (1.8GB), yet still better.  
 

#### Ensure that `matlab` executable is in path 

In new Ubuntu installations (`20.04`), matlab is added to path upon installation by itself. You can test this by: 

```
which matlab
which mex
which mbuild
```

**If this is not the case you won't see anything printed**, then add `matlab` executable to the `~/.bashrc`: 

First, open the bashrc file
```
sudo nano ~/.bashrc
```

Then go to the bottom line and add:
```
export PATH=/usr/local/MATLAB/R2018b/bin:$PATH
```

Reload bashrc:
```
source ~/.bashrc
```

Now try `which matlab` again. It should print `/usr/local/MATLAB/R2018b/bin/matlab`. 


### 2. Install OSF Client

You should have Python installed (for example, Ubuntu 20.04 comes with Python 3.8). You can confirm by `which python3`. 

#### 2.1 Install `pip3` 

```
sudo apt install python3-pip
```

#### 2.2. Install [`osfclient`](https://github.com/osfclient/osfclient)

```
pip3 install osfclient
```

#### 2.3 Add `.local/bin` to the path 

Again, open the `~/.bashrc` for editing: 
```
sudo nano ~/.bashrc
```

**If you added MATLAB to the path manually** then change the last line with: 
```
export PATH=$HOME/.local/bin:/usr/local/MATLAB/R2018b/bin:$PATH
```

**If not** then add the following to the last line:
```
export PATH=$HOME/.local/bin:$PATH
```

#### 2.4 Test if `osfclient`  works 

* `osfclient -h` should print something. 
* If this is OK, then:
```
export OSF_PROJECT=<osf_project_id_without_angle_brackets>
export OSF_USERNAME=<osf_user_email_without_angle_brackets>
touch /tmp/try.zip
osf upload /tmp/try.zip try.zip
```

This will prompt you to enter your password. If you have write access to the target OSF repository, upon completion, you should see `try.zip` at the root of the OSF project. You can delete this file then. 


### 3. Setup Azure agent

#### 3.1. Install `curl` 

```
sudo apt install curl
```

#### 3.2. Create agent directory and navigate there

```
mkdir $HOME/myagent && cd $HOME/myagent
```

#### Download the latest azure agent 

```
curl -o $HOME/myagent/vsts-agent-linux-x64-2.181.1.tar.gz https://vstsagentpackage.azureedge.net/agent/2.181.1/vsts-agent-linux-x64-2.181.1.tar.gz
```