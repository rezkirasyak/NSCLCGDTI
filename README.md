# NSCLC-GDTI
Integrating Graph Convolutional Networks for Drug–Target Interaction Screening in Non-Small Cell Lung Cancer

**NSCLC-GDTI** is a graph convolutional network framework for predicting drug–target interactions (DTI) in non-small cell lung cancer (NSCLC). It combines drug molecular graphs (atom and bond information) and molecular fingerprints with protein features, including gene ontology node features and k-mer edges.

## Highlights
- 8,862 DrugBank drugs passing Lipinski's Rule of Five were screened
- 325 candidate drug compounds identified for NSCLC
- Achieved accuracy of 92.85% and AUC of 98.26%
- Molecular docking used to assess randomly sampled candidates

## Results
Candidate drugs for NSCLC: [`candidatedrugs.csv`](NSCLCGDTI/Result/candidatedrugs.csv)

## Data Availability
All data come from publicly accessible databases:

- **Training:** [BindingDB](https://www.bindingdb.org), filtered to NSCLC-associated proteins using [Open Targets](https://www.opentargets.org/) (association score > 0.5), giving 4,509 interactions across 22 proteins and 3,679 drugs
- **Decoys:** [DUD-E](https://dude.docking.org/)
- **Screening:** [DrugBank](https://go.drugbank.com/), from which 8,862 of 16,581 compounds were selected

## Publication
NSCLC-GDTI: A Graph Convolutional Network Model for Drug–Target Interaction Prediction in Non-Small Cell Lung Cancer
https://www.sciencedirect.com/science/article/pii/S1877050925027206

DOI: [10.1016/j.procs.2025.09.059](https://doi.org/10.1016/j.procs.2025.09.059)

## Citation
If you use the data or code of this research, kindly cite:

> Rasyak, M.R., Margaretha, F., Sari, A.N., Parikesit, A.A., & Pardamean, B. (2025). NSCLC-GDTI: A graph convolutional network model for drug–target interaction prediction in non-small cell lung cancer. *Procedia Computer Science*, 269, 1181–1190. https://doi.org/10.1016/j.procs.2025.09.059

## Reproduction
Set up a conda or Python environment, activate it, then run:

```bash
cd NSCLCGDTI
pip install -r requirements.txt
```

- A pre-trained model is available in the `model` folder.
- For the training code, refer to `main.py`.
