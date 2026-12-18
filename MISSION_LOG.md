
# LLM Final Project Part 2 – Mission Log

## Mission 01 – Find the Signal

### Checkpoint Evidence
The Tiny Shakespeare dataset loaded successfully with 1,115,394 total characters. The training split contained 1,003,854 characters (90%), and the validation split contained 111,540 characters (10%). All three checkpoint assertions passed, displaying "Mission 1 passed."

### Experiment
I printed three samples from different positions in the dataset (0%, 50%, and 90%). The samples showed speaker names such as First Citizen, GREMIO, and BAPTISTA. I also noticed line breaks separating dialogue, punctuation such as commas and periods, capitalization at the beginning of sentences, and repeated words and phrases. These patterns could help the model learn how Shakespeare's text is structured.

### Comprehension Questions

**1. What is the model's training objective?**

The model's training objective is to predict the next character or token based on the text it has already seen. It learns patterns from the training data so it can make better predictions.

**2. Which split changes the weights?**

The training split changes the model's weights because that is the data used to teach the model. The validation split is only used to check how well the model performs.

**3. Why keep validation separate?**

We keep validation separate so we can test the model using text it has not trained on. This helps us see if the model is actually learning patterns instead of just memorizing the training data.

### Screenshots
- Dataset character counts
- Mission 01 checkpoint passed
- Three text samples from the experiment
