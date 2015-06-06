## SRGS Component

Extracts references to SRGS grammars from a scxml file. The component takes SCXML input and for each `<state>` in it, it generates a piece of XML code to reference the grammar that belongs to that state. That piece of code can then be used in VoiceXML to refer to the grammar of the state.

If there are inline grammars (that is, when the grammar of some states is written directly in the scxml file, not linked from an external grxml file) it saves each inline grammar in a separate grxml file and generates code that refers to it.