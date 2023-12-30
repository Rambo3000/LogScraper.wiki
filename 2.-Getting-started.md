## Configure the application
After downloading and unpacking the ZIP package please tend to the JSON files which you can find next to the main executable.

The file _LogScraperLogLayouts.json_ contains several example layouts and settings which can be tailored to different log formats. For a detailed explanation about how to configure this file see [here](https://github.com/Rambo3000/LogScraper/wiki/Log-layout-configuration)

The file _LogScraperLogProviders.json_ contains connection settings for connecting to HTTP endpoints or a Kubernetes clsuter. For a detailed explanation about how to configure this file see [here](https://github.com/Rambo3000/LogScraper/wiki/Log-source-configuration)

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
* By default the log metadata is hidden, you can enable that.
* You can also only insert the content of certain metadata values, keeping your loglines short and readable