## VoiceXML Component

# Technologies used:
* jdom2 (preferred over w3c for convenient api for navigating the tree, namespaces handling)
    
basic manipulation with the DOM tree, due to simplicity of the data .getChild() and .getChildren() on Element are preferred to XPath
    
XSL transformations for common non-dynamic transformations (e.g. nomatch and noinput elements)

* hamcrest xml-matchers 

assertions on XML in unit tests

# Operation
* Empty voicexml file is created from a template, reference to grxml is added to its form element
* All `<state>` and `<final>` elements of the scxml are collected and transformed to `<field>` and `<initial>` elements. While performing this transformation, context of what states have already been transformed (and thus 'visited' while interpreting the voicexml top down) is saved. This context is used to add navigation information to `<field>`s using the `<clear>` element