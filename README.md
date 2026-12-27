# Anil Palepu — Academic & Professional Portfolio

[![GitHub Pages](https://img.shields.io/badge/Live-apalepu13.github.io-blue?style=flat-square)](https://apalepu13.github.io)
[![Google Scholar](https://img.shields.io/badge/Google-Scholar-4285F4?style=flat-square&logo=google-scholar&logoColor=white)](https://scholar.google.com/citations?user=R4-4BhgAAAAJ&hl=en)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Anil_Palepu-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/anilpalepu)
[![X (Twitter)](https://img.shields.io/badge/X-@apalepu13-000000?style=flat-square&logo=x&logoColor=white)](https://twitter.com/apalepu13)

This repository contains the source code for the personal and academic website of **Anil Palepu**, Senior Research Scientist at Google and Ph.D. graduate from Harvard-MIT Health Sciences and Technology (HST).

🌐 **Live Website**: [https://apalepu13.github.io](https://apalepu13.github.io)

---

## 🔬 Research Overview

Anil's research focuses on developing and evaluating clinical artificial intelligence systems and foundation models that assist clinicians and expand access to high-quality healthcare:

- **Conversational Clinical Diagnostic AI & Clinical Agents**: Core contributor and co-founder of the **AMIE (Articulate Medical Intelligence Explorer)** project at Google, researching conversational AI for diagnostic dialogue, disease management, multimodal reasoning, and real-time audio-visual interaction.
- **Autonomous Scientific Discovery**: Developing multi-agent reasoning systems for biological and biomedical exploration (**AI Co-Scientist**).
- **Medical Vision-Language Models**: Self-supervised medical image-text models (CLIP), entropy-based regularization (TIER) for fine-grained localization, shortcut feature mitigation, and conformal prediction guarantees for clinical zero-shot classification.

---

## 📂 Site Structure

| Section | Route | Description |
| :--- | :--- | :--- |
| **About** | [`/`](https://apalepu13.github.io/) | Biography, research overview, and chronological career milestones. |
| **Preprints** | [`/preprints/`](https://apalepu13.github.io/preprints/) | Full chronological archive of preprints and manuscripts under review. |
| **Publications** | [`/publications/`](https://apalepu13.github.io/publications/) | Peer-reviewed journal and conference articles (*Nature*, *The Lancet*, *Nature Medicine*, *Cell*, *NEJM AI*, *NPJ Digital Medicine*, *MLHC*, *ML4H*, etc.). |
| **Projects** | [`/projects/`](https://apalepu13.github.io/projects/) | Research initiatives, clinical evaluation studies, Google Research blogs, and biomedical device engineering. |
| **Experience** | [`/experience/`](https://apalepu13.github.io/experience/) | Professional appointments (Google, HST, JHU), education (Harvard-MIT HST, Johns Hopkins), and clinical rotations. |

---

## 🛠️ Technology Stack & Architecture

- **Static Site Generator**: [Jekyll](https://jekyllrb.com/) hosted seamlessly on [GitHub Pages](https://pages.github.com/).
- **Design & Styling**: Custom responsive CSS design system (`assets/css/style.css`) featuring modern academic typography (Inter font family), clean card-based layouts, and responsive sidebar navigation.
- **Icons**: [Font Awesome 6](https://fontawesome.com/) & [Academicons](https://jpswalsh.github.io/academicons/).
- **Data-Driven Content**: Structured metadata stored in YAML and JSON format under `_data/` (`publications.json`, `preprints.json`, `projects.json`, `cv.json`, `news.json`).

---

## 💻 Local Development

To run and preview the website locally using Jekyll:

```bash
# Clone the repository
git clone https://github.com/apalepu13/apalepu13.github.io.git
cd apalepu13.github.io

# Install dependencies (Bundler / Ruby)
bundle install

# Run local development server
bundle exec jekyll serve
```

Alternatively, you can build and preview static HTML files using Python's built-in HTTP server:

```bash
python3 -m http.server 8080
```

---

## 📄 License & Attribution

- Content & Publications &copy; Anil Palepu. All rights reserved.
- Website template and codebase adapted with appreciation from [Taylor Killian](https://twkillian.github.io).
