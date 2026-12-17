# GCI 2026 Winter｜コンペ終了後の自主学習

[Winterの学び](../README.md) · [コンペ期間中の学習記録](../competition/README.md) · [トップページ](../../README.md)

## モデル改善

探索的データ分析（EDA）をここで一区切りとし、今後はNFL選手のドラフト指名を予測するモデルの改善に取り組みます。

モデルを変更するたびに、何を変えたか、同じ検証条件でAUCがどう変化したかを記録します。

<!--
### YYYY/MM/DD

- 変更点
- 検証条件
- AUC（変更前 → 変更後）
- 結果・考察
-->

## EDAの振り返り

| 日付 | 取り組み | 学習したこと |
| --- | --- | --- |
| [12/16](#2026-12-16) | 全8特徴量の水準別指名率を比較 | for文、ビニング、折れ線グラフ、指名率の傾向の解釈 |
| [12/17](#2026-12-17) | 区間別の人数とポジション構成から指名率を再評価 | 二重のfor文、グラフへの人数表示、Boolean Indexing |

## 2026-12-16

### 探索的データ分析（EDA）

[12月14日](../competition/README.md#2026-12-14)に40ヤード走で試した集計を、身長・体重を含む全8特徴量に広げました。ポジション内で標準化した値を6区間に分け、全ポジションをまとめて区間ごとのドラフト指名率を比較しました。

### 学習内容

- `for` 文で8特徴量を一括処理し、ビニングで水準別に分類する
- 特徴量ごとに各区間の選手数・指名選手数・指名率を算出する
- 指名率を折れ線グラフで可視化し、特徴量ごとの傾向を考察する

### 学習したコード・操作

| 構文・メソッド | 意味 |
| --- | --- |
| `for feature in features:` | 特徴量ごとに処理を繰り返す |
| `f'{feature}_group'` | 特徴量の名前から分類用の列名を作成する |
| `observed=False` | データが存在しないカテゴリも集計対象にする |
| `display()` | DataFrameを表形式で表示する |
| `.index` | インデックスを取得する |
| `.astype(str)` | データ型を文字列に変換する |
| `plt.plot()` | 折れ線グラフを描画する |
| `plt.ylim()` | 縦軸の表示範囲を指定する |
| `plt.title()` | グラフのタイトルを設定する |
| `plt.xlabel()` | 横軸の名前を設定する |
| `plt.ylabel()` | 縦軸の名前を設定する |

### 実践コード

[12月10日](../competition/README.md#2026-12-10)に作成した `player_analysis`、分析対象の列名リスト `features`、12月14日と同じ区間の境界値 `bins` を使います。タイム系の3種目は符号を反転しているため、スコアが高いほど同じポジション内で相対的に速いことを表します。

**全特徴量の水準別指名率の算出・可視化**

```python
for feature in features:

    # ビニングによる分類
    player_analysis[f'{feature}_group'] = pd.cut(
        player_analysis[feature],
        bins=bins
    )

    # 水準別の指名率の集計
    draft_rate = player_analysis.groupby(
        f'{feature}_group',
        observed=False
    )['Drafted'].agg(['count', 'sum', 'mean'])

    # キャンバスの準備
    plt.figure(figsize=(10, 8))

    # 折れ線グラフの描画
    plt.plot(draft_rate.index.astype(str), draft_rate['mean'])

    # グラフの設定
    plt.ylim(0, 1)
    plt.title(f'{feature}: Draft rate')
    plt.xlabel('Z-score range')
    plt.ylabel('Draft rate')

plt.show()
```

`observed` の指定と軸ラベルは、学習内容に合わせて修正したコードを掲載しています。該当する選手がいない区間も集計表に残り、その区間の指名率は欠損値になります。

### 分析結果

横軸はポジション内での相対的な水準、縦軸は指名率（0〜1）です。各グラフから読み取った傾向をまとめました。

| 特徴量 | 水準が上がるにつれて見られた指名率の変化 |
| --- | --- |
| Height | ほぼ横ばい |
| Weight | −2〜0、1〜2付近で段階的に上昇 |
| Sprint_40yd | 顕著な右肩上がり |
| Vertical_Jump | 右肩上がり |
| Bench_Press_Reps | −2以下で高く、その後低下し、−1付近から再上昇 |
| Broad_Jump | 緩やかな右肩上がり |
| Agility_3cone | 1付近まで上昇し、それ以降に大きく低下 |
| Shuttle | 右肩上がり |

### 考察
- 身長よりも体重の方が指名率との関係が強い傾向が見られた。
- 多くの運動能力について、相対的な能力が高いほど指名率が上昇する傾向が確認された。
- 特にSprint_40ydは顕著な右肩上がりを示した。
- Bench_Press_RepsとAgility_3coneでは非単調な変化が確認された。
- 一部の区間における指名率の急激な変化は、選手数の少なさやポジション構成の違いに起因する可能性がある。
- 今回はポジション内で標準化した数値を全ポジションで集計しているため、個々のポジションでも同様の傾向があるとは限らない。

<a id="2026-12-17"></a>

## 2026/12/17：探索的データ分析（EDA）

### 学習内容

- 折れ線グラフへのサンプル数の追加
- 二重の `for` 文による反復処理
- サンプル数を考慮した指名率の再評価
- Boolean Indexingによる条件抽出
- 特定の能力水準におけるポジション構成と指名率の分析
- EDAの目的と分析範囲の見直し

### Pythonコード・メソッド

| 構文・メソッド          | 意味              |
| ---------------- | --------------- |
| `marker='o'`     | 折れ線グラフに丸印を追加する  |
| `range(len())`   | データ数に応じて処理を繰り返す |
| `.iloc[i]`       | i番目のデータを取得する    |
| `plt.text()`     | グラフ内に文字を表示する    |
| `ha='center'`    | 水平方向の中央揃え       |
| `va='bottom'`    | 文字の下端を指定座標に合わせる |
| `DataFrame[条件式]` | 条件を満たす行を抽出する    |

### 実践コード

**折れ線グラフへのサンプル数の追加**
```python
for i in range(len(draft_rate)):
    plt.text(
        x=i,
        y=draft_rate['mean'].iloc[i] + 0.02,
        s=draft_rate['count'].iloc[i],
        ha='center',
        va='bottom'
    )
```

**条件を満たす選手のポジション別人数**
```bash
player_analysis[
    player_analysis['Bench_Press_Reps'] <= -2
].value_counts('Position')
```

**条件を満たす選手のポジション別指名率**
```bash
player_analysis[
    player_analysis['Bench_Press_Reps'] <= -2
].groupby('Position')['Drafted'].agg(['count', 'sum', 'mean'])
```

### 分析結果・考察

- 多くの特徴量でZ-scoreが−1〜1の範囲に選手が集中している。
- Sprint_40ydはサンプル数の多い区間でも指名率が上昇している。
- Agility_3coneの指名率が急低下した区間は14名と少ない。
- Bench_Press_Repsが−2以下の20名のうち、CBは7名中3名、その他は13名全員が指名されていた。
- 限定的な集団の分析結果を全体の傾向として一般化することはできない。

---

[モデル改善に戻る](#モデル改善) · [コンペ期間中の学習記録](../competition/README.md)

最終更新：2026年12月17日
