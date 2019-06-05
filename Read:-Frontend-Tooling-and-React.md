**Webpacks**

Concepts:  
* entry point - indicates which module should be used to begin building out the internal dependencies
* output - indicates where to emit the bundles and how to name them
* loaders - allows webpack to process other types of files and allow them to convert them to valid modules
  * has two main properties, _test_ and _use_ 
* plugins - can be leveraged to perform a wider range of tasks like bundle optimization, asset management and injection of environment variables
* mode - by setting parameters you can program the built-in optimizers to each environment
  * parameters - development, production or none
* browsers - ES5 compliant 