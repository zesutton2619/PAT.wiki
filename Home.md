# Welcome to: 
![image](https://github.com/zesutton2619/PAT/assets/93284379/72b42ada-5a91-40e2-a762-34abb652c085)

***

![image](https://github.com/zesutton2619/PAT/assets/93284379/73aee1f7-58e4-4385-883d-f1361cc39a26)
![image](https://github.com/zesutton2619/PAT/assets/93284379/dd3552a5-8dff-4291-b6c3-0ecffc870d24)

## Contents

1. [What is PAT?](https://github.com/zesutton2619/PAT/wiki/Home/_edit#what-is-pat)
2. [What is PAT for?](https://github.com/zesutton2619/PAT/wiki/_new#what-is-pat-for)
3. [What Problem does PAT solve?](https://github.com/zesutton2619/PAT/wiki/_new#what-problem-does-pat-solve)
4. [How does PAT accomplish Its Goals?](https://github.com/zesutton2619/PAT/wiki/_new#how-does-pat-accomplish-its-goals)

## What is PAT?
PAT which stands for Patent AI Technology, is a patent processor that compares a user uploaded patent to other patents of a type that the user selects. Then allows the user to interact with a chatbot that has context to the patent they uploaded and the most similar patent it was compared to. 

## What is PAT for?
PAT is for any company that wants to compare patents they are working on to patents that already been approved to see if there is a patent that is already similar. 

## What Problem does PAT solve?
PAT solves the problem of submitting a patent that might be similar to a preexisting patent that has already been approved. With our application, you can check your patent with patents that have already been approved to see how similar they are and why.

## How does PAT accomplish Its Goals?
PAT achieves its objectives through the calculation of text similarities between patents. It begins by preprocessing the patents, which involves tasks such as tokenization, removing stop words, and stemming. This preprocessing step prepares the documents for analysis. Next, the documents are transformed into TF-IDF (Term Frequency-Inverse Document Frequency) vectors. These vectors assign weights to each word based on its frequency in the document and rarity across the corpus. The TF-IDF vectors capture the distinctive characteristics of each patent. Finally, cosine similarity is computed using these TF-IDF vectors. Cosine similarity yields a score ranging from -1 (indicating complete dissimilarity) to 1 (indicating perfect similarity). This score serves as the text similarity percentage, providing insight into the degree of similarity between patents. 

![image](https://github.com/zesutton2619/PAT/assets/93284379/5fff9fb6-6df8-4209-a641-31154c5dda04)

[Source](https://www.baeldung.com/cs/ml-similarities-in-text) 

Then we give this text similarity score to an OpenAI assistant that has been given the patents, specific instruction, and prompt that we got through prompt engineering. To allow us to get a context similarity score because of the limitations of TF-IDF this gives a better result for the percentage of context similarity between the two patents. From here the user can chat with the OpenAI assistant about the scores and gain better insight into the patents. 

