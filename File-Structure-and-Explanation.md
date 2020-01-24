**voithos_django/Voithos/**: Contains all backend functionality for Voithos
- **commands/** - All Voithos commands, which are used to respond to user input
  - **Command.py** - Superclass for all commands. Handles individual command recognition and implements subclass requirements.
- **tests/** - Unit tests for Voithos
- **utilities/** - General utilities that are used multiple times by Voithos
- **CommandHandler.py** - The class responsible for handling commands by loading them, choosing which should respond to a user input, and calling them
- **Voithos.py** - Basic Voithos functionality

**voithos_django/voithos_django**: Global Django settings

**voithos_django/chat**: Django 'chat' app that handles direct chat interaction between the user and Voithos