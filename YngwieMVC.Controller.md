Class that implements a "controller" for abstracting event handling of a client-side user interface.

### Properties

Property|Type|Description
--------|----|-----------
_registry | {STRING:[FUNCTION]} | Stores an array of functions for each "signal" registered to this controller

<a id="controller" />

### CONSTRUCTOR :: {STRING:(... -> VOID)} -> yngwieController
Creates instance of yngwieController with the given registry. Otherwise, an empty registry is initialized by default.

<a id="isRegistered" />

### yngwieController.isRegistered :: STRING -> BOOLEAN
Returns boolean for if any functions are bound to given signal ID.

<a id="register" />

### yngwieController.register :: STRING, (... -> VOID) -> yngwieController
Chainable method that binds function to given signal ID whereas that function can accept a list of arguments. Functions bound to signal ID are stored in ARRAY, so multiple functions can be bound to the same ID.

<a id="unregister" />

### yngwieController.unregister :: STRING -> yngwieController 
Removes all functions bound to given signal ID. If signal ID does not exist, then a yngwieError exception is thrown. 

<a id="signal" />

### yngwieController.signal :: STRING, ... -> yngwieController
Applies list of values to functions bound to given signal ID. If signal ID does not exist, then a yngwieError exception is thrown. 

<a id="init" />

### YngwieController.init :: {STRING:(... -> VOID)} -> yngwieController
Static factory method for YngwieController.
