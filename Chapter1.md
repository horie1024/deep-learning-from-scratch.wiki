# 環境構築

- pyenvを利用。`eval "$(pyenv init -)"`を.zshrcに書かないとpythonのバージョンが上手く切り替わらない。
- pythonのバージョンは`3.4.1`をインストール。
- ライブラリとしてpipでnumpy、matplotlibをインストール。
  - `pip install numpy matplotlib`


# 1.6
- matplotlibを動かそうとすると上手く動かない

```bash
$ python matplotlib.py
Traceback (most recent call last):
  File "<frozen importlib._bootstrap>", line 2218, in _find_and_load_unlocked
AttributeError: 'module' object has no attribute '__path__'

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "matplotlib.py", line 2, in <module>
    import matplotlib.pyplot as plt
  File "deep-learning-from-scratch/chapter1/matplotlib.py", line 2, in <module>
    import matplotlib.pyplot as plt
ImportError: No module named 'matplotlib.pyplot'; 'matplotlib' is not a package
```

