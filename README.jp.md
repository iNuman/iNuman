<p align="right">
  <a href="https://github.com/iNuman"><img src="https://img.shields.io/badge/English-%E8%8B%B1%E8%AA%9E-0D1117?style=for-the-badge&logo=googletranslate&logoColor=39D353&labelColor=0D1117&color=161B22" alt="English" /></a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=220&color=0:0D1117,50:0E3B2E,100:39D353&text=Ali%20Noman&fontColor=FFFFFF&fontSize=58&fontAlignY=36&desc=%E7%94%BB%E5%83%8F%E5%87%A6%E7%90%86%20%7C%20%E3%82%B3%E3%83%B3%E3%83%94%E3%83%A5%E3%83%BC%E3%82%BF%E3%83%93%E3%82%B8%E3%83%A7%E3%83%B3%20%7C%20MLLM%E3%83%BBVLM&descSize=18&descAlignY=58" width="100%" alt="アリ・ノマン" />
</p>

電気通信大学の修士課程で、眼底画像から複数の網膜疾患を同時に識別する軽量モデルを研究しています。以前はモバイルエンジニアとして、10万人以上が利用するアプリにAI機能を実装しました。

---

## 研究

<table>
<tr>
<td width="42%" valign="middle">

### CoLaRT
**<ruby>網膜<rt>もうまく</rt></ruby>の病気をいくつも同時に見つける、小さなCNNとTransformerのモデル**<br>
*IEEE ICPRS 2027 に<ruby>投稿<rt>とうこう</rt></ruby>しました*

- ラベルトークンを使うので、画像が大きくなってもトークンの数は増えません
- 小さなバックボーン：ConvNeXtV2-Pico、InceptionNeXt-Atto
- MuReDで、3回の平均（512×512）

</td>
<td width="58%" valign="middle">

<img src="./colart-results.svg" width="100%" alt="CoLaRT results" />

</td>
</tr>
</table>

**研究で大切にしていること**

- **病気ごとに見る** · 平均の点数だけでなく、病気ごとに結果を見ます
- **何回も実験** · 何回も実験して、その平均を出します
- **正しく比べる** · 前の<ruby>論文<rt>ろんぶん</rt></ruby>の方法を自分で作り直します
- **Grad-CAM** · モデルが画像のどこを見ているか、たしかめます

---

## 開発の仕事

**Convo Corp. モバイルエンジニア** · 2023年〜2025年

- [**SkinCheck**](https://apps.apple.com/us/app/skin-check-dermatology-care/id1468215066) · 写真をとる所から、画像の<ruby>前処理<rt>まえしょり</rt></ruby>、Vertex AIでの判定まで、ひふを見るしくみ。明るいはだにも、暗いはだにも使えるモデルを入れました
- [**BeMe**](https://play.google.com/store/apps/details?id=com.bememultiplatform.android) · AIアシスタントのアプリの機能
- [**Convo**](https://play.google.com/store/apps/details?id=com.convo.android) · チームで話すアプリの機能
- [**Energy Radio KSA**](https://play.google.com/store/apps/details?id=com.energyradioksa) · Androidアプリの開発

また、スマホの中で動く顔<ruby>認識<rt>にんしき</rt></ruby>を作り、サーバーの仕事を少なくしました。スマホの中で動く小さな言語モデルで、予定やメッセージを手伝う<ruby>試作<rt>しさく</rt></ruby>もしました。

---

## 主なプロジェクト

| プロジェクト | 概要 |
| --- | --- |
| [**CoLaRT**](#colart) | 軽量なCNNで、大規模なCNNと同等以上の網膜疾患分類性能を得られるかを検証。384×384では、C-Tranの比較モデル2種に対して計算量を**67〜88%削減**。MuReDの512×512画像では、シードを変えた3回の平均で **mAP 0.708、AUC 0.943** を記録。 |
| [**PdfHighlighter**](https://github.com/iNuman/PdfHighlighter) | MuPDFを使ったAndroidライブラリ。アプリ内のPDFビューアに、テキストの選択、ハイライト、編集機能を追加できます。 |
| [**Lesson Quiz**](https://inuman.github.io/lesson-quiz/) | 日本語の語彙と漢字を練習できるWebアプリ。画面表示から独立した[クイズエンジン](https://github.com/iNuman/lesson-quiz/blob/main/js/quiz-engine.js)が出題順と選択肢の並びをランダムに変え、回答からフィードバックまでの進行を管理します。 |
| [**ScholarshipHunting**](https://github.com/iNuman/ScholarshipHunting) | 奨学金や研究費の支援を受けられる修士・博士課程の募集情報を探すためのサービス「Funded Study Hub」。履歴書の学歴や研究経験と応募条件を照合する機能を開発中です。 |

---

## 使う技術

**研究**

<p>
  <img src="https://skillicons.dev/icons?i=py,pytorch,tensorflow,opencv,sklearn&theme=dark" alt="tech stack" />
</p>

<sub>ほかに Keras, NumPy, Pandas, Matplotlib, Seaborn, CNN, Vision Transformer, Grad-CAM</sub>

**開発**

<p>
  <img src="https://skillicons.dev/icons?i=kotlin,java,dart,flutter,ts,react,firebase,gcp,docker,git&theme=dark" alt="tech stack" />
</p>

<sub>ほかに Vertex AI, CI/CD</sub>

---

## <ruby>受賞<rt>じゅしょう</rt></ruby>・<ruby>奨学金<rt>しょうがくきん</rt></ruby>

- **MEXT奨学金** · 日本<ruby>政府<rt>せいふ</rt></ruby> · 2025年
- **1位** · UEC データマイニング Kaggle コンテスト · 2026年
- **SEIKO奨学金** · ポーランドのポズナン工科大学 · 2026年
- **ポスター発表** · 第55回 UEC International mini-Conference · 2026年
- **<ruby>卒業論文<rt>そつぎょうろんぶん</rt></ruby>** · スマホの中のAIで、ねむけを見つけるアプリ · 2020年

---

<p align="center">
  <a href="mailto:inuumaan@gmail.com"><img src="https://img.shields.io/badge/%E3%83%A1%E3%83%BC%E3%83%AB-inuumaan%40gmail.com-0D1117?style=for-the-badge&logo=gmail&logoColor=39D353&labelColor=0D1117&color=161B22" alt="badge" /></a>
  <a href="https://www.linkedin.com/in/-inuman/"><img src="https://img.shields.io/badge/LinkedIn-Ali_Noman-0D1117?style=for-the-badge&logo=linkedin&logoColor=39D353&labelColor=0D1117&color=161B22" alt="badge" /></a>
  <a href="https://github.com/iNuman"><img src="https://img.shields.io/badge/GitHub-iNuman-0D1117?style=for-the-badge&logo=github&logoColor=39D353&labelColor=0D1117&color=161B22" alt="badge" /></a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=120&section=footer&color=0:39D353,50:0E3B2E,100:0D1117" width="100%" alt="" />
</p>
