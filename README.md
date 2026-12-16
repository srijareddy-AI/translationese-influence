# Finding bad training data in a translationese classifier

A small pilot study: if 20% of the training labels are wrong, which method finds them, and does removing them help?

It connects two papers:
- **Wein et al. (ACL 2026)**, on detecting translated English
- **Vitel and Chhabra (ICLR 2026)**, on finding harmful training examples in language models

## Method
- **Data:** ENNTT corpus, 14,000 four-sentence chunks (half original English, half translated from 7 languages)
- **Model:** TF-IDF + logistic regression
- **Test:** flip 20% of the training labels, remove the 30% that look most harmful, retrain
- **Fair split:** no speaker appears in more than one of training, validation and test
- **Repeats:** 5 random seeds

## Results

| Method | Wrong labels found | Test macro F1 |
|---|---|---|
| No removal | n/a | 0.829 |
| Random | 31% | 0.818 |
| Mean influence | 50% | 0.538 |
| Vote influence | 75% | 0.809 |
| Loss | 83% | 0.827 |
| Perfect labels | n/a | 0.863 |

## What I learned
- In this project, I used a model that guesses if English text is original or translated. I made 20% of the training labels wrong on purpose and compared four different ways to identify them.
- Out of the four methods, loss detected the most wrong labels at 83%, followed by vote at 75% and mean at 50%. Random detected the fewest, at 31%. Loss is a simple method, but it worked best.
- In contrast, the mean method weakened the model: F1 dropped from 0.829 to 0.538. In every seed, it removed almost only one class.
- Altogether, removing data did not improve the score. Even the best method, loss, scored 0.827, compared with 0.829 when nothing was removed. I think this is because I removed 30% of the data while only 20% of the labels were wrong, so some good data was also removed.
- I was surprised that the mean method scored much lower than random, even though random removal is only guessing.

## Run it
Open `translationese_influence.ipynb` in Google Colab and choose Runtime > Run all. No GPU is needed. The data downloads by itself.

## Limits
One corpus, a simple linear model, and artificial label noise. The vote method is a simplified version of the paper's idea, not its official code. Next step: repeat with ELECTRA.

## Credits
Data: Nisioi et al. (2016), ENNTT. I used an AI assistant (Claude) for the experiment design, code and editing. I ran the experiments and wrote the first draft of the findings myself.
