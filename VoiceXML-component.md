## VoiceXML Component

# Technologies used:
1. jdom2 (preferred over w3c for convenient api for navigating the tree, namespaces handling)
    
basic manipulation with the DOM tree, due to simplicity of the data .getChild() and .getChildren() on Element are preferred to XPath
    
XSL transformations for common non-dynamic transformations (e.g. nomatch and noinput elements)

1. hamcrest xml-matchers 
- assertions on XML in unit tests

# Operation
* First step is transforming the structure of the dialog (state elements -> field elements etc.) either using SAX (transform to intermediate model first and then render this to the new representation) or XSL transformation.
* Second step is adding grammar references to individual fields, this is achieved by obtaining set of the field elements using XPath query as DOM Elements and appending the new grammar elements
* Lastly renders the resulting DOM tree as plain String which it passes back to the caller