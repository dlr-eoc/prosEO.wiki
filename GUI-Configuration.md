## Configuration

The defined configuration list:

![configuration](https://github.com/dlr-eoc/prosEO/raw/master/src/images/GUI-configuration-2.0.0.png)

'Configuration', 'ConfigurationFile' and 'InputFile' in [Processor Classes, Versions and Configurations](https://github.com/dlr-eoc/prosEO/wiki/Data-Model-Reference#processor-classes-versions-and-configurations) describe the configuration content.

There are some possibilities to select a subset of processors:

* _ID_: Insert the id of a processor to show (also used for links to a single processor):
* _Processor Class_:  A multiple selection list to mark the desired (output) products of processor classes.
* _Configuration Version_: Enter the configuration version or a simple pattern for selection. The search is not case sensitive. In the pattern a '\*' is accepted for any character list, e.g. 'a\*' matches 'abcd'.
* _Processing Mode_:  A multiple selection list to mark the desired processing modes of processor classes.
* _Product Quality_:  A multiple selection list to mark the desired product qualities of processor classes.

**Processor Class**: Reference to the processor class for which this configuration is for.

**Configured Processors**: Links to the configured processors using this configuration.
