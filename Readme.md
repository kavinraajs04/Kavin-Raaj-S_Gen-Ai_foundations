# LAB Assignment 1 - Reflection Answers

## Question 1: The Vector Conflict

The dot product similarity score may show similarity between Sentence 1 and Sentence 2 because both contain the word "light". CountVectorizer only counts word occurrences and does not understand meanings. Therefore, even though "light" refers to food texture in one sentence and illumination in another, the model treats them as the same feature. This creates a false similarity relationship.

---

## Question 2: The Context Blindspot

Bag-of-Words converts text into simple word counts and ignores context. It cannot determine the intended meaning of a word based on surrounding words. This becomes a major problem for search engines and chatbots because understanding user intent requires contextual knowledge. Semantic meaning and polysemy are completely lost.

---

## Question 3: The GenAI Architectural Fix

Modern Large Language Models such as GPT and LLaMA use context-aware embeddings generated through Self-Attention mechanisms. Self-Attention allows each word to consider neighboring words before generating its representation. As a result, the word "light" receives different embeddings depending on whether it refers to illumination, food texture, or weight. This enables much better language understanding than static vector methods.