# 環境構築

- pyenvを利用。`eval "$(pyenv init -)"`を.zshrcに書かないとpythonのバージョンが上手く切り替わらない。
- pythonのバージョンは`3.4.1`をインストール。
- ライブラリとしてpipでnumpy、matplotlibをインストール。
  - `pip install numpy matplotlib`
- Rubyのgemfileと同様な仕組みでライブラリのバージョンを固定。
  - http://qiita.com/gymnstcs/items/9a9e0f1ed5bb0f969490
  - `pip install -r requirements.txt`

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

- これはコードをmatplotlib.pyというファイル名で保存してしまっていたため。matplotlib.pyからmatplotlib_sample.pyにリネーム。
- 次は別のエラーが発生

```bash
python matplotlib_sample.py
Traceback (most recent call last):
  File "matplotlib_sample.py", line 2, in <module>
    import matplotlib.pyplot as plt
  File ".pyenv/versions/3.4.1/lib/python3.4/site-packages/matplotlib/pyplot.py", line 114, in <module>
    _backend_mod, new_figure_manager, draw_if_interactive, _show = pylab_setup()
  File ".pyenv/versions/3.4.1/lib/python3.4/site-packages/matplotlib/backends/__init__.py", line 32, in pylab_setup
    globals(),locals(),[backend_name],0)
  File ".pyenv/versions/3.4.1/lib/python3.4/site-packages/matplotlib/backends/backend_macosx.py", line 24, in <module>
    from matplotlib.backends import _macosx
RuntimeError: Python is not installed as a framework. The Mac OS X backend will not be able to function correctly if Python is not installed as a framework. See the Python documentation for more information on installing Python as a framework on Mac OS X. Please either reinstall Python as a framework, or try one of the other backends. If you are Working with Matplotlib in a virtual enviroment see 'Working with Matplotlib in Virtual environments' in the Matplotlib FAQ
```

- `~/.matplotlib/matplotlibrcを作成`し、`backend : TkAgg`を追加することで解決
  - 参考
  - http://qiita.com/nnsnodnb/items/e8fc72ebe851b8c55a90

![](https://raw.githubusercontent.com/horie1024/deep-learning-from-scratch/master/chapter1/img/matpplotlab_sample.png)

# 1.6.3
- [Lenna.jpg](https://github.com/horie1024/deep-learning-from-scratch/blob/master/chapter1/img/Lenna.jpg)をmatplotlib.imagemジュールで表示した際以下のエラーが発生。

```bash
$ python matplotlib_image_sample.py
Traceback (most recent call last):
  File "matplotlib_image_sample.py", line 4, in <module>
    img = imread('img/Lenna.jpg')
  File ".pyenv/versions/3.4.1/lib/python3.4/site-packages/matplotlib/image.py", line 1310, in imread
    'more images' % list(six.iterkeys(handlers)))
ValueError: Only know how to handle extensions: ['png']; with Pillow installed matplotlib can handle more images
```

- png以外の拡張子には対応していないらしいので`Pillow`をインストールする
  - `pip install Pillow`
  - その結果問題なく表示された。