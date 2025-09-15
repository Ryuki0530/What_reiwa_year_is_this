# What Reiwa Year Is This

システムトレイに現在の和暦「令和X年」を表示する簡易ユーティリティ。

## 機能
- 現在の西暦から令和の年数を算出し、トレイアイコンのツールチップに表示
- 右クリックメニューに Quit を提供

## 動作要件
- Python 3.8+
- 依存ライブラリ:
  - pystray
  - Pillow

## インストール
```sh
pip install pystray Pillow
```

## 実行
```sh
python main.py
```

実行するとシステムトレイに赤い四角形のアイコンが表示され、ツールチップに「令和X年」と表示されます。メニューの「Quit」で終了できます。

## 実装概要
- アイコン画像生成: [`create_image`](main.py)
- 終了ハンドラ: [`on_quit`](main.py)
- 令和年計算: [`reiwa_year`](main.py)
- エントリーポイント: [`main`](main.py)

## ライセンス
MIT