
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


## Mission 03 – Make It Speak Badly

### Checkpoint Evidence
The Bigram Language Model was created successfully and generated text before and after training. Both models trained without errors, and the training loss decreased.

### Experiment
I trained one model for 20 steps and another for 500 steps using the same starting weights. The 20-step model generated mostly random characters with very little recognizable structure. The 500-step model produced more recognizable word-like combinations, better spacing, and some punctuation. However, it still contained misspelled words and nonsense. The loss also decreased from 4.7749 to 2.5520 for the 500-step model, compared to a smaller decrease from 4.6982 to 4.4906 for the 20-step model. This showed me that training longer helped the model learn more patterns from the text.

### Comprehension Questions

**1. Why build a bigram model first when we know it will be bad?**

We build a bigram model first because it gives us a simple way to understand how a language model predicts the next character. It helps us learn the basics of training, predictions, and loss before moving on to more complicated models.

**2. What are logits?**

Logits are the raw scores the model produces for each possible next character. The model uses these scores to figure out which characters are more likely to come next.

**3. What are the five important actions in the training loop?**

The five main actions are getting a batch of training data, running it through the model, calculating the loss, clearing the previous gradients, and using backpropagation and the optimizer to update the model's weights.

### Screenshots
- Bigram model creation
- Random generation before training
- Training loss comparison
- 20-step vs. 500-step generation comparison


## Mission 04 – Give It a Memory

### Checkpoint Evidence
Token embeddings, positional embeddings, causal averaging, and the output layer were created successfully. The checkpoint passed with token IDs shaped (32, 64), token vectors shaped (32, 64, 32), context vectors shaped (32, 64, 32), and logits shaped (32, 64, 65).

### Experiment
I replaced the causal averaging matrix with an identity matrix and compared the results. Causal averaging produced a loss of 4.2470, while the identity matrix produced a loss of 4.5629. The causal version also produced different predictions because it could use information from earlier characters. The identity matrix only allowed each position to use its own character. This showed me why context is important when predicting what comes next.

### Comprehension Questions

**1. Why is a token ID not enough? Why do we need embeddings?**

A token ID is just a number assigned to a character. Embeddings turn those numbers into vectors that the model can work with and learn from. This gives the model a better way to recognize relationships between characters.

**2. Why is position information necessary?**

Position information is important because the order of words and characters changes their meaning. For example, "dog bites man" and "man bites dog" use the same words but mean different things. Position embeddings help the model understand that order.

**3. What does the lower-triangular matrix enforce?**

The lower-triangular matrix makes sure each position can only use information from itself and earlier positions. It prevents the model from looking ahead at future characters when making predictions.

### Screenshots
- Token and positional embeddings
- Causal averaging output
- Mission 04 checkpoint passed
- Identity vs. causal averaging experiment


## Mission 05 – Teach It What Matters

### Checkpoint Evidence
A causal self-attention head was created successfully. The output shape was (32, 64, 16), and the attention weights had a shape of (32, 64, 64). The attention map was lower triangular, and the maximum future attention weight was 0.0. The checkpoint passed.

### Experiment
I temporarily removed the causal mask and inspected the attention map. Without the mask, the model was able to assign attention to future positions. The maximum future attention weight was 0.2214. This demonstrated why the causal mask is important. Without it, the model could see future information during training, which would make its predictions misleading.

### Comprehension Questions

**1. What are query, key, and value in one sentence each?**

A query is what the current position is looking for, a key helps determine how important another position is, and a value contains the information that gets passed along when attention is calculated.

**2. Why do we scale the dot products by head_size ** -0.5?**

We scale the dot products to keep the numbers from getting too large. This helps softmax produce more balanced attention weights instead of putting almost all the attention on one position.

**3. Why must the mask be applied before softmax?**

The mask must be applied before softmax so future positions are removed from the calculations completely. If we apply it afterward, future positions could still receive attention.

### Screenshots
- Attention head output
- Lower-triangular attention map
- Mission 05 checkpoint passed
- Attention map with causal mask removed


## Mission 06 – Assemble the Transformer

### Checkpoint Evidence
The complete GPT-style Transformer was created successfully with 816,705 parameters. It used 128 embedding dimensions, 4 attention heads, 4 Transformer layers, and 0.15 dropout. The model passed the input and output shape checkpoint with logits shaped (32, 64, 65).

### Experiment
I trained the Transformer for 500 steps. The initial loss was 4.2801, and the loss decreased to 2.3305 by step 500. I then generated 500 characters using the trained model. The output included recognizable character names, dialogue formatting, and some Shakespeare-style language, although it still contained spelling and grammar mistakes. This showed me how combining attention, feed-forward networks, and residual connections can help a language model learn more complex patterns.

I compared Transformer models using 1, 2, and 4 layers without training them. The 1-layer model had 223,041 parameters, the 2-layer model had 420,929 parameters, and the 4-layer model had 816,705 parameters.

The number of parameters increased as more layers were added. I expected the 4-layer model to train the slowest because it has the most parameters and requires more calculations. The 1-layer model should train the fastest, while the 2-layer model should be somewhere in between.

### Comprehension Questions

**1. What does multi-head attention add compared with one attention head?**

Multi-head attention allows the model to look at information in different ways at the same time. Each head can learn different relationships between characters and use that information to improve predictions.

**2. Why use residual connections?**

Residual connections help information move through the network without getting lost. They also make it easier to train deeper models.

**3. What does the feed-forward network do after attention?**

The feed-forward network processes the information collected by attention and helps the model learn more complex patterns before passing it to the next layer.

### Screenshots
- Transformer components created
- Complete GPT model created
- Mission 06 checkpoint passed
- Transformer training results
- Generated Shakespeare-style text


## Mission 07 – Final Transformer Evaluation

### Checkpoint Evidence
A fresh Transformer was evaluated before training. Its initial training loss was 4.2895 and validation loss was 4.2925. The model was trained for 1,500 steps, reducing training loss to 1.8952 and validation loss to 2.0047.

### Experiments
I compared text generation at temperatures 0.5, 1.0, and 1.5. Lower temperatures produced more predictable text, while higher temperatures produced more random output.

I also tested the trained Transformer using LERA and ROMEO prompts. The model generated Shakespeare-style dialogue with recognizable character names and sentence structure.

Finally, I compared a random Transformer, a trained Bigram model, and the trained Transformer. The trained Transformer produced more recognizable dialogue patterns than the other models.

### Model Saved
The trained Transformer was saved as final_gpt_model.pt. The saved file contains the model weights, vocabulary mappings, and architecture settings.

### Comprehension Questions

**1. Why do we separate training and validation data?**

We separate training and validation data so we can test how well the model works with text it has not trained on. This helps us see if the model is learning patterns instead of just memorizing the training data.

**2. What does temperature control?**

Temperature controls how predictable or random the generated text is. A lower temperature makes the model more predictable, while a higher temperature makes its output more random.

**3. Why save the trained model?**

Saving the trained model allows us to use it again without having to train it from scratch. It also gives us a way to keep our progress and share the model.

### Screenshots
- Untrained Transformer baseline
- Training and validation loss
- Temperature experiment
- Saved model
- LERA and ROMEO prompt tests
- Three-model comparison
