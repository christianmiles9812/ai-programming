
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


## Mission 02 – Invent an Alphabet

### Checkpoint Evidence
The character tokenizer successfully converted text into integer IDs and decoded them back into the original text. The vocabulary contained 65 unique characters. The batch checkpoint passed with input and target shapes of (32, 8), and the shifted-target assertion passed.

### Experiment
I changed BLOCK_SIZE from 8 to 64 and compared the decoded outputs. With a block size of 8, the model received only 8 characters of context. With a block size of 64, it received 64 characters and could see a much longer section of text. The vocabulary stayed at 65 characters because changing the block size does not change the available characters. This showed me how context length affects the amount of information available to the model.

### Comprehension Questions

**1. Why do we use character tokens instead of words or subwords in this project?**

We use character tokens because they are simpler to work with and easier to understand when building a language model from scratch. It also gives us a smaller vocabulary and lets the model learn how individual characters form words.

**2. What does it mean if encode → decode changes the phrase?**

It means something went wrong during the conversion process. The tokenizer should be able to convert text into numbers and back without changing the original phrase. If the phrase changes, some information may have been lost.

**3. What does BLOCK_SIZE control, and what does BATCH_SIZE control?**

BLOCK_SIZE controls how many characters the model can look at when making its next prediction. BATCH_SIZE controls how many separate training examples are processed at the same time.

### Screenshots
- Tokenizer vocabulary and encode/decode output
- Batch input and target shapes
- Mission 02 checkpoint passed
- BLOCK_SIZE 8 vs. 64 experiment
