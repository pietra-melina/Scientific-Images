# 🧬 Scientific Image Forgery Detection  
> **Kaggle Competition: [Recod.AI/LUC - Scientific Image Forgery Detection](https://www.kaggle.com/competitions/recodai-luc-scientific-image-forgery-detection)**  

Detectar manipulações fraudulentas em imagens científicas — protegendo a integridade da pesquisa, um pixel de cada vez.

---

## 📖 Sobre o Projeto

Este repositório implementa um modelo de **segmentação de imagens** para detectar **copy-move forgeries** (regiões duplicadas) em figuras biomédicas.  
O modelo é treinado e avaliado no contexto da competição oficial da **Kaggle**, organizada pelo **Recod.AI** e **IEEE Signal Processing Society**.

> O objetivo é identificar *fraudes científicas* em imagens publicadas, destacando áreas copiadas e coladas com precisão de pixel.
>
> 
---

## ⚙️ Tecnologias Utilizadas

- **Python 3.10+**
- **PyTorch** — framework principal de deep learning  
- **Albumentations** — data augmentation avançado  
- **segmentation-models-pytorch (SMP)** — modelos prontos de segmentação (U-Net, DeepLabV3, etc.)
- **NumPy / Pandas / Matplotlib / Seaborn** — análise e visualização
- **OpenCV / PIL / skimage** — processamento de imagens
- **tqdm** — progress bars bonitas 😄

---

## 🔍 Estrutura do Código

| Etapa | Descrição |
|:------|:-----------|
| **1. Imports e paths** | Configura dependências e caminhos dos dados (automático para pen drive) |
| **2. Exploração inicial** | Conta e mostra exemplos das imagens e máscaras |
| **3. Dataset personalizado** | Implementação PyTorch Dataset com Albumentations |
| **4. DataLoaders** | Carregamento eficiente com batching |
| **5. Modelo** | U-Net com backbone ResNet34 (pré-treinado no ImageNet) |
| **6. Treinamento** | Loop de treino com métricas F1 e IoU |
| **7. Validação e inferência** | Geração de previsões para o conjunto de teste |
| **8. Submissão Kaggle** | Criação do arquivo `submission.csv` com RLE encoding |

---

## 📊 Avaliação (Métrica)

A competição usa uma **variante da F1 Score** para avaliar quão bem o modelo consegue identificar regiões copiadas.

Formato da submissão:
```csv
case_id,annotation
1,authentic
2,"[123 4]"


