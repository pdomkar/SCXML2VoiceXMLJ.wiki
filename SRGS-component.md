## SRGS Component

Extracts references to SRGS grammars from a SCXML file. The component takes SCXML input and for each _state_ in it, it generates a tag to reference the grammar that belongs to that state. If there are inline grammars it takes them out, moves them to a separate .grxml file and references them in that file.