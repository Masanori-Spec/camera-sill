# CameraSill — 固定 Camera2D の共通ズーム・オフセット設計レビュー

[配布ZIPをダウンロード](./CameraSill-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


横長と縦長の画面、部屋の端、画面上に残したい展示物やUI余白を別々に考えると、カメラの中心位置や視野が想定とずれることがあります。CameraSill は Godot の固定Camera2Dについて、各場面に許された候補から、保護画面矩形、最小投影サイズ、部屋外露出許容値を全て満たす**共通レシピの種類数・変更費用を最小化**します。

合成展示室7場面で5→3種類、旧23件の違反→0、変更費用11（上限15）。上限10では4種類を残します。

## 使い方

ZIP展開後、examples/card.pdf または examples/studio/review.html を開きます。Godot 4.8 では examples/studio/godot/project.godot をインポートしF5。SPACEで旧／新、左右キーで場面・窓サイズを比較。表示は保存されたSubViewport/Camera2Dを読み込み、実際のカメラ中心と変換を取得した図です。

Python 3.10+（計画は標準ライブラリのみ）、Godot 4.8（ネイティブ確認）。PDF再生成にはReportLab。

```sh
python3 camerasill.py examples/studio.json my_review
godot --headless --path my_review/godot --audio-driver Dummy --rendering-method gl_compatibility -- --report /absolute/native.json --save-recipes /absolute/approved_recipes.json
```

新規ディレクトリ指定。plan.json、review.html、候補ごとの実TSCNを持つGodotプロジェクトを生成。終了値0=PASS、3=HOLD、1=入力/I/Oエラー。ネイティブ確認は計画との不一致や新候補の違反時にHOLDとし、承認レシピJSONを出力しません。出力パスは新規にしてください。

## 入力

- title、budget（0〜500）、recipes（1〜10）。IDはASCII英数字/下線、英字開始・30文字以下。zoom8=4/8/16/32は倍率0.5/1/2/4。offsetは各軸整数の世界座標単位 ±2048。同じ設定の重複禁止。
- shots（1〜12）: id、room=[left,top,right,bottom]（整数±20000、正面積）、old、locked、choices=[{recipe,cost}]（0〜100、旧候補コスト0）、profiles（1〜6）。
- profile: id、size=[w,h]（16〜2048px）、target=[x,y]（整数±20000）、protect=[left,top,right,bottom]（room内の正面積矩形）、safe=[left,top,right,bottom]（画面上の包含矩形）、min_size=[w,h]（画面上最小寸法）、spill=[left,top,right,bottom]（画面pxの各辺の最大部屋外露出）。境界一致は許容。原則spillは全0、意図的余白だけ明示許可。
- 全候補×プロファイルは最大480。1場面は全プロファイル同一レシピ。変更できるのは候補割当のみ。座標や保護領域、限界値は変更しません。

最適化順: 異なる種類数、合計変更費用、変更場面数、入力場面順のIDベクトル辞書順。ロックは旧レシピ固定。全候補不適合、または予算内に割当がなければHOLD。

## 実装の範囲

固定軸平行、ドラッグ・位置スムージングなし、回転無視、均等ズーム、整数座標、中心アンカーモード。視野が部屋より大きい軸は中心に固定され、offsetはその後に足されるため、境界を設定しても世界外露出を防げない場合があります。サブピクセル1/8単位を厳密に保持し、実TSCNの実測に照合。連続移動経路、実端末アスペクト比変更、Viewportの画面合成・実GPU描画、ストレッチ後の物理ピクセル、衝突やゲームプレイ、既存シーン自動変更、他Godot版／任意倍率・スムージング等は未検証。素材は合成のみ。

詳しい計算・差分と検証は METHODS.md、VERIFICATION.md。MIT。非公開制作物。
