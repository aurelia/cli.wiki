#Aurelia CLI developer's documentation

##Architecture

```bash
bin/
    aurelia.js #The actual executable invoked on $ aurelia
build/
    # gulp tasks for the cli
dist/
    # compiled ES6/ES7 code from ./src
src/
    # CLI logic, containing ES6/ES7 code
    cli.js 
    # The API for running the cli application. 
    # This file should only be modified if commands are not running 
    # properly  
    start.js
    # Command configuration and routing. 
    # See the documentation on program below.
test/
    # tests for the cli application
index.js
    # API for local installation usage.
```

## Execution run time steps

####Step 1

>$ aurelia is executed from the terminal

The `bin/aurelia.js` is run by the machine. 
First we use [liftOff](https://www.npmjs.com/package/liftoff) to start our cli environment. 

```javascript
  var aureliaCli = new Liftoff({
      name       : 'aurelia-cli'
    , configName : 'Aureliafile'
    , extensions : variants
    , v8flags    : ['--harmony'] // to support all flags: require('v8flags') && respawn node with any flag listed here
  }),
```

Next We create the environment Object 

```javascript
  var ENV = {
      cwd: argv.cwd // Current working directory
    , argv: argv    // parsed arguments and flags
    , configName: 'Aureliafile' // Name of local configFile
    , AureliaCLI: aureliaCli    // The liftOff instance
    , configPath: argv.aureliafile // Path to the local configFile
    , require: argv.require // any require arguments
    , completion: argv.completion // for configuring completions
    , verbose: argv.verbose // the verbose flag
  }
```

---

####Step 2

>Creating the CLI Application

Within the `bin/aurelia.js` we require the compiled `src/cli.js`

We invoke `exports.create(argv, callback)` passing in the environment `argv` object, and a callback.

The callback is invoked, passing a parameter called `aurelia`.

**Aurelia** is an instance of the CLI application, and is also placed on process.AURELIA.

```javascript
CLI.create(argv, function(aurelia) {});
```

---

####Step 3

>Instantiating the CLI Promise chain.

Once the `exports.create()` callback is invoke, and the cli application instance is passed from [Step 2](), We begin the promise chain.

```javascript
CLI.create(argv,

  function(aurelia) {

    aurelia.launch(ENV)
           .bind(aurelia)

      .then(aurelia.configure)

      .then(aurelia.validation)

      .then(aurelia.start)

      .then(aurelia.stop)

  }
);
```

 We begin the promise chain by calling

**aurelia.launch**

**@launch** Takes one parameter. **ENV** The original ENV Object created in
[Step 1]().

Each promise step will take `env` as a parameter and return `env` to the next promise.

```javascript
// aurelia.launch()
ENV.AureliaCLI.launch(ENV, function(env) {
  resolve(env);
});
```

Once launch is resolved we call

**aurelia.configure**

**@configure** Simply applies several properties to the `env` Object, and returns `env`.

**The Environment (env) API**

```javascript

// @env
env.argv        = // Object of argument flags
env.args        = // Array of arguments
env.lyftOff     = // The original liftOff instance
env.isLaunched  = // Boolean when cli is launched
env.isLocal     = // is there a local installation
env.isGlobal    = // is there a global installation
env.configName  = // Name of the local configFile
env.store       = // Config store for read/write access to the local configFile
env.isCmd       = // check if the passed name is the executed command
env.cmdDir      = // method returning the commands directory + the parameter
env.isCommand   = // Checks if the passed commands have been created. 
env.cmd         = // the executed command, args[0]
```

Once the cli has been properly configured We then call

**aurelia.validation**

**@validation** Validates the local environment.

 - Checks if there is a local installation
 - Checks if there is a local `Aureliafile`

 - If either of these do Not pass, then `env.isValid === false`

 - If `env.isValid === true` we then invoke the Aureliafile, and passing the local instance.


```javascript
env.aurelia       = require(env.modulePath);
env.configFile    = require(env.configPath);
env.aureliaFile   = env.configFile(env.aurelia);
env.isAureliaFile = true;
```

Once the environment Validation has been set we start the CLI by calling

**aurelia.start**

**@start** Requires the compiled `./src/start.js` which maps all commands.

The start method returns a promise, that will be resolved when we call 
`env.done`

When we require the start file and pass two parameters, `env` and `ready`

---

####Step 4

>Starting the cli, and mapping commands

**@env** is the original env Object.

**@ready** is the resolve method that resolved the promise created in 
`aurelia.start`, othwise known as `env.done`.

```javascript
export function(env, ready){}
```

There are two different types of commands.

 - 1: commands available when there is **no** local installation, or a local Aureliafile
 - 2: commands available **ONLY** if there is a local installation and a local Aureliafile

The startfile has two major sections, separated by a condition. This condition basically separates the two types of commands.

```javascript

// Section 1
command('new')
command('init')
/*
   call ready()
   if the executed command is init or new
   if there is not a help flag
   if the environment is not valid

   we don't want to call ready if there is a help flag, so that we can get the help configurations for each command.
*/

if (env.isCommand('init', 'new') && !env.argv.help && !env.isValid) {
  return ready();
}
// Section 2
command('bundle')
command('generate')
command('plugin')
//...ect
// Once all necessary commands have been created, we invoke ready();
ready()
```

---

####Step 5

>Routing commands with the command API.

The command method is found in `src/lib/exec-command`. 

**NOTE:** This is not [commander.js](https://www.npmjs.com/package/commander). However, the API is similar.


**Command API**

```javascript

// command
// takes the name and possible arguments
// @param {String} name The name of the command
// @param {String} args Each arg must be a string.
command(name, ...args)     
    // description
    // @param {String} info The description about the command
    .description(info)
    // exec
    // @param {String} path The relative path from src/ to the executable file.
    .exec(path)
    // alias
    // Same as commander.alias()
    // @param {String} str the alias for the command
    .alias(str)
    // option
    // Same as commander.option()
    // @param {String}   flags       The flags passed for option
    // @param {String}   description Information about the option
    // @param {Function} parseMethod A method to be called on the arguments
    .option(flags, description, parseMethod)
    // prompt
    // @param {String}   functionName The name of the method from the execFile
    // @param {Function} fn           Function to be called
    // @param {Object}   SinglePrompt A prompt object
    // @param {Boolean}  onLoad       Whether to prompt before the action.
    .prompt(functionName || fn || SinglePrompt, onLoad)
    // help
    // Do Not use this if you want to use default help
    // @param {String}   functionName The name of the method from the execFile
    // @param {Function} fn           Function to be called
    .help(functionName || fn)
    // action
    // @param {String}   functionName The name of the method from the execFile
    // @param {Function} fn           Function to be called
    // @return {Promise} returns a promise when action is complete
    .action(functionName || fn)
```

**Example usage**

>Usage without an executable file.

```javascript
// NOTE any argument wrapped in <> is required.
// NOTE any argument wrapped in [] is optional.
command('download', '<template>', '[type]')
    .alias('d')
    .description('Some command to that downloads')
    .option('-r, --repo', 'Repository downlaod url')
    // Prompt Examples
    // This Example can only be used once
    .prompt(function(ask){
        // NOTE: ask is inquirer.prompt
        // https://www.npmjs.com/package/inquirer
        return ask(/*Array of prompts*/)
    }, true)
    // This example can be used more than once
    // If the second argument is true, then it will call inquire.prompt for you, before the action.
    // answers can be found on -> this.answers.
    .prompt({/*A single prompt object*/}, true)
    .prompt({/*A single prompt object*/}, true)
    .help(function(){
        console.log(this.name)
        console.log(this.description)
        this.options.forEach(function(opt){
            console.log(opt.flags, opt.isRequired, opt.description);
        });
    })
    .action(function(argv, options, answers){
        /*Download the template*/
        // return a promise, to resolve the .then()
        return downloadfn();
    })
    .then(function(){
        console.log('Finished');
    })
    .catch(function(error){
        console.log('Error', error);
    });
```

>Usage with an executable file

**Executable File**
```javascript
/*
  actionFn
  @param  {Object} argv    The arguments object for this command
  @param  {Object} options The options object for this command
  @param  {Object} answers The answers object if prompted onLoad.
  @return {Promise} Must return a promise for .then and .catch to resolve
*/
export function actionFn(argv, options, answers){
    /*Download the template*/
    return downloadfn();
}

/*
    promptFn
    @param {Function} ask The asking fn === inquirer.prompt
                          https://www.npmjs.com/package/inquirer    
 */
function promptFn(ask){
    return ask(/*Array of prompts*/)
}

/*
    helpFn
 */
export function helpFn(){
   console.log(this.name)
   console.log(this.description)
   this.options.forEach(function(opt){
       console.log(opt.flags, opt.isRequired, opt.description);
   }); 
}
```

**Command Usage**

```javascript
// NOTE any argument wrapped in <> is required.
// NOTE any argument wrapped in [] is optional.
command('download', '<template>', '[type]')
    .exec('commands/download')
    .alias('d')
    .description('Some command to that downloads')
    .option('-r, --repo', 'Repository downlaod url')    
    // This Example can only be used once
    .prompt('promptFn', true)
    .help('helpFn')
    .action('actionFn')
    .then(function(){
        console.log('Finished');
    })
    .catch(function(error){
        console.log('Error', error);
    });
```

---
