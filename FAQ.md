This page is for frequent asked questions and answers.


### tmp folder fulled
nnictl will use tmp folder as a temporary folder to copy files under codeDir when executing experimentation creation. 
When met errors like below, try to clean up **tmp** folder first.
> OSError: [Errno 28] No space left on device

### Cannot get trials' metrics in OpenPAI mode
In OpenPAI training mode, we start a rest server which listens on 51189 port in nniManager to receive metrcis reported from trials running in OpenPAI cluster. If you didn't see any metrics from WebUI in OpenPAI mode, check your machine where nniManager runs on to make sure 51189 port is turned on in the firewall rule. 

### Segmentation Fault (core dumped) when installing from source code
> make: *** [install-XXX] Segmentation fault (core dumped)
There are two options:

* Update or reinstall you current python's pip like `python3 -m pip install -U pip`
* Install nni with --no-cache-dir flag like `python3 -m pip install nni --no-cache-dir`

### Job management error: getIPV4Address() failed because os.networkInterfaces().eth0 is undefined.
Your machine don't have eth0 device, please set nniManagerIp in your config file manually. [refer](https://github.com/Microsoft/nni/blob/master/docs/en_US/ExperimentConfig.md)

### Exceed the MaxDuration but didn't stop
When the duration of experiment reaches the maximum duration, nniManager will not create new trials, but the existing trials will continue unless user manually stop the experiment. 

### Could not stop an experiment using `nnictl stop`
If you upgrade your nni or you delete some config files of nni when there is an experiment running, this kind of issue may happen because the loss of config file. You could use `ps -ef | grep node` to find the pid of your experiment, and use `kill -9 {pid}` to kill it manually.

### Could not get `default metric` in webUI of virtual machines
Config the network mode to bridge mode or other mode that could make virtual machine's host accessible from external machine, and make sure the port of virtual machine is not forbidden by firewall. 

### Could not run SMAC tuner
If you get an exception of `VauleError: numpy.ufunc size changed, many indicate binary incompatibility. Expected 216 from C header, got 192 from PyObject`, please upgrade your numpy version to 1.16.5.

### Version Check
NNI support version check feature in since version 0.6. It is a policy to insure the version of NNIManager is consistent with trialKeeper, and avoid errors caused by version incompatibility.  
Check policy:  
1. NNIManager before v0.6 could run any version of trialKeeper, trialKeeper support backward compatibility.
2. Since version 0.6, NNIManager version should keep same with triakKeeper version. For example, if NNIManager version is 0.6, trialKeeper version should be 0.6 too.  
3. Note that the version check feature only check first two digits of version.For example, NNIManager v0.6.1 could use trialKeeper v0.6 or trialKeeper v0.6.2, but could not use trialKeeper v0.5.1 or trialKeeper v0.7.  

### validate file name error:
In remote, PAI, kubeflow and frameworkcontroller mode, NNI will upload files to remote machine, HDFS or other third party storage,  to ensure the stability of uploading, NNI will check the number of files and file names in codeDir. File names in codeDir can only be alphabet, number and `._-`, file number should be smaller than 1000.

### No metric data when running in non-local mode
In NNI's experiment of non-local platform, NNI will start two restful server. One restful server is used to serve WebUI and NNICTL, the port of this restful server is configured in nnictl command using `nnictl --port`, and the default value is 8080. Another restful server is used to accept metrics data from remote machines, and show the metrics data in WebUI, the port of this restful server is `{port}+1`, this `{port}` is the `nnictl --port` just mentioned, and does not support user-defined. To debug this issue, there are two ways for fixing:
1. Check if your nniManagerIp is correct.
2. Check if your `{port}+1` is accessible, and not blocked by firewall. If you are using AzureVM, rember to open "Inbound port rules" for your port.

### more FAQ issues can be found:
https://github.com/microsoft/nni/labels/FAQ

### Help us improve
Please inquiry the problem in https://github.com/Microsoft/nni/issues to see whether there are other people already reported the problem, create a new one if there are no existing issues been created.
