Class that implements a "model" for abstracting the state of a client-side user interface.

### Properties

Property|Type|Description
--------|----|-----------
_data | OBJECT | Data stored in model as a key/value pair

<a id="model" />

### CONSTRUCTOR :: OBJECT -> yngwieModel
Creates instance of yngwieModel with the given OBJECT stored as it's data.

<a id="state" />

### yngwieModel.state :: VOID|STRING -> OBJECT
Returns data of model with applied scope, otherwise returns all data stored in model. Return UNDEFINED if property does not exist in model.

```javascript
let model = new YngwieMVC.Model({
  "x":1,
  "y":2,
  "z":{
    "p":3,
    "q":[4,5,6]
  }
});

let state = model.state();   // {"x":1, "y":2, "z":{"p":3, "q":[4,5,6]}}
let x = model.state("x");    // 1
let z = model.state("z");    // {"p":3, "q":[4,5,6]}
let q = model.state("z.q");  // [4,5,6]
let c = model.state("z.q.c") // undefined
```

<a id="update" />

### yngwieModel.update :: STRING|OBJECT -> *, OBJECT, OBJECT -> *|VOID -> -> yngwieModel
Chainable method that applies a function to state or optional scope of state, replacing that with the result of that function. A [yngwieError](https://github.com/mastergray/yngwie-js/wiki/Yngwie.Error) is thrown if argument is not either a STRING or a FUNCTION.

```javascript
let model = new YngwieMVC.Model({
  "x":1,
  "y":2,
  "z":{
    "p":3,
    "q":[4,5,6]
  }
});

// Double value of "x":
model.update("x", (state,x) => x*2) 
model.state("x");             // 2

// Add one to "y" and "p":
model.update(state => {       
  state.y += 1
  state.z.p += 1 
  return state;
}).state();                  // {"x":2, "y":2, "z":{"p":4, "q":[4,5,6]}}
```

<a id="each" />

### yngwieModel.each :: STRING|(yngwieModel -> VOID), (yngwieModel -> VOID)|VOID -> VOID
Applies function to every element of scope, if only function is given then it's applied to every element of state. A [yngwieError](https://github.com/mastergray/yngwie-js/wiki/Yngwie.Error) is thrown if argument is not either a STRING or a FUNCTION.

<a id="prop" />

### yngwieModel.prop :: STRING, \*|VOID -> yngwieModel|\*
Sets or gets property from model. A [yngwieError](https://github.com/mastergray/yngwie-js/wiki/Yngwie.Error) is thrown if ID of property does not exist.

<a id="init" />

### YngwieModel.init :: OBJECT -> yngwieModel
Static factory method for YngwieModel.

<a id="resolveScope" />

### YngwieModel.resolveScope :: STRING, OBJECT -> OBJECT|UNDEFINED
Returns object for the given scope - if scope can't re resolved then UNDEFINED is returned.

<a id="setAsModel" />

### YngwieModel.setAsModel :: OBJECT|yngwieModel -> yngwieModel
Returns value as yngwieModel.