## VoiceXML Component

Generates VoiceXML representation of the dialog in three steps.
* First step is transforming the structure of the dialog (state elements -> field elements etc.) either using SAX (transform to intermediate model first and then render this to the new representation) or XSL transformation.
* Second step is adding grammar references to individual fields, this is achieved by obtaining set of the field elements using XPath query as DOM Elements and appending the new grammar elements
* Lastly renders the resulting DOM tree as plain String which it passes back to the caller