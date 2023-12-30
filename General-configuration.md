## General configuration settings

The general configuration can be found in the file LogScraperConfig.json
* _logProviderTypeDefault_ : contains the default log provider when the application starts up. Values can be: Kubernetes or Runtime or File
* _exportFileName_: the default filename to which data is written
* _editorFileName_: location to an editor for directly opening the exported files
* _editorName_: name of the editor as shown in the application

## Most important features
This application is intended to filter through large log files and find specific wanted sections fast. The following features should be the reason why you would want to use this application:
* Simplifies downloading logfiles, no more going to your browser 
* Concatinates several consequative log files, dismisses double loglines and creates one log file
* Adds easy filtering on log metadata, log metadata is for example userid="User1234", which is often written before the actual log message
* Easily limit the begin or end of the log you want to examine to a specific event

## Using the application
The application is mostly self explenatory. But keep in mind the following:
* Always select a source from which the logging should be obtained, after that you always need to us the read button (or read for 1 minute button)
* Make sure you have the correct log layout selected, else you can get unexpected results
* The application can consume a large amount of memmory, depending on how much log is read. Keep an eye on the memory usage to prevent slowdown of your system.


Some tips:
* Try out the mini controls option, very practical when running an application and timing downloading of its log.
* Sometimes using an application like Notepad++ is more convenient because of its more advanced features, for thos cases use the Ppen in notepad++ button