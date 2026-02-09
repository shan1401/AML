# AML

AML Typology Inference & Explainability Engine

Dataset: Paysim
Unsupervised/semi-supervised

Input:
nameOrig (customer / account)
nameDest (counterparty)
amount
timestamp / step
isFraud (only for training / validation)


A post-detection AI layer that infers money-laundering typologies from transaction behavior and networks, and explains alerts in investigator-friendly language.

✔ Behavioral profiling — learned from data distribution
✔ Proxy scores — rule/heuristic driven
✔ Logistic regression — trained to score confidence
✔ No direct fraud label training except for calibration

Output:
Raw rule alert VS Rule + explainability + typology


Enrich alerts table with:
typology
confidence
narrative


