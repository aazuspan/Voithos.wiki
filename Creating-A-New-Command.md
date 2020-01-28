### What Are Commands?
Commands are the backbone of Voithos' functionality. When a user asks Voithos to do something, that input is parsed by a Natural Language Understanding (NLU) engine to determine what command should respond. That command determines and returns the appropriate response, which Voithos then gives to the user. 
Voithos was designed to be a platform that would allow developers to easily expand its capabilities by adding new commands. As such, the process of adding a new command is very simple.

#### Example
This is an example of a completed command called Uppercase:
```
from Voithis.commands.Command import Command

class Uppercase(Command): 
    """
    This command returns a user input in uppercase
    """
    name = 'uppercase'
    utterances = [
        'Make this sentence uppercase',
        'Write this in uppercase, please',
        'uppercase',
        'convert to uppercase!'
    ]
    help_description = 'Have Voithos repeat what you type, but in uppercase letters.'
    
    def respond(self):
        response = self.user_input.upper()
        return response
```
A description of each part of this command is given below. 

### How Do Commands Work?
All commands must have four components:

- A unique name that is not used by any other command
- A list of example usages (or utterances)
- A description of what the command does so the user knows when to use it
- A method that returns a response based on user input

Each command needs a unique name that allows the NLU engine to identify it and call it, as well as to show the user a list of commands.

The list of utterances is used to train the NLU engine to recognize when a user wants a particular command.

The description of a command tells the user what the command will do. If the user asks Voithos for a list of commands, or if the user looks in the Voithos documentation, they will see a list of commands and their descriptions.

Lastly, the respond method allows the command to give Voithos a response to a user input. For example, if the Search command got a user input of `search for rabbit food`, it will return an HTML link to a Google search for `rabbit food`.

### Writing a Command
Voithos commands are classes that inherit from a base Command class. That base class ensures that the new command has the required attributes and methods. To use this base class, it must be imported.
```
from Voithis.commands.Command import Command
```
Now that the base class is imported, the new command class can be created. This guide will walk through the creation of an 'Uppercase' command. This is a pretty worthless command, but will illustrate the basics of creating a new command.
```
class Uppercase(Command):
    """
    This command returns a user's input in uppercase.
    """
```
All commands should include a docstring explanation of what the command does. This is designed to let other developers know about the class, and can contain technical information. 

#### Attributes
Each command must have at least three defined attributes.
```
    name = 'uppercase'
    utterances = [
        'Make this sentence uppercase',
        'Write this in uppercase, please',
        'uppercase',
        'convert to uppercase!'
    ]
    help_description = 'Have Voithos repeat what you type, but in uppercase letters.'
```
##### Name
`name` is a string name for this command. Each command must have a unique name. These names are show to the user, so they should be readable and accurately represent the command. 
##### Utterances
`utterances` is a list of strings of representing how an end user is expected to call the command. This example calls are used to train the NLU engine to recognize similar user inputs. The more utterances that are provided, the more likely it is that the NLU engine will be able to recognize the correct command. Utterances should include as much variety as possible to cover the various ways in which users are likely to call commands.
##### Help Description
`help_description` is a string that will be shown to the user if they ask for a list of commands. It should be brief but descriptive, and focus on what exactly the command will do. If the command is complicated, it can include an example usage. Unlike the docstring for the class, this should not include technical information as it is meant to help users rather than developers.
##### User Input
Whenever a command is called, the user input that was matched to the command is saved in `self.user_input`. This functionality is handled by the Command superclass, and should be used by the subclass to respond to the input.
##### Other
For more complex commands, it is very likely that you will need more attributes than what is listed above. If you look at the command superclass, you will find that `user_input` is actually contained within a dictionary that is passed to the command every time the user submits a query. Adding more elements to this dictionary is possible by modifying `chat.js`. If new elements are added to the dictionary, a getter property should be added to the Command class, following the pattern of `Command.user_input`.  
#### Methods
Each command must have at least one defined method.
```
    def respond(self):
        response = self.user_input.upper()
        return response
```
##### Respond
`respond` is called by `CommandHandler` whenever a command recognizes a user input. The `respond` method must use the user input that the command recognized (see [User Input](#User-Input)) to create a string response that will be returned to Voithos and will be given to the user. 

##### Other
For more complex commands, it is highly recommended that functionality is split into multiple methods which can be called by `respond`.

### Retraining the NLU Engine
Whenever a new command is added or the utterances are modified for an existing command, the NLU Engine must be retrained to recognize that command. If your new command is not being recognized, an untrained NLU engine is the most likely cause. Instructions for retraining the NLU are found [here](https://github.com/aazuspan/Voithos/wiki/Retraining-the-NLU-Engine).