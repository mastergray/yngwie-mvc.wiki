Class that implements a "view" for abstracting elements of a client-side user interface.

### Properties

Property|Type|Description
--------|----|-----------
_elem | yngwieElement | yngwieElement of view
_fns | [yngwieElement -> yngwieElement] | Functions that are applied to [yngwieElement](https://github.com/mastergray/yngwie-js/wiki/Yngwie.Element) of view when view is rendered
_node | ELEMENT | Stores reference to rendered view
_children | [yngwieView] | Child views of this view

<a id="view" />

### CONSTRUCTOR :: yngwieElement|VOID -> yngwieView
Creates instance of yngwieView with the given yngwieElement stored as it's element.

<a id="elem" />

### yngwieView.elem :: VOID|yngwieElement|STRING, STRING, OBJECT, STRING, [yngwieListener] -> yngwieElement|yngwieView|yngwieView  
Setter/getter method for yngwieElement stored by view. Getting the yngiweElement stored by view will apply every stored "modifier" function to that yngwieElement.

<a id="modify" />

### yngwieView.modify :: (yngwieElement -> yngwieElement) -> yngwieView
Adds function to apply to yngwieElement when view is retrieved or rendered.

<a id="on" />

### yngwieView.on :: STRING, (EVENT, NODE -> VOID) -> yngwieView
Initializes [yngwieListener](https://github.com/mastergray/yngwie-js/wiki/Yngwie.Listener) for yngwieElement stored by view.

<a id="text" />

### yngwieView.text :: STRING -> this
Modifies element of view to show given text.

<a id="append" />

### yngwieView.append :: yngwieView -> yngwieView
Appends another yngwieView to this view. Throws a [yngwieError](https://github.com/mastergray/yngwie-js/wiki/Yngwie.Error) exception if given argument is not a yngwieView. 

<a id="appends" />

### yngwieView.appends :: [yngwieView] -> yngwieView
Appends an array of yngwieViews to this view. Throws a [yngwieError](https://github.com/mastergray/yngwie-js/wiki/Yngwie.Error) exception if given argument is not an ARRAY.

<a id="render" />

### yngwieView.render :: STRING|ELEMENT|VOID, OBJECT|VOID -> ELEMENT
Creates and returns rendered ELEMENT from view, storing result of render.

<a id="renderAgain" />

### yngwieView.renderAgain :: VOID -> ELEMENT
Re-renders view using stored node. If no node has been stored, then a [yngwieError](https://github.com/mastergray/yngwie-js/wiki/Yngwie.Error) is thrown.

<a id="inject" />

### yngwieView.inject :: STRING|NODE, OBJECT|VOID -> ELEMENT
Empties content of given target and appends it with rendered node.

<a id="init" />

### YngwieView.init :: yngwieElement|STRING, STRING, OBJECT, STRING, [yngwieListener] -> yngwieView
Static factory method for YngwieView.

<a id="is" />

### YngwieView.is :: * -> BOOLEAN
Return TRUE if given value is an instance of YngwieView.

<a id="setAsNode" />

### YngwieView.setAsNode :: STRING|ELEMENT|VOID, DOCUMENT|VOID -> ELEMENT|DOCUMENTFRAGMENT
Returns NODE for given target and context. Throw yngwieError exception if value cannot be set as NODE. 

<a id="static_render" />

### YngwieView.render :: yngwieView, STRING|ELEMENT|VOID, DOCUMENT|VOID -> ELEMENT
Renders given view and all of it children using given target and context.