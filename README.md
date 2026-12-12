# Rdata

立教大学 理学部「生物統計学」（2022〜2025年度）の演習で使うデータ置き場。

## 中身

- **`Animals.csv`** — 動物28種の体重（kg）・脳重量（g）・分類群（`order`）。
  R の `MASS` パッケージに含まれる `Animals` データと同じ内容を CSV にしたもの。
  **恐竜3種（Brachiosaurus・Dipliodocus・Triceratops）を含む**のがこのデータの特徴で、
  対数をとらないと散布図が読めないこと、外れ値が相関係数を壊すことを示す教材として使う。

## 使い方

第4回「2変数データの要約」の演習で、Google Colab のノートブックから
`raw.githubusercontent.com` 経由で直接読み込んでいる。

```python
url = 'https://raw.githubusercontent.com/aonoa68/Rdata/main/Animals.csv'
df = pd.read_csv(url, index_col=0)
```

授業サイト: https://aonoa68.github.io/seibutsu-toukei/

## 出典

データセット自体は R の `MASS` パッケージに含まれるもので、
本リポジトリは授業で読み込むための配布の控え。
