### Why Retrain?
The Natural Language Processing (NLP) engine is responsible for recognizing which command corresponds to a user query. The NLP is trained using the utterances associated with each command. Whenever a new command is added or the utterances of an existing command are modified, the NLP engine must be retrained to recognize the new inputs.

### How to Retrain
Retraining is handled by a single Python script.
- Close the dev server if it is running locally. 
- cd into the voithos_django directory that contains `manage.py`
- Run `python -m Voithos.utilities.train_commands`
- This will take a few seconds to retrain the NLU and save a local copy of the engine. 
- When you run the dev server again, any new commands should be recognized by Voithos