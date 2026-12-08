<p>
  <picture><img align="top" src="./metrics.header.svg" alt="Phan Việt Bảo, GitHub profile summary" width="49%"></picture>
  <picture><img align="top" src="./metrics.languages.svg" alt="Programming languages I use most, by share of recent code" width="49%"></picture>
</p>

I build retrieval and fine-tuning pipelines for Vietnamese text, and the small web apps that make them usable. Based in Hà Nội.

<p>
  <picture><img align="top" src="./metrics.isocalendar.svg" alt="Isometric calendar of my GitHub contributions over the past year" width="49%"></picture>
  <picture><img align="top" src="./metrics.leetcode.svg" alt="LeetCode problems solved and top skills" width="49%"></picture>
</p>

## Projects

| Project | What it does | Built with |
| --- | --- | --- |
| [lora-stack-lab](https://github.com/P-Bao/lora-stack-lab) | Tests whether recent LoRA improvements (GraLoRA, GoRA, AltLoRA, BA-LoRA) still help when combined. Clean-room reimplementations on one pinned `peft` version. In progress. | Python, PEFT, Kaggle T4 ×2 |
| [TwoStage-MCQ-Generator](https://github.com/P-Bao/TwoStage-MCQ-Generator) | Generates multiple-choice questions from documents in two steps: one fine-tuned Llama-3.2-3B writes the question and answer, a second writes the wrong options. | Python, Llama 3.2, LoRA, Jupyter |
| [ptit-facebook-spam-ham](https://github.com/P-Bao/ptit-facebook-spam-ham) | Classifies Facebook comments from PTIT student groups as spam or not. A team of four compared TF-IDF with SVM against a fine-tuned viBERT on the same 7,474 test comments. | Python, scikit-learn, viBERT |
| [LDA-Visualization](https://github.com/P-Bao/LDA-Visualization) | LDA topic model for Vietnamese, written from scratch with Gibbs sampling. A step-by-step player shows how a paragraph becomes a summary. | Python, Flask, JavaScript |
| [AI-Mock-Interview](https://github.com/P-Bao/AI-Mock-Interview) | Mock job interviews held entirely by voice with an AI interviewer, for students about to enter the job market. | JavaScript |

Smaller things: Kubernetes deployment scripts in [k8s-deployment](https://github.com/P-Bao/k8s-deployment), a [photo-sharing](https://github.com/P-Bao/photo-sharing) app, and C++ data-structure and algorithm practice in [Olympic---DSA](https://github.com/P-Bao/Olympic---DSA) and [TRR_II_PTIT](https://github.com/P-Bao/TRR_II_PTIT).

## Research

**Towards Automated Multiple-Choice Question Generation with Small Language Models via Direct Preference Optimization**
Duc Ngo, Cong Tran, Hung Nguyen, **Bao Phan**, Cuong Pham. Poster presentation at [SOICT 2026](https://easychair.org/smart-program/SOICT2026/2026-12-04.html#talk:332759).

Can a small model write good multiple-choice questions for university Computer Science courses? We fine-tune Qwen2.5-7B-Instruct with DPO and LoRA on a curated preference dataset, aiming for questions that make sense on their own, without pointing back to the source text. 88.57% of generated questions pass all quality checks, and 97.86% are context-independent, ahead of larger models.

## Elsewhere

I train models and enter competitions on [Kaggle](https://www.kaggle.com/baopv051).

<sub>The charts above are generated daily by [lowlighter/metrics](https://github.com/lowlighter/metrics).</sub>
