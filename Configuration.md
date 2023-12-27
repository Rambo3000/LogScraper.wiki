# General configuration settings

The general configuration can be found in the file LogScraperConfig.json
* logProviderTypeDefault : contains the default log provider when the application starts up. Values can be: Kubernetes or Runtime or File
* exportFileName: the default filename to which data is written
* editorFileName: location to an editor for directly opening the exported files
* editorName: name of the editor as shown in the application

# Setting up from which source you want to obtain logs
There are different sources from which log data can be acquired. Each source can be addressed by a log provider. Each such log provider can be configured in the file LogScraperLogProviders.json.

## Connecting to a direct url using a HTTP connection
Using this option is typically used when you have a file location on a server where you want to retrieve your file from. This part can be found in the json section _RuntimeConfig_


