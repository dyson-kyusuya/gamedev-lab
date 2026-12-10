---
title: "Godot 4.8正式版の新機能まとめ。5つは実際に動かした"
emoji: "🧩"
type: "tech"
topics: ["godot", "gdscript", "ゲーム開発", "ui"]
published: false
---

Godot 4.8の新機能を、まず公式リリースページに沿って一覧にし、そのうち5つをWindowsの正式版で動かしました。2Dゲームなら、まず見てほしいのは文字の自動縮小と、小さいボタンのクリック余白です。文字は枠に収めたいけど、指まで小さくなるわけではないので。

## 公式発表に載った変更をひと通り

対象は [Godot 4.8公式リリースページ](https://godotengine.org/releases/4.8/) のハイライトと分野別に紹介された項目です。全修正の羅列ではありません。個別の修正まで調べるなら [全変更履歴](https://github.com/godotengine/godot/blob/4.8-stable/CHANGELOG.md) へ。表の「実測」以外は公式資料で確認した内容で、手元で動かしたという意味ではありません。

| 分野 | 4.8で変わったこと |
| --- | --- |
| ハイライト：演出・検索 | **Trail3D（実測）**、スクリプトから使える **FuzzySearch（実測）** とQuick Openの検索改善、UIイベントにテーマから効果音 |
| ハイライト：エディター | 主要画面をドック化、VisualShaderのノードグループ、シンボル名の変更（実験的） |
| ハイライト：環境・描画 | Android/Java SDKとGradleフォルダーの管理を自動化、テクスチャのミップレベルを必要に応じて読み込む機能（Forward+／Mobile）、OpenXR Spatial Containers |
| コア・ドキュメント | テキスト形式のObject Variantでプロパティごとに改行、大量の子ノード削除を高速化、LibGodotのメインスレッド管理を厳密化、クラスリファレンスの注意枠、Quick Settingsに説明ツールチップ |
| 2D・3D制作 | 2D Scene Painterの操作案内、BoneSpaceAdjuster3Dと骨のスキン拡縮、3Dエディターのフリールック慣性を既定で再有効化、GridMapのビューごとの編集軸とオクタント可視化 |
| GUI | Treeの親項目をスクロール時に残す表示、**Label／RichTextLabelの自動縮小（Labelのみ実測）**、SpinBoxの書式指定、TabBarのタブ幅戦略 |
| エディター：ツリー・素材 | ドラッグでシーンツリーの可視性をまとめて切り替え、スクリプトのメソッド一覧をツリー化、FileSystem操作を改善、リソース作成の流れを改善、テクスチャ情報の重ね表示を切り替え |
| エディター：ビュー・試遊 | GameビューでCanvasItemを操作、新規プロジェクトではゲームの埋め込みが既定に、埋め込みツールバーを整理、FileSystemから個別シーンを起動、2Dエディターの情報／フレーム時間パネル、2D・3Dツールバーを整理 |
| エディター：編集・設定 | 置換結果のプレビュー、廃止予定プロパティの警告、Inspectorの見出しとメタデータ表示の整理、enumの整数値のツールチップ、プロパティのクリップボードの公開、版更新時の移行ツール、既定カラーピッカー形状をHSV Circleへ、進捗のタスクバー表示 |
| アニメーション・入出力 | Makima補間、AnimationNodeObservers、エクスポート設定の絞り込みとmacOSアーキテクチャ選択、取り込み時にアルファテストの被覆率を維持する設定 |
| 入力・翻訳 | ゲームパッドのタッチパッド、画面タッチの長押し、ジャイロの自動校正、端末の姿勢取得、非アクティブ時のゲームパッド入力を新規プロジェクトで既定無視、疑似ローカライズのプレビュー |
| 物理 | **2D／3Dの結果オブジェクト再利用型クエリ（2Dレイのみ実測）**、剛体の任意座標での速度取得 |
| 描画・シェーダー | アトラスの部分更新、平行光源の接触影、複数回反射を近似するAO、定数boolの数値型への暗黙変換、ASTC 6×6と高品質圧縮、ライトマップの鏡面反射、シェーダー定数の浮動小数点表記を決定的に、空の反射に非ボリューム霧、Compatibilityのデカール、マルチレイヤー投影カメラ |
| XR・アクセシビリティ | visionOS XR、XREAL Aura、XRカメラ関連の変更、Android XR／Pico／Apple Vision ProでWebXR、Android／iOSにAccessKitによる読み上げ対応 |
| プラットフォーム | AndroidのAAR書き出し・タッチ・画面対応、Apple組み込みプラグインのSwift Package Manager対応・CoreAudio休止、WebエディターのMessagePortデバッグ・Sample音声ドライバー修正、Windowsの通知・高ポーリングレートのマウス対策 |
| スクリプト | .NET 10が最低要件、GodotSharpのデバッグビルド最適化、C#の `IgnoreMember`、C++との呼び出し最適化。GDScriptは文字列によるコメントを不可に、終了処理の堅牢化、警告・エラーの下線 |
| 全変更履歴から追加 | **BaseButtonのクリック余白（実測）**。小さいUIを扱うなら、一覧の大物に負けず実用的 |

## 正式版で動かした5つ

Windowsの別プロジェクトで、標準版 `4.8.stable.official.6b1d9928d` を使用。描画ありの試験はRTX 4080 SUPER／Compatibilityです。既存ゲームのプロジェクト移行やAndroidへの書き出しはしていません。

### 1. 文字の自動縮小：600pxなら32、140pxなら8

同じ英語のラベルで、高さ50、フォントサイズの下限8・上限32に設定。描画後に `get_rendered_font_size()` を読むと、幅600では32、幅140では8でした。8は今回指定した下限で、既定値ではありません。[LabelのAPI](https://github.com/godotengine/godot/blob/4.8-stable/doc/classes/Label.xml)

~~~gdscript
# 既存のLabelに設定し、描画がある実行で確認する
label.text = "An unexpectedly long game label"
label.add_theme_font_size_override("font_size", 32)
label.resize_font_to_fit = true
label.minimum_font_size = 8
label.maximum_font_size = 32
label.size = Vector2(140, 50)
await RenderingServer.frame_post_draw
print(label.get_rendered_font_size())
~~~

使うときは「入る最小値」より「読める最小値」を先に決めたいところ。下限でも無理なら、短い表示名・折り返し・別欄への表示を検討します。日本語や折り返しは今回未測定です。

### 2. クリック余白：40×32のボタンで、5px外を押せた

位置 (40,40)、サイズ40×32のボタン。マウス移動を送ってから同じ座標で押下と解放を送り、`pressed` の回数を数えました。Windowsの描画あり実行では、右端から5px外は余白0で反応せず、余白8で反応。右端から9px外は反応せず、ボタンの矩形も変わりませんでした。

~~~gdscript
# Button（BaseButtonの派生）に設定
button.add_theme_constant_override("click_margin", 8)
~~~

[変更PR](https://github.com/godotengine/godot/pull/116763)のとおり見た目と入力範囲を分けられます。一方、今回のヘッドレス試験では余白内のクリックを再現できませんでした。原因は未特定です。シグナル直呼びで代用せず、描画ありで中央・少し外・隣のボタンを押して比べるのがおすすめ。スマホの実タップと隣のボタンとの競合は未測定です。

### 3. FuzzySearch：表示名は曖昧でよい。IDは別で引く

~~~gdscript
var labels := PackedStringArray(["Mana Potion", "Greater Health Potion", "Poison Vial"])
for result in FuzzySearch.new().search_all("health potion", labels):
	print(result.target)
~~~

この3件では `Greater Health Potion` だけが返りました。アイテム欄や技一覧で「名前を全部覚えていない」人には便利そうです。内部データの採用は文字列の完全一致や安定IDで行い、検索結果の1位を黙って確定しないようにします。日本語検索や順位の品質はこの1例では判断できません。

### 4. 2D物理レイ：当たりと外れで同じ結果オブジェクトを使う

中心 (100,100) に20×20の矩形を置き、(50,100) から (150,100) にレイを飛ばします。`intersect_ray_into()` は真を返し、結果は通常の `intersect_ray()` と同じ (90,100)。同じ結果オブジェクトを渡して y=200 にずらすと偽でした。[PhysicsDirectSpaceState2DのAPI](https://github.com/godotengine/godot/blob/4.8-stable/doc/classes/PhysicsDirectSpaceState2D.xml)

~~~gdscript
# メンバーとして一度作り、クエリごとに再利用する
var hit := PhysicsIntersectRayResult2D.new()

func check_ray(space: PhysicsDirectSpaceState2D, query: PhysicsRayQueryParameters2D) -> void:
	if space.intersect_ray_into(query, hit):
		print(hit.position)
~~~

見るべきは戻り値。外れた回に結果の中身を読んで、前の当たりを採用しないようにします。今回確認したのは命中判定と座標で、速度・割り当て量は測っていません。

### 5. Trail3D：移動で出て、止めると消えた

赤い `Trail3D` を動かすとキャプチャに赤の画素が現れ、発生を止めて寿命（0.4秒）より長く待つと0に戻りました。3Dの軌跡をノードで出せるところまで確認。2Dの戦闘リプレイにそのまま入れたり、ネイティブの残像を任意時刻へシークさせたりしたわけではありません。[Trail3Dの使い方](https://docs.godotengine.org/en/latest/tutorials/3d/using_trail_3d.html)

## どれから自分のゲームで試す？

2Dなら、小さいボタンをひとつ選び、余白0と8で、中央・縁・隣のボタンへの入力を比べます。文字は日本語の最長候補を実際の画面幅で入れ、「入ったか」と「読めるか」を分けて確認。物理クエリは、回数が多くて計測上の負担が出てから置き換えても遅くありません。

既存作品は先にコピーを作って、[4.7→4.8の公式移行ガイド](https://docs.godotengine.org/en/latest/tutorials/migrating/upgrading_to_godot_4.8.html)を確認。とくに .NET・Android・エディタープラグインを使う作品は、Windows標準版で小さなデモが動くことと、移行が済むことを分けて考えた方が安全です。
