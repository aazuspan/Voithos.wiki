### CREATING A NEW VOITHOS COMMAND

#### What Are Commands?
Commands are the backbone of Voithos' functionality. When a user asks Voithos to do something, that input is parsed for command keywords. If a command is recognized, the user input is passed to that command. The command determines and returns the appropriate response, which Voithos then gives to the user. 
Voithos was designed to be a platform that would allow developers to easily expand its capabilities by adding new commands. As such, the process of adding a new command is very simple.

#### How Do Commands Work?
All commands must have three components:

- A description of what the command does so the user knows when to use it
- A list of keywords that will trigger the command
- A method that returns a response based on user input

The description of a command tells the user what the command will do. If the user asks Voithos for a list of commands, or if the user looks in the Voithos documentation, they will see a list of commands and their descriptions.

The list of keywords is used to determine if a given command is what the user is asking for. For example, if a user asks Voithos to `search for rabbit food`, Voithos will look for matching keywords in its commands. If there is a command that recognizes the keyword `search for`, Voithos will use that command to respond. 

If a user input is recognized by a command and passed to that command, the command will need to respond to the user input. Each command will have a different method of responding, but every command must return a response. For example, if the Search command got a user input of `search for rabbit food`, it will return an HTML link to a Google search for `rabbit food`.

#### Writing a Command
Voithos commands are classes that inherit from a base Command class. That base class ensures that the new command has the required attributes and methods and recognizes its keywords. To use this base class, it must be imported.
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

##### Attributes
Each command must have at least two defined attributes.
```
    recognized_keywords = ['uppercase']
    help_description = 'Have Voithos repeat what you type, but in uppercase letters.'
```
###### Recognized Keywords
`recognized_keywords` is a list of strings of all keywords that will be recognized from user input. Usually this list will only contain 1 keyword, but more keywords can be added if appropriate. For example, the Hello command will recognize multiple keywords such as `hello, hi, greetings`. The important thing is not to use more keywords than are needed for a command, as this can lead to confusion about which command should be recognized. 
###### Help Description
`help_description` is a string that will be shown to the user if they ask for a list of commands. It should be brief but descriptive, and focus on what exactly the command will do. If the command is complicated, it can include an example usage. Unlike the docstring for the class, this should not include technical information as it is meant to help users rather than developers.
###### User Input
Whenever a command is called, the user input that was matched to the command is saved in `self.user_input`. This functionality is handled by the Command superclass, and should be used by the subclass to respond to the input.
###### Other
For more complex commands, it is very likely that you will need more attributes than what is listed above. 
##### Methods
Each command must have at least one defined method.
```
    def respond(self):
        response = self.user_input.upper()
        return response
```
###### Respond
`respond` is called by `CommandHandler` whenever a command recognizes a user input. The `respond` method must use the user input that the command recognized (see [User Input](#User-Input)) to create a string response that will be returned to Voithos and will be given to the user. 

###### Other
For more complex commands, it is highly recommended that functionality is split into multiple methods which can be called by `respond`.

##### Example
This is an example of a completed command called Uppercase:
```
from Voithis.commands.Command import Command

class Uppercase(Command): 
    """
    This command returns a user input in uppercase
    """
    recognized_keywords = ['uppercase']
    help_description = 'Have Voithos repeat what you type, but in uppercase letters.'
    
    def respond(self):
        response = self.user_input.upper()
        return response
```