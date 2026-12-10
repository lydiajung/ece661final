# Spoofing as an Adversarial Patch Attack (ECE 661)

Code for our ECE 661 (Fall 2026) final project. We attack CNN, MLP and LSTM price-direction models on FI-2010 with a few fake orders near the best prices (PGD), compare against random orders, test transfer between models, and evaluate adversarial training. See the report for details.

1. Create a `data/` folder in the repo (it is not tracked by git). Download `data/data.zip` (FI-2010) from the [DeepLOB repo](https://github.com/zcakhaa/DeepLOB-Deep-Convolutional-Neural-Networks-for-Limit-Order-Books/tree/master/data) and unzip `Train_Dst_NoAuction_DecPre_CF_7.txt` and `Test_Dst_NoAuction_DecPre_CF_7.txt` into `data/`.
2. Run `attack.ipynb` top to bottom (numpy, torch, matplotlib). Trained models go to `data/`, plots to `figures/`.
