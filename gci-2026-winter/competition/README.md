# コンペティション学習記録

[Winterの学び](../README.md) · [トップページ](../../README.md)

NFL選手のポジションや身体能力とドラフト指名の関係を考えながら、データの確認・集計・可視化に取り組んでいます。

**記録期間：2026年11月28日〜12月8日**  
**進捗：Basic版のCSVを提出済み（12月1日時点）／自主分析用Notebookで分析中**

## 取り組みの流れ

| 日付 | 取り組み | 学習したこと |
| --- | --- | --- |
| [11/28](#2026-11-28) | コンペの目的とBasic版の確認 | AUC、データ分析から予測・提出までの流れ、データの基本確認 |
| [11/29](#2026-11-29) | 特徴量とポジションの理解 | 仮説の設定、数値列の抽出、ヒストグラム |
| [12/01](#2026-12-01) | Basic版の提出と自主分析開始 | ポジション別の選手数・指名率の集計 |
| [12/02](#2026-12-02) | ポジションと身体能力の分析 | 複数集計、複数カテゴリによるグループ分け、Seabornでの可視化 |
| [12/03](#2026-12-03) | ポジション別・特徴量別の欠損率の分析 | 欠損率の算出、ヒートマップ、平均値比較の方針 |
| [12/05](#2026-12-05) | 身体能力の標準化と相対評価 | 有効データ数、Z-score、タイム系の符号反転、役割との関係の考察 |
| [12/07](#2026-12-07) | 指名・非指名選手の身体能力の比較 | MultiIndex、平均値の差の標準化、有効データ数と解釈 |
| [12/08](#2026-12-08) | 有効データ数の閾値による感度分析 | Boolean、論理演算、マスク処理、閾値5・10・20人の比較 |

## 分析で考えていること

**仮説：ポジションによって求められる身体能力が異なるのではないか。**

NFLのポジションと役割を確認し、ポジションごとの選手数・指名率や、平均身長・体重・運動能力を集計しています。
12月3日にはポジション別・特徴量別の欠損率を可視化しました。12月5日には有効データ数を算出し、全体の平均値・標準偏差を基準にポジション別の身体能力を比較しました。12月7日には同じポジション内の指名・非指名選手の平均値を比較しました。12月8日には有効データ数の閾値を変え、少数データのセルを非表示にした際にも傾向が維持されるか確認しました。次は分布や外れ値も踏まえて比較します。

## 2026-11-28

### 学習内容

- README・Basic版Notebookの内容確認
- コンペティションの目的・評価指標（AUC）の理解
- データ分析から予測・提出までの流れの把握

### 学習したコード・操作

| コード・操作 | 用途 |
| --- | --- |
| `drive.mount()` | Google Driveとの接続 |
| `pd.read_csv()` | CSVの読み込み |
| `shape` | 行数・列数の確認 |
| `head()` | 先頭のデータの確認 |
| `info()` | データ型・データ数の確認 |
| `isnull().sum()` | 欠損値の確認 |

## 2026-11-29

### 学習内容

- 各特徴量の意味の理解
- NFLのポジションと役割の確認
- ポジションによって求められる身体能力が異なるという仮説の設定
- 数値特徴量の抽出・可視化コードの理解

### 学習したコード・操作

| コード・操作 | 用途 |
| --- | --- |
| `select_dtypes()` | データ型による列の抽出 |
| `drop()` | 不要な列の除外 |
| `dropna()` | 欠損値の除外 |
| `len()` | 要素数の取得 |
| `for` | 繰り返し処理 |
| `enumerate()` | 番号と要素の取得 |
| `plt.hist()` | ヒストグラムの作成 |
| `plt.subplot()` | 複数グラフの配置 |

## 2026-12-01

### 学習内容

- Basic版のCSV提出完了（12月1日時点）
- Advanced版の内容確認
- 自主分析用Notebookでの分析開始
- ポジション別の選手数・ドラフト指名率の算出

### 学習したコード・操作

| コード・操作 | 用途 |
| --- | --- |
| `value_counts()` | カテゴリ別の件数集計 |
| `groupby()` | グループ別集計 |
| `mean()` | 平均値の算出 |

### 実践コード

**ポジション別の選手数**

```python
train['Position'].value_counts()
```

**ポジション別の指名率（%）**

```python
train.groupby('Position')['Drafted'].mean()*100
```

## 2026-12-02

### 学習内容

- ポジション別の選手数・指名人数・指名率の集計
- ポジション別の平均身長・体重・運動能力の算出
- 身体能力とポジションの関係の考察
- 複数のカテゴリによるグループ分け
- Seabornによるグラフの作成・色分け方法の学習

### 学習したコード・操作

| コード・操作 | 用途 |
| --- | --- |
| `agg()` | 複数の集計処理 |
| `count()` | 有効データ数の算出 |
| `sum()` | 合計値の算出 |
| `sort_values()` | 値の並べ替え |
| `unique()` | 重複を除いた値の取得 |
| `reset_index()` | インデックスから通常の列への変換 |
| `plt.figure()` | グラフのサイズ設定 |
| `sns.barplot()` | 棒グラフの作成 |
| `hue` | カテゴリ別の色分け |
| `plt.show()` | グラフの表示 |

### 実践コード

**ポジション別の複数集計**

```python
train.groupby('Position')['Drafted'].agg(['count','sum','mean'])
```

**ポジション別の平均身長・体重**

```python
train.groupby('Position')[['Height','Weight']].mean().sort_values(by='Height',ascending=False)
```

**Player_Typeの種類の確認**

```python
train['Player_Type'].unique()
```

**複数のカテゴリによる集計**

```python
position_weight = train.groupby(['Position','Player_Type'])['Weight'].mean()
```

**DataFrameへの変換・並べ替え**

```python
position_weight = position_weight.reset_index().sort_values(by='Weight',ascending=False)
```

## 2026-12-03

### 学習内容

- 全体の欠損数・欠損率の確認
- ポジション別・特徴量別の欠損率の算出
- Seabornによる欠損率のヒートマップ作成
- ポジションと欠損率の関係の考察

### 学習したコード・操作

| コード・操作 | 用途 |
| --- | --- |
| `isnull()` | 欠損値をTrue、その他をFalseで返す |
| `isnull().sum()` | 欠損数の算出 |
| `isnull().mean()*100` | 欠損率（%）の算出 |
| `sns.heatmap()` | ヒートマップの作成 |
| `cmap` | カラーマップの指定 |
| `annot` | セル内の数値表示 |
| `fmt` | 数値の表示形式 |
| `vmin`・`vmax` | 色の最小値・最大値の設定 |

### 実践コード

**ポジション別の欠損率の算出**

```python
missing_rate = train.isnull().groupby(train['Position']).mean()*100
```

**ヒートマップの作成**

```python
plt.figure(figsize=(12,8))

sns.heatmap(
    data=missing_rate,
    cmap='Reds',
    annot=True,
    fmt='.1f',
    vmin=0,
    vmax=100
)

plt.show()
```

### 分析結果

![ポジション別・特徴量別の欠損率。0〜100%を赤の濃淡で表示したヒートマップ](images/2026-12-03-missing-rate-heatmap.png)

本人が作成・提供したヒートマップ。数値の単位は%で、色が濃いほど欠損率が高いことを示します。
以下の数値は画像上の表示を確認したもので、元データからの再計算は行っていません。

| 観察した箇所 | 画像から読み取れる結果 |
| --- | --- |
| K・P | 40ヤード走以外の運動能力5種目の欠損率がすべて80%以上 |
| QB | `Bench_Press_Reps`の欠損率は93.2% |
| DB | 運動能力の種目によって欠損率が0%または50% |
| `Agility_3cone`・`Shuttle` | 多くのポジションで他の種目に比べて欠損率が高く、K・Pでは100% |
| `Sprint_40yd` | 多くのポジションで比較的欠損率が低い。ただしDBは50.0%、Kは28.0% |
| Pの`Sprint_40yd` | 要再確認としていた値は、添付画像では14.6% |

### 考察と分析方針

- ポジションによって測定する種目が異なる可能性がある。ただし、この図だけでは欠損の理由までは判断できない。
- 選手数が少ないポジションでは、欠損率や平均値の解釈に注意する必要がある。
- この図はポジションごとの欠損率であり、全選手をまとめた欠損率とは区別する。
- **今回の平均値比較では、欠損値は補完せず、有効な測定値を用いる。** 種目・ポジションごとに有効データ数も確認する。

### 次回の学習予定

- ポジション別・種目別の有効データ数の確認
- 全選手の平均値・標準偏差の算出
- 標準化（Z-score）の理解と実践
- ポジション別の身体能力の相対評価
- 標準化した身体能力のヒートマップ作成

## 2026-12-05

### 学習内容

- ポジション別・種目別の有効データ数の算出
- 全選手の平均値・標準偏差の算出
- ポジション別の身体能力の標準化（Z-score）
- タイム系特徴量の符号の反転
- 身体能力の相対評価のヒートマップ作成
- ポジションの役割と身体能力の関係の考察

### 学習したコード・操作

| コード・操作 | 用途 |
| --- | --- |
| `count()` | 欠損値を除いた有効データ数の算出 |
| `mean()` | 平均値の算出 |
| `std()` | 標準偏差の算出 |
| `copy()` | 元のデータを保持したコピーの作成 |
| `skipna` | 欠損値を無視する設定 |
| `sns.heatmap()` | ヒートマップの作成 |
| `cmap='coolwarm'` | 正負の値を異なる色で表示 |
| `center=0` | 色分けの中心を0に設定 |

### 実践コード

`train` の読み込みと、分析対象の列名リスト `features` の定義を前提とするコードの抜粋です。
今回の記録では `features` の具体的な定義は未掲載です。

**ポジション別の有効データ数**

```python
valid_count = train.groupby('Position')[features].count()
```

**平均値・標準偏差の算出**

```python
overall_mean = train[features].mean()
overall_std = train[features].std()
position_mean = train.groupby('Position')[features].mean()
```

**標準化（Z-score）**

```python
position_zscore = (position_mean - overall_mean) / overall_std
```

各特徴量について、ポジション平均と全選手の平均の差を、全選手の標準偏差で割っています。
ポジション平均が全体平均からどれくらい離れているかを、共通の尺度で比較します。

**タイム系特徴量の符号の反転**

```python
time_features = [
    'Sprint_40yd',
    'Agility_3cone',
    'Shuttle'
]

position_score = position_zscore.copy()
position_score[time_features] = position_score[time_features] * -1
```

タイム系は値が小さいほど速いため、符号を反転して、速い側が正になるようにしています。
身長・体重などでは正の値は「大きい」ことを表し、すべてのポジションで一律に優れていることを意味しません。

**ヒートマップの作成**

```python
plt.figure(figsize=(12, 10))

sns.heatmap(
    data=position_score,
    cmap='coolwarm',
    center=0,
    annot=True,
    fmt='.2f',
    vmin=-2,
    vmax=2
)

plt.show()
```

### 分析結果・考察

**ポジション別の身体能力の相対評価**

<a href="images/2026-12-05-position-zscore-heatmap.png"><img src="images/2026-12-05-position-zscore-heatmap.png" alt="ポジション別の身体能力を全選手の平均・標準偏差で標準化したヒートマップ。タイム系は符号反転済み" width="560"></a>

本人が提供した分析結果のヒートマップ。0を中心に正負を色分けし、タイム系は速い側が正になるように符号を反転しています。
身長・体重の正の値は「大きい」ことを表します。空白セルは評価値が得られていない箇所で、0とは区別します。

以下は本人の分析記録に基づく解釈です。

| ポジション | 身体的特徴についての考察 |
| --- | --- |
| C・OG・OT・DT | 体格・筋力型 |
| RB・WR | 走力・跳躍力・敏捷性型 |
| ILB・OLB | 総合的な運動能力を持つバランス型 |
| CB・DB・FS・S・SS | 走力・跳躍力・敏捷性型 |
| QB・K・P・LS | 今回の特徴量だけでは専門的な能力の評価が難しい |

**ポジション配置の参考図**

<a href="images/football-position-reference.png"><img src="images/football-position-reference.png" alt="攻撃側を青、守備側を茶色で示したアメリカンフットボールのポジション配置の参考図" width="400"></a>

本人提供の参考図。ポジションの位置関係を確認するために掲載しています。図中の表記は分析データの分類と完全には一致しません。

- 攻撃と守備で分類が異なっていても、役割が対になるポジションには身体的特徴の共通性が見られた。
- ポジションによって身体能力が異なるという仮説と整合的な結果が得られた。
- 欠損率や有効データ数に注意して解釈する必要がある。
- **身体能力とドラフト指名との関係は未検証。**

12月3日に決めた方針に沿って、今回も欠損値を補完せず、有効な測定値を用いて比較しています。

### 次回の学習予定

- 各ポジションの具体的な役割の理解
- ヒートマップのポジション名をPlayer_Type別に色分け
- 同一ポジション内での指名選手・非指名選手の身体能力の比較
- ドラフト指名に関係する特徴量の検討

## 2026-12-07

### 学習内容

- 指名選手・非指名選手の身体能力の平均値の比較
- ポジション別・指名有無別の平均値の算出
- 階層型インデックス（MultiIndex）の理解
- 指名選手と非指名選手の平均値の差の算出
- 平均値の差の標準化：平均値の差がどのポジション・種目で大きいかを明らかにする。
- ヒートマップによる可視化
- 有効データ数と分析結果の信頼性の確認

### 学習したコード・操作

| コード・操作 | 用途 |
| --- | --- |
| `groupby()` | 複数の条件によるグループ分け |
| `MultiIndex` | 複数の階層を持つインデックス |
| `xs()` | 指定したインデックス階層からのデータ抽出 |
| `level` | 抽出対象となるインデックス階層の指定 |
| `index.names` | インデックスの階層名の確認 |
| `count()` | 欠損値を除いた有効データ数の算出 |

### 実践コード

`train`・`features`と、12月5日のコードで算出した`overall_std`・`time_features`を前提とする抜粋です。
`Drafted`は指名ありを1、指名なしを0として扱います。

**指名有無別の平均値**

```python
train.groupby('Drafted')[features].mean()
```

**ポジション・指名有無別の平均値**

```python
position_drafted_mean = train.groupby(
    ['Position', 'Drafted']
)[features].mean()
```

**指名・非指名選手のデータ抽出**

```python
drafted = position_drafted_mean.xs(1, level='Drafted')
undrafted = position_drafted_mean.xs(0, level='Drafted')
```

**平均値の差の算出・標準化**

```python
position_drafted_diff = drafted - undrafted

position_drafted_zdiff = position_drafted_diff / overall_std
```

同じポジションの「指名選手の平均 − 非指名選手の平均」を、全選手の標準偏差で割る


**タイム系の符号の反転**

```python
position_drafted_score = position_drafted_zdiff.copy()

position_drafted_score[time_features] = position_drafted_score[time_features] * -1
```

**ヒートマップの作成**

```python
plt.figure(figsize=(10, 8))

sns.heatmap(
    data=position_drafted_score,
    cmap='coolwarm',
    annot=True,
    fmt='.2f',
    center=0,
    vmin=-1,
    vmax=1
)

plt.show()
```

**有効データ数の確認**

```python
position_drafted_count = train.groupby(
    ['Position', 'Drafted']
).count()
```

### 分析結果・考察

<a href="images/2026-12-07-drafted-difference-heatmap.png"><img src="images/2026-12-07-drafted-difference-heatmap.png" alt="同一ポジション内の指名選手と非指名選手の平均値の差を全選手の標準偏差で割ったヒートマップ。タイム系は符号反転済み" width="560"></a>

- 正の値は指名選手の平均値が大きい
- 符号を反転したタイム系では指名選手が速い方
- 身長・体重の大小は一律の優劣はなし
空白セルは差の値が得られていない箇所で、0とは区別します。


*考察*
- 多くのポジションで、指名選手の運動能力は非指名選手より高い傾向にある。
- 身長・体重については、標準化した平均値の差が比較的小さい。
- OG・OTでは、特に敏捷性に指名選手と非指名選手の差が見られた。
- K・DB・QB・LSなどの極端な値については、有効データ数が少なく、解釈に注意が必要である。
- ポジション内での相対的な身体能力が、予測モデルの特徴量として有効である可能性がある。

## 2026-12-08

### 学習内容

- 有効データ数に基づく分析対象の選定
- ブール型（Boolean）のDataFrameの作成
- 論理演算子による条件の統合
- マスク処理（Masking）による可視化
- 閾値の変更による感度分析（Sensitivity Analysis）
- for文による繰り返し処理
- f-stringによる文字列への変数の埋め込み

### 学習したコード・操作

| 構文・引数 | 意味 |
| --- | --- |
| `True` / `False` | 条件の真偽を表すブール型 |
| `<` | 比較演算子（未満） |
| `&` | AND（両方の条件を満たす） |
| `\|` | OR（どちらかの条件を満たす） |
| `~` | NOT（真偽の反転） |
| `mask=` | 条件に該当するセルを非表示にする |
| `for ... in ...` | 繰り返し処理 |
| `f'...'` | 文字列への変数の埋め込み |
| `plt.title()` | グラフのタイトルの設定 |
| `fmt='.2f'` | 小数点以下2桁で表示 |
| `fmt='.2g'` | 有効数字2桁で表示 |

### 実践コード

12月7日に作成した`position_drafted_count`・`position_drafted_score`と、分析対象の列名リスト`features`を前提とする抜粋です。

**指名・非指名選手の有効データ数の抽出**

```python
drafted_count = position_drafted_count.xs(1, level='Drafted')[features]
undrafted_count = position_drafted_count.xs(0, level='Drafted')[features]
```

**マスクの作成**

```python
drafted_mask = drafted_count < 10
undrafted_mask = undrafted_count < 10

low_count_mask = drafted_mask | undrafted_mask
```

指名・非指名のいずれかの有効データ数が閾値未満なら、そのセルを非表示にします。
表示対象は、両群とも閾値以上の有効データがあるポジション・種目の組み合わせです。

**for文を用いた感度分析**

```python
thresholds = [5, 10, 20]

for threshold in thresholds:
    drafted_mask = drafted_count[features] < threshold
    undrafted_mask = undrafted_count[features] < threshold

    low_count_mask = drafted_mask | undrafted_mask

    plt.figure(figsize=(10, 8))
    plt.title(f'Minimum sample size: {threshold}')

    sns.heatmap(
        data=position_drafted_score,
        annot=True,
        cmap='coolwarm',
        fmt='.2f',
        center=0,
        vmin=-1,
        vmax=1,
        mask=low_count_mask
    )

    plt.show()
```

### 分析結果・考察

**有効データ数の閾値による比較**

指名・非指名の両群で必要な有効データ数を、左から5人・10人・20人に設定した結果です。各画像をクリックすると元のサイズで確認できます。

<table>
<thead><tr><th>5人以上</th><th>10人以上</th><th>20人以上</th></tr></thead>
<tbody><tr>
<td><a href="images/2026-12-08-min-sample-5.png"><img src="images/2026-12-08-min-sample-5.png" alt="有効データ数の閾値を5人とした指名・非指名選手の平均値差のヒートマップ" width="260"></a></td>
<td><a href="images/2026-12-08-min-sample-10.png"><img src="images/2026-12-08-min-sample-10.png" alt="有効データ数の閾値を10人とした指名・非指名選手の平均値差のヒートマップ" width="260"></a></td>
<td><a href="images/2026-12-08-min-sample-20.png"><img src="images/2026-12-08-min-sample-20.png" alt="有効データ数の閾値を20人とした指名・非指名選手の平均値差のヒートマップ" width="260"></a></td>
</tr></tbody>
</table>

本人提供の分析結果です。閾値を満たさないセルは非表示となり、空白は差が0であることを意味しません。

以下は本人の分析記録に基づきます。有効データ数の集計表は未掲載です。

- 閾値を5人・10人・20人と変更し、ヒートマップの表示対象を比較した。
- 閾値を高くすることで、少数のデータに基づく極端な値が表示対象から除外された。
- DB・LSは5人の閾値でも全項目が非表示となった。
- 閾値を20人に変更しても、多くのポジションで指名選手の運動能力が高い傾向が維持された。
- OG・OTの敏捷性については、すべての閾値で指名選手の方が高いという結果が維持された。

### 分析上の注意点

- 有効データ数の少なさには、選手数そのものが少ない場合と、欠損値が多い場合がある。
- 閾値の設定によって、特定のポジションが分析対象から除外される。
- 今回の閾値は探索的分析のための暫定的な基準である。
- 感度分析は結果の解釈が分析条件にどの程度依存するかを確認するものであり、統計的有意性を保証するものではない。
- **マスク処理では元データを削除せず、表示対象のみを変更している。** このコードでは平均値差を再計算せず、同じ値に対して閾値ごとの表示条件を適用している。

### 次回の学習予定

- データ分布の理解
- 箱ひげ図（Boxplot）の作成
- 指名・非指名選手の身体能力の分布の比較
- 外れ値と四分位範囲（IQR）の理解

## コードと成果物について

コードは本人が提供した学習記録を掲載しています。`train` に対象データを読み込んだ状態を前提とする抜粋で、元データ・Notebook本体はこのページには含めていません。実行結果として、12月3日の欠損率、12月5日の標準化、12月7日の指名・非指名の平均値差のヒートマップを掲載しています。

指名率として平均値を読むには、`Drafted` が「指名あり=1、なし=0」であることが前提です。
`count` は `Drafted` の欠損値を除いた件数、`sum` はこの前提での指名人数、`mean` は0〜1の比率です（%表示は100倍）。
指名結果に欠損があれば、集計対象はポジション内の全選手数と一致しない場合があります。

Notebook本体とその他の公開可能な実行結果は、準備ができ次第追加します。提出スコアは未記載です。

---

学習内容・提出状況・コードは本人の記録に基づきます。ページ構成と文章の整理にはAIを使用しています。  
最終更新：2026年12月8日
