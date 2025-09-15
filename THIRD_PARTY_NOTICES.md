# Third-Party Licenses

このプロジェクトは以下のOSSに依存しています。各ライブラリのライセンス条項はリンク先を必ずご確認ください。

## pystray
- 名称: pystray
- 用途: システムトレイアイコン表示
- ライセンス: LGPL-3.0-only
- ホーム: https://github.com/moses-palmer/pystray
- ライセンス本文: https://www.gnu.org/licenses/lgpl-3.0.en.html
- 注意事項:
  - LGPL-3.0は動的リンクでの利用を想定しています。pystray自体を改変して配布する場合は、改変版のソース公開義務等が発生します。
  - アプリをバイナリ配布（PyInstaller等）する場合は、LGPL遵守のために、ユーザーがpystrayを差し替え可能な形で配布する、または該当部分のソース提供等の対応が必要になる場合があります。

## Pillow
- 名称: Pillow
- 用途: 画像生成
- ライセンス: HPND（PIL Software License）
- ホーム: https://github.com/python-pillow/Pillow
- ライセンス本文: https://raw.githubusercontent.com/python-pillow/Pillow/main/LICENSE
- 注意事項:
  - 寛容系ライセンスで、MIT互換です。著作権表示とライセンス表示を配布物に含めてください。

---

配布時の一般的な遵守例:
- このプロジェクトの`LICENSE`（MIT）に加えて、本ファイル（`THIRD_PARTY_NOTICES.md`）を配布物に同梱
- バイナリ配布を行う場合は、LGPL準拠のための手当（差し替え可能性、ソース提供等）を検討
