# Healthcare Education Generative AI

## 1. Project Overview

This project develops a healthcare education Generative AI system combining text generation, semantic understanding, image generation, image classification, and an interactive Gradio application.

The project is divided into:

- **Subsection 1:** Text Generation and Understanding
- **Subsection 2:** Image Generation and Analysis
- **Integration:** Gradio application connecting the text and image components

The system is designed for **health education** and is intended for educational and experimental use only.

---

## 2. Project Pipeline

The final integrated workflow is:

```text
User Healthcare Prompt
        ↓
Fine-Tuned GPT-2
        ↓
Refined Healthcare Prompt
        ↓
BERT Semantic Similarity
        ↓
Stable Diffusion
        ↓
Generated 64×64 Image
        ↓
Trained CNN
        ↓
Predicted Image Class + Confidence
```

---

## 3. Subsection 1 — Text Generation and Understanding

Subsection 1 focuses on healthcare-domain text generation and understanding.

### Components

- Healthcare text corpus
- GPT-2 BPE tokenization
- BERT WordPiece tokenization
- GPT-2 text generation
- Temperature comparison
- Top-k sampling
- GPT-2 fine-tuning
- Perplexity evaluation
- BERT embeddings
- Cosine similarity
- Novelty analysis
- Text classification

### GPT-2 Configuration

The project uses the assigned parameters:

```text
Top-k = 50
Fine-tuning learning rate = 1e-5
```

The fine-tuned GPT-2 model is stored in:

```text
models/gpt2_healthcare/
```

The five prompts used for the image-generation component are stored in:

```text
prompts/five_gpt2_image_prompts.txt
```

---

## 4. Subsection 2 — Image Generation and Analysis

Subsection 2 focuses on healthcare-related image generation and analysis.

The experiments include:

- GAN
- DCGAN
- VAE
- CNN
- Forward diffusion
- Stable Diffusion
- Generated-image analysis

### Image Configuration

```text
Image resolution = 64 × 64
GAN latent dimension = 128
VAE β = 0.5
Diffusion steps T = 500
Noise schedule = Linear
Training images N = 1100
Seed = 8427
```

The trained model checkpoints are stored under:

```text
subsection2_outputs/models/
```

---

## 5. VAE Latent-Walk Animation

As a personal extension, the project includes a VAE latent-space walk.

The latent representation is gradually changed to demonstrate how the generated image changes across the latent space.

The resulting animation is stored in the VAE results directory.

---

## 6. Stable Diffusion

Stable Diffusion is used as the pretrained image-generation component.

The five healthcare prompts generated/refined through the GPT-2 component are used as inputs to the image-generation experiment.

The generated images and metadata are stored under:

```text
subsection2_outputs/stable_diffusion/
```

---

## 7. CNN Image Classification

A CNN was trained for image classification and integrated into the final pipeline.

The trained checkpoint is:

```text
subsection2_outputs/models/cnn_best.pt
```

The CNN predicts an image class and provides a confidence score for the generated image.

The CNN output is used as an experimental classification result and is not intended for clinical diagnosis.

---

## 8. Gradio Integration

The integration application is implemented in:

```text
03_Integration_Gradio.ipynb
```

The application allows the user to enter a healthcare-related prompt and generates:

1. GPT-2 refined prompt
2. BERT cosine similarity
3. Stable Diffusion image
4. CNN predicted class
5. CNN confidence

### Example workflow

```text
Enter healthcare prompt
        ↓
Click Generate
        ↓
GPT-2 refines prompt
        ↓
BERT calculates semantic similarity
        ↓
Stable Diffusion generates image
        ↓
CNN predicts image class
```

---

## 9. Project Structure

```text
Health_Education_Generative_AI/
│
├── data/
│
├── models/
│   └── gpt2_healthcare/
│
├── prompts/
│   └── five_gpt2_image_prompts.txt
│
├── results/
│
├── subsection2_outputs/
│   ├── analysis/
│   ├── cnn/
│   ├── dcgan/
│   ├── diffusion/
│   ├── fcgan/
│   ├── models/
│   ├── stable_diffusion/
│   ├── tensorboard/
│   └── vae/
│
├── Subsection_1.ipynb
├── Subsection_2.ipynb
├── 03_Integration_Gradio.ipynb
├── AI_USE.md
└── README.md
```

---

## 10. Software and Libraries

The project uses Python and major machine-learning libraries including:

- PyTorch
- Transformers
- Diffusers
- Scikit-learn
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Gradio
- Pillow

The notebooks are designed to run in Google Colab with GPU acceleration where available.

---

## 11. Running the Project

### Step 1 — Open Google Colab

Upload/open the notebooks:

```text
Sub