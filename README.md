<p align="right">
  <a href="https://github.com/iNuman/iNuman/blob/master/README.jp.md"><img src="https://img.shields.io/badge/%E6%97%A5%E6%9C%AC%E8%AA%9E-Japanese-0D1117?style=for-the-badge&logo=googletranslate&logoColor=39D353&labelColor=0D1117&color=161B22" alt="Japanese" /></a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=220&color=0:0D1117,50:0E3B2E,100:39D353&text=Ali%20Noman&fontColor=FFFFFF&fontSize=58&fontAlignY=36&desc=Image%20Processing%20%7C%20Computer%20Vision%20%7C%20MLLMs%20and%20VLMs&descSize=18&descAlignY=58" width="100%" alt="Ali Noman" />
</p>

I’m a master’s student at the University of Electro-Communications in Tokyo. I study how to detect several retinal diseases in a single fundus image with compact models. Before graduate school, I shipped AI features for mobile apps used by **100,000+ people**.

---

## Research

<table>
<tr>
<td width="42%" valign="middle">

### CoLaRT
**Compact Label-Token CNN and Transformer for Multi-Label Retinal Disease Classification**<br>
*Submitted to IEEE ICPRS 2027*

- Compact label-token design, so the token count does not grow with image resolution
- Compact backbones: ConvNeXtV2-Pico and InceptionNeXt-Atto
- Evaluated on MuReD, 3-seed mean at 512×512

</td>
<td width="58%" valign="middle">

<img src="./colart-results.svg" width="100%" alt="CoLaRT results" />

</td>
</tr>
</table>

**How I work**

- **Disease by disease** · I check every disease, not only the average score
- **Multi-seed** · I report mean results over several runs
- **Fair baselines** · I reproduce published methods myself
- **Grad-CAM** · I inspect which image regions influence each prediction

---

## Engineering

**Mobile Engineer, Convo Corp.** · 2023 to 2025

- [**SkinCheck**](https://apps.apple.com/us/app/skin-check-dermatology-care/id1468215066) · Skin lesion pipeline from image capture and preprocessing to Vertex AI inference, with pretrained models for lighter and darker skin tones
- [**BeMe**](https://play.google.com/store/apps/details?id=com.bememultiplatform.android) · Mobile features for an AI assistant app
- [**Convo**](https://play.google.com/store/apps/details?id=com.convo.android) · Mobile features for a team communication app
- [**Energy Radio KSA**](https://play.google.com/store/apps/details?id=com.energyradioksa) · Android app development

Across this work I also built on-device face recognition to cut server-side processing, and prototyped local small language model inference for scheduling and team messages.

---

## Selected Work

| Project | Description |
| --- | --- |
| [**CoLaRT**](#colart) | Can lightweight CNNs match or outperform larger models when identifying multiple retinal diseases in one image? At 384×384, CoLaRT required **67–88% fewer GFLOPs** than two C-Tran baselines. At 512×512, it averaged **0.708 mAP and 0.943 AUC** across three seeds on MuReD. |
| [**PdfHighlighter**](https://github.com/iNuman/PdfHighlighter) | An Android library built on MuPDF that lets developers add text selection, highlighting and editing to an in-app PDF reader. |
| [**Lesson Quiz**](https://inuman.github.io/lesson-quiz/) | A web app for practicing Japanese vocabulary and kanji. A standalone [quiz engine](https://github.com/iNuman/lesson-quiz/blob/main/js/quiz-engine.js) shuffles questions and answer choices and manages feedback independently of the interface. |
| [**ScholarshipHunting**](https://github.com/iNuman/ScholarshipHunting) | Funded Study Hub helps students find funded master’s and PhD positions. A matching feature under development compares each opportunity’s requirements with the applicant’s education and research experience from their CV. |

---

## Tech Stack

**Research**

<p>
  <img src="https://skillicons.dev/icons?i=py,pytorch,tensorflow,opencv,sklearn&theme=dark" alt="tech stack" />
</p>

<sub>Also Keras, NumPy, Pandas, Matplotlib, Seaborn, CNNs, Vision Transformers, multi-label learning, Grad-CAM, external validation</sub>

**Engineering**

<p>
  <img src="https://skillicons.dev/icons?i=kotlin,java,dart,flutter,ts,react,firebase,gcp,docker,git&theme=dark" alt="tech stack" />
</p>

<sub>Also Vertex AI and CI/CD</sub>

---

## Achievements

- **MEXT Scholarship** · Government of Japan · 2025
- **1st Place** · UEC Data Mining Kaggle Competition · 2026
- **SEIKO Scholarship** · Poznań University of Technology, Poland · 2026
- **Poster** · 55th UEC International mini-Conference on Informatics, Sciences and Engineering · 2026
- **Bachelor thesis** · Drowsiness detection app with on-device AI · 2020

---

<p align="center">
  <a href="mailto:inuumaan@gmail.com"><img src="https://img.shields.io/badge/Email-inuumaan%40gmail.com-0D1117?style=for-the-badge&logo=gmail&logoColor=39D353&labelColor=0D1117&color=161B22" alt="badge" /></a>
  <a href="https://www.linkedin.com/in/-inuman/"><img src="https://img.shields.io/badge/LinkedIn-Ali_Noman-0D1117?style=for-the-badge&logo=linkedin&logoColor=39D353&labelColor=0D1117&color=161B22" alt="badge" /></a>
  <a href="https://github.com/iNuman"><img src="https://img.shields.io/badge/GitHub-iNuman-0D1117?style=for-the-badge&logo=github&logoColor=39D353&labelColor=0D1117&color=161B22" alt="badge" /></a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=120&section=footer&color=0:39D353,50:0E3B2E,100:0D1117" width="100%" alt="" />
</p>
