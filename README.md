
# NER for pre-modern Serbian Cyrillic: Using LLMs

This repository contains Jupyter notebooks and data for training, running inference, and evaluating Named Entity Recognition (NER) models for pre-modern Serbian. The main workflows are: generating synthetic data, fine-tuning BERTić and XLM-RoBERTa models with various training sources, running inference, and performing standalone evaluations.

## Repository layout

- `data/` — datasets and synthetic data
	- `training/` — `train.json`, `dev.json`, `test.json`
	- `syntetic/` — synthetic datasets and training variants
	- `evaluation/` — evaluation datasets used by standalone evaluation notebooks
- `output/` — model outputs, predictions, and exported artifacts

## Quickstart

Prerequisites: Python 3.8+ and typical ML libraries. Example minimal install:

```bash
python -m venv venv
venv\Scripts\activate
pip install --upgrade pip
```

Open the notebooks with Jupyter Lab or Notebook and run the cells in order. Output files and model artifacts are saved to `output/` by the notebooks.

## Workflows

### Generate synthetic data

- Notebook: [generate_synthetic_data.ipynb](generate_synthetic_data.ipynb)
- Purpose: produce synthetic training examples saved under `data/syntetic/` (e.g. `synthetic_dataset.json`, `training_synthetic_30.json`, `training_synthetic_50.json`, `training_synthetic_100.json`).

### Fine-tune models

- BERTić notebooks:
	- [finetune_bertic_ner_non_synthetic.ipynb](finetune_bertic_ner_non_synthetic.ipynb)
	- [finetune_bertic_ner_synthetic_30.ipynb](finetune_bertic_ner_synthetic_30.ipynb)
	- [finetune_bertic_ner_synthetic_50.ipynb](finetune_bertic_ner_synthetic_50.ipynb)
	- [finetune_bertic_ner_synthetic_100.ipynb](finetune_bertic_ner_synthetic_100.ipynb)

- XLM-RoBERTa notebooks:
	- [finetune_xlm_roberta_ner_non_synthetic.ipynb](finetune_xlm_roberta_ner_non_synthetic.ipynb)
	- [finetune_xlm_roberta_ner_synthetic_30.ipynb](finetune_xlm_roberta_ner_synthetic_30.ipynb)
	- [finetune_xlm_roberta_ner_synthetic_50.ipynb](finetune_xlm_roberta_ner_synthetic_50.ipynb)
	- [finetune_xlm_roberta_ner_synthetic_100.ipynb](finetune_xlm_roberta_ner_synthetic_100.ipynb)

- Purpose: fine-tune models on different combinations of real and synthetic datasets. Each notebook logs training configuration and saves checkpoints / exported models to `output/`.

### Inference

- Notebooks: [inference_bertic.ipynb](inference_bertic.ipynb), [inference_xlm-roberta.ipynb](inference_xlm-roberta.ipynb)
- Purpose: load a trained model and run predictions on held-out or custom data.

### Standalone evaluation

- Notebooks: [standalone_evaluation_bertic.ipynb](standalone_evaluation_bertic.ipynb), [standalone_evaluation_xlm-roberta.ipynb](standalone_evaluation_xlm-roberta.ipynb)
- Purpose: compute in-domain evaluation results.


## Authors

- [Marija Đokić Petrović](https://marijadjokicpetrovic.com/)
- [Vladimir Polomac](https://en.kg.ac.rs/teachers_teacher.php?fakultet_je=11&nast_je=82)
- [Mihailo St. Popović](http://www.oeaw.ac.at/oeaw/staff/popovic-mihailo)

## License

See [LICENSE](LICENSE) for details.