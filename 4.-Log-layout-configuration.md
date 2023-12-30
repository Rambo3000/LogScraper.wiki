Depending on the setup of the applications log, different logs can be provided in a different format between applications. Therefore log layouts can be configured to suit each application or instance.

This can be configured in the _LogScraperLogLayouts.json_ At the JSON root _layouts_ multiple layouts can be provided. For each of layout the following fields are available:

## Generic layout configuration

* _description_: description of the layout as shown in the application
* _dateTimeFormat_: date time format as provided in the log. The LogScraper expects the dateTime to always be the first part of the log. A typical example is: yyyy-MM-dd HH:mm:ss.fff

## Removing metadata criteria
![image](https://github.com/Rambo3000/LogScraper/assets/124398497/c951d7ae-b331-4286-8ff2-36793b8372c5)

* _removeMetaDataCriteria_: this section is used by the application to recognize the transition from log metadata and the log content.
* _removeMetaDataCriteria/startPosition_: position in the line at which the search for the beforePhrase and afterPhrase starts. Typically this can be the length of the datetime at the front of the log
* _removeMetaDataCriteria/beforePhrase_: string which identifies the beginning of the metadata
* _removeMetaDataCriteria/afterPhrase_: string which identifies the end of the metadata

## Metadata properties
Metadata properties refer to data which is added to a logline to identify for example a user or server. Typically given in a format like userid="Johnson", for this example the user is the metadata property. Within the user interface it relates to the following part:

![image](https://github.com/Rambo3000/LogScraper/assets/124398497/fc9b13ce-6d60-424e-a67d-07562bba6d0b)

* _logMetadataProperties_: this section can contain multiple metadata properties.
* _logMetadataProperties/description_: description of the metadata property as shown in the application
* _logMetadataProperties/criteria/startPosition_: position in the line at which the search for the beforePhrase and afterPhrase starts. Typically this can be the length of the datetime at the front of the log
* _logMetadataProperties/criteria/beforePhrase_: string which identifies the beginning of the metadata property, for example " userid=/"" 
* _logMetadataProperties/criteria/afterPhrase_: string which identifies the end of the metadata property, for example "/""

## Log content(body) begin/end filters
This configuration is used by the application to search for specific strings in the log for which the begin/end filtering can be used. When reading the log the application searches for specific text within the log and sums up a list of found values. For example: The server 10.0.0.1 had a fault. Within the user interface it relates to the following part:

![image](https://github.com/Rambo3000/LogScraper/assets/124398497/547e7a58-2cf9-47ae-9341-d15d3c61cb88)

* _logContentBeginEndFilters_: this section can contain multiple begin/end filters.
* _logContentBeginEndFilters/description_: description of the begin/end filter as shown in the application
* _logContentBeginEndFilters/criteria/startPosition_: position in the line at which the search for the beforePhrase and afterPhrase starts. Typically this can be the length of the datetime at the front of the log
* _logContentBeginEndFilters/criteria/beforePhrase_: string which identifies the beginning of the value to search for, for example "The server " 
* _logContentBeginEndFilters/criteria/afterPhrase_: (optional) string which identifies the end of the metadata property, for example " had a fault"