# Scientific Image Forgery Detection

This repository contains a Jupyter notebook (`main.ipynb`) to train a binary classifier that distinguishes authentic vs forged scientific images and produce a submission file.

## What exists
- `forgery_detection/main.ipynb` — full pipeline: imports, dataset, model, training, inference.
- `data/` — expected local dataset folder (see layout below).
- `model/` — where the best model is saved by training (`best_model.pt`).
- `submission.csv` — raw inference output (image_id,has_forgery).
- `submission_fixed.csv` — converted to sample format (case_id,annotation).

## Expected data layout
Place your data under `forgery_detection/data/`:

```
data/
  train/
    train_images/
      authentic/   # images (e.g. 1.png, 2.png ...)
      forged/
  test/
    test_images/    # images to predict (e.g. 45.png)
```

## Quick start (macOS)
1. Create a virtual environment and activate it (zsh):

```bash
python3 -m venv .venv
source .venv/bin/activate
```

2. Install dependencies:

```bash
pip install -r forgery_detection/requirements.txt
```

3. Open the notebook in Jupyter or VS Code and run cells sequentially:

- Run the imports/config cell.
- Verify data detection cell prints dataset counts.
- Run dataset/dataloader cells.
- Run model creation and training cells.
- Run inference cell to produce `submission.csv` and `submission_fixed.csv`.

## Notes about outputs
- `submission.csv` contains `image_id,has_forgery` (0 or 1).
- `submission_fixed.csv` contains `case_id,annotation` matching the sample (`45,authentic` or `45,forged`).
- `model/best_model.pt` is saved during training when validation accuracy improves.

## Tips to improve performance
- Use GPU: ensure CUDA runtime available and notebook will detect via `torch.cuda.is_available()`.
- Increase `batch_size` and number of epochs when using GPU.
- Use a stratified train/val split to keep class balance.
- Try stronger augmentations or pretrained backbones (ResNet50, EfficientNet).
- Consider class weights or oversampling if classes are imbalanced.

## Reproducing the final submission file
The notebook contains a small cell that converts `submission.csv` to `submission_fixed.csv` by stripping file extensions and mapping `0->authentic`, `1->forged`.

## Troubleshooting
- If you see `IsADirectoryError` when running cells, check the `TRAIN_DIR` / `TEST_DIR` paths and ensure they point to the subfolders containing images (e.g., `test/test_images`).
- If a `DataLoader` worker exits unexpectedly, try `num_workers=0` in the DataLoader for debugging.

## Contact
If you want, I can:
- Add more evaluation metrics and plots (confusion matrix, ROC),
- Implement stratified splitting and class balancing,
- Save prediction probabilities instead of binary labels.


---
Generated automatically — update as needed.
# Forgery Detection (Estrutura do projeto)

Esta é a estrutura inicial do projeto de detecção de falsificações.

Estrutura esperada:

faca: forgery_detection/                ← pasta principal do projeto
│
├── data/                         ← onde ficam os dados (no teu caso, no pendrive)
│   ├── train/                    ← imagens de treino (com falsificações)
│   ├── masks/                    ← máscaras binárias (0 = fundo, 1 = falsificação)
│   └── test/                     ← imagens para gerar submissão (sem rótulos)
│
├── model/                        ← onde salvarás o modelo treinado (.pt)
│   └── best_model.pt (gerado após treino)
│
├── submission.csv                ← arquivo final de submissão pro Kaggle
│
└── main.ipynb                    ← notebook principal (com o código)

Observações:
- Coloque a pasta `data/` no teu pendrive e atualize a variável `DATA_DIR` no `main.ipynb`.
- `model/` contém os checkpoints (não versionar arquivos grandes no Git).

Como começar:
1. Copie os dados para `data/` (train, masks, test).
2. Instale dependências: veja `requirements.txt`.
3. Abra `main.ipynb` e ajuste caminhos antes de rodar.
