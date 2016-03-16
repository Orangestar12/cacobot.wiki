A bot is only as good as the commands you put into them. CacoBot's design allows you to easily add commands in any order you want, and hook into other commands in a noncompulsory manner.

## Step 1: Select a module

The files in the `cacobot` folder are what Python calls "modules". They end in `.py` for a file name and are simply text files full of Python code. You can either add your command to an existing module simply by popping it open and editing it, or you can create a new module by creating a new text file and ending it with `.py`. If you're not creating a new module, feel free to [skip the next section](#step-2-design-your-command).

### Creating a new module

If you're creating a new module, there are some things you'll need to do to prepare it for inclusion. First, you'll have to `import` the `cacobot.base` module.

`example.py`
```py
import cacobot.base as base
```

If you're importing any other modules, those go before the `cacobot.base` import:

`example.py`
```py
import random
import json

import cacobot.base as base
```

Next, you'll need to tell CacoBot that it should load the new module. Open up `__init__.py` and add a line following the conventions in the rest of the file:

`__init__.py`
```py
import cacobot.example as example
```

Now you're ready to begin actually creating the command.

## Step 2: Design your command

Each Cacommand is a basic Python `async` function using the `@base.cacofunc` decorator. It is required that they take 2 parameters, a `discord.Message` object and a `discord.Client` object. For more information on these objects, you should look at [the API documentation for discord.py](http://rapptz.github.io/discord.py/async/api.html). Your command should look like this in your code at this point:

`example.py`
```py
import cacobot.base as base

@base.cacofunc
async def example(message, client):
    # Now we can start actually writing freeform code!
```

You can now start writing code however you want. For example, if we wanted to create a basic command that would say two different things depending on if the user just typed the command or not, we can do this:

`example.py`
```py
import cacobot.base as base

@base.cacofunc
async def example(message, client):
    if len(message.content.split()) == 1:
        await client.send_message(message.channel, 'You didn\'t provide any text beyond the command name.')
    else:
        await client.send_message(message.channel, 'You provided some extra information!')
```

## Step 3: Hooking into `.help`

The `.help` command that ships with CacoBot includes a number of functions that allow you to provide additional information about a function to the user directly inside the function itself.

To provide a descriptor for the command when queried through the `.help` command, simply give the command a docstring.

`example.py`
```py
@base.cacofunc
async def example(message, client):
    '''
    **{0}example** [*additional data*]
    Sends a different message, depending on whether you provided [*additional data*] or not.
    *Example: `{0}example text`*
    '''
    ...
```

The `.help` command automatically `.format`s your docstring with the following parameters:

 - {0} is the invoker listed in the configuration.

 - {1} is the GitHub username listed in the configuration.

 - {2} is the GitHub repo name listed in the configuration.

The convention for writing your docstrings is like this:
```
'''
**{0}name** [*optional parameter*] <*required parameter*>
Description of your command.
*Example: `an example on how to use your command`*
'''
```
but you can format them in any way you want.

In addition, you can categorize your function by giving it a `server` property:

`example.py`
```py
@base.cacofunc
async def example(message, client):
    '''
    **{0}example** [*additional data*]
    Sends a different message, depending on whether you provided [*additional data*] or not.
    *Example: `{0}example text`*
    '''
    if len(message.content.split()) == 1:
        await client.send_message(message.channel, 'You didn\'t provide any text beyond the command name.')
    else:
        await client.send_message(message.channel, 'You provided some extra information!')

example.server = 'Example Commands'
```

All functions with the same string in their `server` property are grouped together. If you don't want the command to appear in the `.help` function unless explicitly stated (as in `.help example`), you can hide the function by setting its `server` property to "hidden".

Now all you need to do is save and run, and the command will automatically be added to the bot's repertoire.