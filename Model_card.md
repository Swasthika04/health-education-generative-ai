# Model Card — Healthcare Education Generative AI

## 1. Model Overview

**Project:** Healthcare Education Generative AI  
**Domain:** Healthcare / Health Education  
**Student:** Swasthika D  
**Programme:** M.Sc. Data Science  
**Course:** MDS510A-5 — Applied Generative AI  
**Project Type:** Individual domain-based Generative AI mini project

This project develops an educational Generative AI pipeline combining text generation, semantic similarity, image generation, image classification, and an interactive Gradio application.

The main integrated workflow is:

**User Prompt → Fine-tuned GPT-2 → BERT Similarity → Stable Diffusion → CNN Classification**

The system is designed for **health education and academic experimentation only**. It is not intended for diagnosis, treatment, prescription, medical decision-making, or replacement of qualified healthcare professionals.

---

## 2. Personal Parameters

The project uses the personal parameters assigned for this assessment:

| Parameter | Value |
|---|---:|
| Random seed | 8427 |
| GPT-2 top-k | 50 |
| GPT-2 fine-tuning learning rate | 1e-5 |
| Image resolution | 64 × 64 |
| GAN latent dimension | 128 |
| VAE latent dimension | 128 |
| VAE β | 0.5 |
| Diffusion timesteps (T) | 500 |
| Diffusion noise schedule | Linear |
| Training images | 1100 |

The same seed is reused where required by the assessment for reproducibility.

---

## 3. Models and Components

### 3.1 Fine-tuned GPT-2

A pretrained GPT-2 language model was fine-tuned on a healthcare education corpus prepared for this project.

**Purpose:**
- Generate and refine healthcare-related educational text.
- Produce five prompts that are subsequently reused for image generation.
- Demonstrate domain adaptation through fine-tuning.

**Key configuration:**
- Tokenisation: GPT-2 BPE
- Top-k: 50
- Fine-tuning learning rate: 1e-5
- Training: performed on the student's own healthcare corpus

The fine-tuned model is stored in the project model directory.

---

### 3.2 BERT

A pretrained BERT model (`bert-base-uncased`) is used for semantic analysis.

**Purpose:**
- Compare the original user prompt with the GPT-2 refined prompt.
- Calculate cosine similarity using mean-pooled contextual embeddings.
- Support prompt-faithfulness analysis.
- Perform the text classification experiment included in Subsection 1.

BERT is used as a pretrained component as permitted by the assessment.

---

### 3.3 GAN

A fully connected Generative Adversarial Network was implemented and trained for the image-generation experiment.

**Configuration:**
- Image resolution: 64 × 64
- Latent dimension: 128
- Training images: 1100

The GAN was trained by the student rather than using pretrained GAN weights.

---

### 3.4 DCGAN

A Deep Convolutional GAN was implemented from scratch for image generation.

The DCGAN uses convolutional and transposed-convolutional layers to learn image distributions.

**Purpose:**
- Generate synthetic healthcare-domain images.
- Compare generated samples and training behaviour with the fully connected GAN.
- Visualise generator/discriminator training behaviour.

No pretrained DCGAN weights were used.

---

### 3.5 β-VAE

A convolutional Variational Autoencoder was implemented and trained from scratch.

**Configuration:**
- Latent dimension: 128
- β value: 0.5
- Image resolution: 64 × 64

The VAE performs:
- Image encoding
- Latent representation learning
- Reconstruction
- Image generation
- Latent-space analysis

A latent-walk experiment was also implemented as the project's personal extension.

The project includes an animated latent-walk GIF with at least 16 frames.

---

### 3.6 Forward Diffusion

A forward diffusion process was implemented to demonstrate progressive noise addition to images.

**Configuration:**
- Number of diffusion timesteps: 500
- Noise schedule: linear

The experiment visualises selected stages of the forward diffusion process.

This component is used for understanding and demonstrating the diffusion mechanism rather than replacing the Stable Diffusion model.

---

### 3.7 Stable Diffusion

Stable Diffusion is used as the pretrained image-generation component specified by the assessment.

**Purpose:**
- Generate images from the five prompts produced by the fine
