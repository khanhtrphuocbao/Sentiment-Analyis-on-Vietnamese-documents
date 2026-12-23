# Opinion-span detection in Vietnamese product reviews

Marks the exact words in a smartphone review that express an opinion, and labels them with aspect and polarity, for example `CAMERA#NEGATIVE`. Team course project on UIT-ViSD4SA.

## Method

Sequence labelling in IOB format: contextual vectors from the last two layers of a pretrained model feed a BiLSTM-CRF.

## Results

Aspect#Polarity extraction, from Table 3 of [the report](report.pdf). A span counts only on an exact match.

| Model | Precision | Recall | F1 |
| --- | ---: | ---: | ---: |
| Dataset authors' BiLSTM-CRF baseline | 0.468 | 0.454 | 0.457 |
| BiLSTM + PhoW2V | 0.280 | 0.430 | 0.349 |
| BiLSTM-CRF + PhoW2V | 0.495 | 0.121 | 0.194 |
| BiLSTM-CRF + PhoBERTv1 | 0.413 | 0.540 | 0.468 |
| **BiLSTM-CRF + PhoBERTv2, word-segmented** | 0.459 | 0.577 | **0.511** |

The best model gains 5.4 F1 points over the baseline. Results vary widely by label: positive camera opinions reach 0.79, while negative storage and neutral screen opinions score 0. The report attributes this to label imbalance.

The XLM-RoBERTa row is left out because its F1 in the report (0.46) does not match its precision and recall (0.48 and 0.53).

## Files

- `dataset/`: train, dev and test splits (7,784 / 1,113 / 2,225 reviews)
- `source code/pretrained_model.ipynb`: PhoBERT and XLM-RoBERTa models
- `source code/BiLSTM_BiLSTM-CRF.ipynb`: word-embedding models
- `report.pdf`: report in Vietnamese

## Authors

Quy Hoang Nguyen, Van T. M. Nguyen, Tien Minh Nguyen, Khanh P. B. Truong, Kiet Van Nguyen. University of Information Technology, VNU-HCM.
