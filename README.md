# ME 405: Fine-Tuning FLAN-T5

This repository contains the superalloy and college football fine-tuning experiments and the assignment report.

## Files

- [Superalloy notebook](T5_Fine_Tuning_Kerstiens.ipynb) ([Open in Colab](https://colab.research.google.com/github/clkerst/ME_405_Fine_Tuning/blob/main/T5_Fine_Tuning_Kerstiens.ipynb))
- [College football notebook](T5_College_Football_Kerstiens.ipynb) ([Open in Colab](https://colab.research.google.com/github/clkerst/ME_405_Fine_Tuning/blob/main/T5_College_Football_Kerstiens.ipynb))
- [Final report (PDF)](HW_2_ME405_CalebKerstiens.pdf)

## Results

The superalloy experiment achieved 5/5 correct factual responses after 200 and 250 epochs (one truncated response). The college football experiment achieved 5/5 direct and 4/5 indirect answers after 200 epochs; final training loss was 0.0019. The base model scored 0/5 on both sets.

## Running the notebooks

Open a notebook in Google Colab, select a GPU runtime, and run the cells in order. Saved notebook outputs are included, but trained model weights are not distributed. Retraining is needed to recreate them.
