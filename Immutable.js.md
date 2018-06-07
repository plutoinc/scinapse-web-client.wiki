# We removed Immutable.js from the project.

## why?
Immutable.js is needed for getting secure immutability of the (component)(reducer)'s state object.  
However, using Immutable.js with Typescript was a huge burden because we should make all types and mapping functions for converting normal JS object to Immutable.Record.  
We tried to use [typed-immutable-record](https://github.com/rangle/typed-immutable-record) for using Typescript as much as we can.  

Though, TypeScript has [Readonly](https://basarat.gitbooks.io/typescript/docs/types/readonly.html) type definition as default since 1.6 version.    

By using Readonly type, it ensures immutability at the compile time as same as that we used Immutable.js in a hacky way.  

If you need read more information about this, read [Tylor's blog post](https://tylorsh.in/frontend/normalizr-typescipt.html) about this topic.