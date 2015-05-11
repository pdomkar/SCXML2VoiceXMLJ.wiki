## SRGS Component

Extracts references to SRGS grammars from a SCXML file. 

1. For each state in the SCXML file, get reference to the corresponding <form> element in the VoiceXML file. The src attribute of the <invoke> element inside the state contains this information: the name of the VoiceXML file, the character '#' and then the id of the <form> element in that VoiceXML file.

2. Get reference to the SRGS grammar that the form accepts. There are two possibilities: either the grammar is referenced by linking to an external .grxml file, or the grammar is "inline", i.e. written directly in the VoiceXML file. If the grammar is in an external file getting the reference is simple: simply copy the <grammar> element. For inline grammars, the grammar is copied from the VoiceXML file and added as a new rule to the .grxml file this method uses for storing all the inline grammars (note: whoever calls the method needs to specify the path to that file). A <grammar> element with that rule referenced is then returned as the reference to that grammar.