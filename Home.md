# 「Python」の習得

## １. 言語の特色、概要
* スクリプト言語
* 拡張子"`.py`"がPythonのファイル
* インデントすることで実行行と記述することができるので他の言語と比べて誰が記述しても同じようなフォーマットとなる
* ライブラリが豊富でグラフや作図も可能

## ２. 開発環境
* スクリプト言語なのでどの環境でも作成＆実行が可能です。
### Cloud9編
[[>>>|Cloud9]]
### Windows編
[[>>>|Windows]]
### macOS編
[[>>>|macOS]]

## ３. プログラム
公式の[Pythonチュートリアル](https://docs.python.org/ja/3/index.html)の内容を実施。<br>

if文
```Python
x = int(input("Please enter an integer:"))
if x < 0:
    X = 0
    print('Negative changed to zero')
elif x==0:
    print('Zero')
elif x==1:
    print('Single')
else:
    print('More')
```

実行結果
```
$ python test.py
Please enter an integer:1
Single
$ python test.py
Please enter an integer:31
More
$ python test.py
Please enter an integer:0
Zero
```

