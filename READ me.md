# Finding bad training data in a translationese classifier

A small pilot study: if 20% of the training labels are wrong, which method finds them, and does removing them help?

It connects two papers:
- **Wein et al. (ACL 2026)**, on detecting translated English
- **Vitel and Chhabra (ICLR 2026)**, on finding harmful training examples in language models

## Method
- **Data:** ENNTT corpus, 14,000 four-sentence chunks (half original English, half translated from 7 languages)
- **Models:** TF-IDF + logistic regression (Part 1), fine-tuned ELECTRA-small (Part 2)
- **Test:** flip 20% of the training labels, remove the 30% that look most harmful, retrain
- **Fair split:** no speaker appears in more than one of training, validation and test
- **Repeats:** 5 random seeds in Part 1, 3 in Part 2

## Part 1: simple model (5 seeds)

| Method | Wrong labels found | Test macro F1 |
|---|---|---|
| No removal | n/a | 0.829 |
| Random | 31% | 0.818 |
| Mean influence | 50% | 0.538 |
| Vote influence | 75% | 0.809 |
| Loss | 83% | 0.827 |
| Perfect labels | n/a | 0.863 |

### What I learned from Part 1
- In this project, I used a model that guesses if English text is original or translated. I made 20% of the training labels wrong on purpose and compared four different ways to identify them.
- Out of the four methods, loss detected the most wrong labels at 83%, followed by vote at 75% and mean at 50%. Random detected the fewest, at 31%. Loss is a simple method, but it worked best.
- In contrast, the mean method weakened the model: F1 dropped from 0.829 to 0.538. In every seed, it removed almost only one class.
- Altogether, removing data did not improve the score. Even the best method, loss, scored 0.827, compared with 0.829 when nothing was removed. I think this is because I removed 30% of the data while only 20% of the labels were wrong, so some good data was also removed.
- I was surprised that the mean method scored much lower than random, even though random removal is only guessing.

## Part 2: ELECTRA-small (3 seeds)

| Method | Wrong labels found | Test macro F1 |
|---|---|---|
| No removal | n/a | 0.815 |
| Random | 31% | 0.776 |
| Mean influence | 80% | 0.805 |
| Vote influence | 79% | 0.802 |
| Loss | 79% | 0.803 |
| Perfect labels | n/a | 0.845 |

**Main finding:** the mean method failed with the simple model but not with ELECTRA, so the result depended on the model. No removal method beat doing nothing in either part.

## Run it
- **Part 1:** open `translationese_influence.ipynb` in Google Colab and choose Runtime > Run all. No GPU is needed.
- **Part 2:** open `electra_influence.ipynb`, turn on a T4 GPU, set `QUICK = False`, and run all. It took about 15 minutes.

## Limits
One corpus, artificial label noise, and few seeds. ELECTRA influence uses only the last layer. The vote method is a simplified version of the paper's idea, not its official code. Next step: test earlier layers.

## Credits
Data: Nisioi et al. (2016), ENNTT. I used an AI assistant (Claude) for the experiment design, code and editing. I ran the experiments and wrote the first draft of the findings myself.
