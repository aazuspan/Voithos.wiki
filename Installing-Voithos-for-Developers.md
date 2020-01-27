### Downloading Voithos
Run `git clone https://github.com/aazuspan/Voithos.git` to download all files to a local drive.

### Installing dependencies
In order to run a Voithos dev server, you must have access to the same libraries in the same versions that Voithos runs on. To simplify managing these dependencies, this project uses pipenv. 

- `pip install pipenv`
- cd into the Voithos root directory where Pipfile.lock is located
- `pipenv install`
  - This installs the correct version of all dependencies for Voithos
  - It is recommended that you do this inside of a virtual environment to simplify dependencies and ensure incompatible libraries aren't installed.
- `python -m snips_nlu download en`
  - This downloads a language pack that the Natural Language Processing library requires in order to recognize commands
- cd into the voithos_django directory where `manage.py` is located
- Run `python -m Voithos.utilities.train_commands`
  - This will train the Natural Language Processing library and build a local copy of the NLP engine, allowing Voithos to recognize commands
  - This step will be repeated any time that changes are made to commands (see [retraining](https://github.com/aazuspan/Voithos/wiki/Retraining-the-NLP-Engine))

### Running Voithos
With Voithos installed, you can [run a development server](https://github.com/aazuspan/Voithos/wiki/Running-a-Development-Server) to test changes made on your local system. 