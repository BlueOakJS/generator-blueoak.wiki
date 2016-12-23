### Description
This sub-generator will create a new AngularJS controller (and associate it with an Angular module) based on the name you provide as a command line argument. e.g:
```
client/src/app/example/example.module.js
client/src/app/example/example.controller.js
```
For more information on Angular decorators, see the [official documentation](https://docs.angularjs.org/guide/controller).


### Usage
`yo blueoak:controller [-m|--module <module name>] name`

**Notes:** 

1. If the controller name is suffixed with 'controller', the suffix will be removed since .controller.js is automatically appended to the filename.
1. If `-m` or `--module` is specified, the given argument is used as the module name.  Otherwise, the module name will be taken from the current working directory if it's under `client/src/app`, otherwise it will be taken from `<name>`.

### Prompts
* none