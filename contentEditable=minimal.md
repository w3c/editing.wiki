### Problem

HTML uses the contentEditable='true' attribute to allow text input. The behavior of contentEditable varies widely from browser to browser and is very complex, resulting in many bugs and behavior differences between browsers. Editing frameworks like [TinyMCE](http://www.tinymce.com/), [goog.editor](http://closure-library.googlecode.com/git/closure/goog/demos/editor/editor.html), and [CKEditor](http://ckeditor.com/) are used in thousands of sites to overcome these issues. However, built-in browser editing varies so much that these frameworks and sites like [Google Docs](http://www.google.com/docs/about/) and [Microsoft Office Online](https://office.com/start/default.aspx) that have built custom solutions end up disable a large portion of the functionality of contentEditable. Ultimately this means that browsers support functionality that is largely disabled, and frameworks and sites have to work around the default behavior.

### Proposal

To make this simpler for sites, frameworks, and browsers, it makes sense to enable a new, simpler version of contentEditable that provides basic functionality only. For the sake of discussion, call it contentEditable='minimal'. The functionality provided by the browser under contentEditable='minimal' would be as follows:
* Caret drawing
* Events such as Keyboard , Clipboard, Drag and Drop
* Some keyboard input handling- caret movement, typing of characters including [Input Method Editor](http://www.w3.org/TR/2013/WD-ime-api-20131217/) input
* Selection drawing and manipulation according to the new [Selection API](http://rniwa.github.io/selection-api.html) spec

Frameworks and sites would then enable any formatting they desire using script. To make this easier to accomplish and localize, a further proposal is to use a new [[CommandEvent]] to help inform what a user's intention is.