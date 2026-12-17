# GCI Learning Portfolio

GCI Summer／Winterを通じて学んだデータサイエンスとPythonの学習ポートフォリオです。
講座ごとの学習内容と、コンペでの実践・自主学習・修了証をまとめています。

## 講座と学び

| 講座 | 学習内容 | 状況・記録 |
| --- | --- | --- |
| [GCI Basic 2026 Summer](gci-basic-2026-summer/README.md) | Pythonの基本文法、データの前処理・可視化、重回帰分析 | **修了** · [修了証（PDF）](gci-basic-2026-summer/certificates/Certificate.pdf) |
| [GCI 2026 Winter](gci-2026-winter/README.md) | 欠損値の分析、ポジション内での標準化、ドラフト指名率の比較 | **受講中・コンペ終了** · [自主学習](gci-2026-winter/self-study/README.md) |

## Winterでの実践｜NFLドラフト指名予測

### [コンペ期間中の学習記録](gci-2026-winter/competition/README.md)（2026年11月28日〜12月15日）

12月1日にBasic版のCSVを提出しました。コンペ期間中は、探索的データ分析（EDA）を中心にデータの特徴を調べました。

- [ポジション別の欠損率](gci-2026-winter/competition/README.md#2026-12-03)を確認し、ポジションや測定種目による違いを調べました。
- [同じポジション内で走力を標準化](gci-2026-winter/competition/README.md#2026-12-10)し、指名選手と非指名選手の分布を箱ひげ図で比較しました。
- [走力を6段階に分けて](gci-2026-winter/competition/README.md#2026-12-14)、各水準の選手数と指名率を集計しました。

### [コンペ終了後の自主学習](gci-2026-winter/self-study/README.md)（2026年12月16日〜）

- **EDAの振り返り** — [8項目の水準別指名率](gci-2026-winter/self-study/README.md#2026-12-16)を比較し、[区間ごとの人数とポジション構成](gci-2026-winter/self-study/README.md#2026-12-17)を確認しました。
- **今後の取り組み** — EDAを一区切りとし、予測モデルの改善に取り組みます。変更前後のAUCを同じ検証条件で比較します。

## Notebook・修了証

Notebookはまだこのリポジトリに掲載していません。Winterの修了証は、講座終了後、修了・発行を確認してから追加します。

## このポートフォリオについて

各講座のページでは、シラバスの要約と本人の取り組みを分けて紹介します。
配布教材や限定データは掲載せず、自分の成果物のうち公開可能なものを記録します。

[Notebook・修了証の更新ガイド](docs/updating.md)

本リポジトリは個人の学習記録であり、講座の公式資料や主催者の監修・承認を示すものではありません。
構成・文章の整理にはAIを使用しています。本人の解答・実行結果・考察をAIで補って実績として扱いません。

最終更新：2026年12月17日
