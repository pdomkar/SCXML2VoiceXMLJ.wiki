*Command line component*

This component is the main entrance point to the program. It behaves as unix-like utility - input files are entered as command line options. Help page (option -h,--help) is implemented.

***Functionality***

This component loads the input file, validates it against SCXML XMLSchema and then passes it to the VoiceXML and SRGS component.

***Implemented***
* Help page option (-h,--help)
* Input file option (-i,--input)
* Output VoiceXML file option (-v,--output-voicexml)
* Output SRGS file option (-s,--output-srgs)
* Validation against SCXML XMLSchema

***Not implemented yet***
* Passing to the component VoiceXML
* Passing to the component SRGS

