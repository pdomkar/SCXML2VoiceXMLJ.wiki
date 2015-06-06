## Command line component
This component is the main entrance point to the program. It behaves as unix-like utility - input files are entered as command line options. Help page (option -h,--help) is implemented.

#### Used technology
Apache Command Line Interface (org.apache.commons.cli) for parsing program arguments

#### Functionality

This component loads the input file, validates it against SCXML XMLSchema and then passes it to the VoiceXML and SRGS component.

**Implemented**
* All options
* Validation against SCXML XMLSchema
* Passing to the component VoiceXML
* Passing to the component SRGS

**List of all options**
* Help page option (-h,--help)
* Input file option (-i,--input)
* Output VoiceXML file option (-v,--output-voicexml)
* Output SRGS file option (-s,--output-srgs)


