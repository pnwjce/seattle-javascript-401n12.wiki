**Routing**

ES6 module - a file containing JS code:

* are automatically strict-mode code even if you don't write 'use strict'

* can use _import_ and _export_
  * import - When we want to access any function, class, var, let, or const when can just add the code... 
import {function1, ClassyClass} from "other.js";
  * export - Everything declared inside a module is local to the module, by default. If you want something declared in a module to be public, so that other modules can use it, you must export that feature, for instance 
export function solveEverything, or export class BigBrains. Any top-level function, class, var, let, or const can be exported. 