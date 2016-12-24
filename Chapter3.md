# 3章 ニューラルネットワーク

## パーセプトロンとニューラルネットワーク
- パーセプトロンはコンピュータのような複雑な複雑な処理も表現できるが、適切な重みを求める作業は人の手でやらなければいけない。
- ニューラルネットワークは重みをパラメータをデータから学習できる。

## 3.1
- ニューラルネットの図で、左の層から順に、**「入力層」****「中間層(隠れ層)」****「出力層」**と呼ぶ。
- 入力信号の総和を出力に変換する関数を**活性化関数**と言う。
  - 入力信号の総和がどう活性化するかを決定。
- パーセプトロンからニューラルネットワークに進む上で活性化関数が重要になる

## 3.2
- NumPyの配列に対しての不等号による演算 -> bool値の配列になる
  ```
  x = np.array[-1.0, 1.0, 2.0]
  y = x > 0
  y
  array([False, True, True], dtype=bool)
  ```

  - y.astype(np.int)でintの配列に変換。astypeの引数に変換したい型を指定。
- 活性化関数には代表的なものが幾つかある。
  - ステップ関数
  - シグモイド関数
  - ReLU(Rectified Linear Unit)関数
　　- 出力が0以下なら0、0を超えていればそのまま出力する。
    - 最近はReLUがよく使われる。
- 線形関数と非線形関数
  - ステップ関数、シグモイド関数、ReLU関数は非線形関数。
  - 活性化関数には非線形関数を使う必要がある。
    - Q. なぜ線形関数ではダメか？
    - A. 線形関数では非線形文理ができない
  - 活性化関数に線形関数を用いた場合、層を重ねてもそれと同じことを実現可能な単純パーセプトロンが存在する。

### ステップ関数のグラフ

[コード](https://github.com/horie1024/deep-learning-from-scratch/blob/master/chapter3/step_function.py)

![](https://raw.githubusercontent.com/horie1024/deep-learning-from-scratch/master/chapter3/img/step_function.png)

### シグモイド関数のグラフ

[コード](https://github.com/horie1024/deep-learning-from-scratch/blob/master/chapter3/sigmoid_function.py)

![](https://raw.githubusercontent.com/horie1024/deep-learning-from-scratch/master/chapter3/img/sigmoid_function.png)

### ReLU関数

[コード](https://github.com/horie1024/deep-learning-from-scratch/blob/master/chapter3/relu_function.py)

![](https://raw.githubusercontent.com/horie1024/deep-learning-from-scratch/master/chapter3/img/relu_function.png)

## 3.3 多次元行列の計算

- 多次元行列で重みを表すと行列の内積を求めることで入力を簡単に計算できる。

## 3.4 3層ニューラルネットワークの実装

- 入力、重み、バイアスを行列で表し、行列の内積演算で重み付き和を計算。
- 重み付き和を活性化関数に通して最終的な出力を得る。
- 出力を入力にして次の層でも同じように重み付き和を得る。
- 入力をそのまま出力する関数を**恒等関数**と言う。
- 出力層の活性化関数を**σ（シグマ）**で表し、隠れ層の活性化関数**h**で表す。

## 3.4.3 実装まとめ

- forward: 入力から出力方向への伝達処理を表す。
- backward: 出力から入力方向への伝達処理を表す。

## 3.5 出力層の設計

- 回帰問題では恒等関数、分類問題ではソフトマックス
  - 入力データから連続的な数値を予測を行う問題 = 回帰問題
  - データがどのクラスに属するか分類を行う問題 = 分類問題

## 3.5.2 ソフトマックス関数の実装上の注意

- 指数関数の爆発性によるオーバフローに注意する。
- 入力の値のうち最も大きな値を各入力から引くことで対策。

## 3.5.3 ソフトマックス関数の特徴

- ソフトマックス関数の出力は0~1.0の間の実数になる。したがって、ソフトマックス関数の出力を確率として解釈できる。
- 指数関数は単調増加なのでソフトマックス関数を適応しても各要素の大小関係は変化しない。
- 指数関数の計算にはコンピュータのリソースを消費するので出力層のソフトマックス関数は省略するのが一般的。

## 3.6

- `urllib.request.urlretrieve`で指定したURLからファイルを取得(python 3.x)。
- `__file__`でスクリプトが実行されているディレクトリを取得。
