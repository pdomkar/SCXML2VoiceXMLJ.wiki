## SRGS Component

Extracts references to SRGS grammars from a scxml file. The component takes SCXML input and for each `<state>` in it, it generates a string that is a reference to the grammar that belongs to that state. That string can then be used in VoiceXML (as the content of the `src` attribute of a `<grammar>` element) to refer to the grammar of the state.

If there are inline grammars (that is, when the grammar of some states is written directly in the scxml file, not linked from an external grxml file) it saves each inline grammar in a separate grxml file and generates a reference to it.

The output of the component is a map where state IDs are keys and references to grxml files are values. The `null` key is used to store a reference to the grammar of the scxml file from the `<datamodel>` element that is a direct child of the root element `<scxml>`.

### Technologies used

* `org.w3c.dom` and `javax.xml` for traversing the document and transformation of the DOM into text 
* `XMLUnit` for automatic checking whether the content of the generated grxml files is correct
