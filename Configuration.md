## General configuration settings

The general configuration can be found in the file LogScraperConfig.json
* logProviderTypeDefault : contains the default log provider when the application starts up. Values can be: Kubernetes or Runtime or File
* exportFileName: the default filename to which data is written
* editorFileName: location to an editor for directly opening the exported files
* editorName: name of the editor as shown in the application

## Setting up from which source you want to obtain logs
There are different sources from which log data can be acquired. Each source can be addressed by a log provider. Each such log provider can be configured in the file LogScraperLogProviders.json.

### Obtaining log from a direct url using a HTTP connection
Using this option is typically used when you have a file location on a server where you want to retrieve your file from. This part can be found in the json section _RuntimeConfig_
* DefaultLogLayoutDescription: provide a description of one of the log layouts as provided in 
* instances: define one or more instances of runtimes
* instances/description: description as displayed in the application
* instances/urlRuntimeLog: complete URL from which the log schould be downloaden, for example http://localhost/log.txt
Note that authorization is handled within the application itself and does not need to be configured here

### Obtaining log from pods within a kubernetes cluster
If you have a kubernetes cluster, you can use this log provider type. The upside of using this log provider for kubernetes is that pods will be obtained dynamically when running the program. This part can be found in the json section _kubernetesConfig_
* clusters: define one or more clusters
* clusters/description: description as displayed in the application
* clusters/baseUrl: base url where the kubernetes API can typically be found. This mostly ends with k8s, for example https://localhost/k8s
* clustersclusterId: id of the cluster you want to connect to
* clusters/namespaces: define one or more namespaces to get the pods from
* clusters/namespace/description: description as displayed in the application
* clusters/namespace/name: name of the namespace as known in kubernetes

### Obtain log from a local file
This option


