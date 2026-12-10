---
title: "Godotの残像を巻き戻しても同じにする：Trail3DとLine2D"
emoji: "⏪"
type: "tech"
topics: ["godot", "gdscript", "ゲーム開発", "vfx"]
published: false
---

ゲームのリプレイを途中まで飛ばすと、同じ時刻なのに残像が短い。再生中に「通った点」を少しずつ足す実装だと、そこまでどう来たかで絵が変わります。

[Godot 4.8正式版](https://godotengine.org/download/archive/4.8-stable/)で新しい `Trail3D` を動かし、2Dでは「再生・直接ジャンプ・巻き戻しで同じ点列を得る」作り方を `Line2D` で確認しました。記事の後半は4.7.2でも試せます。

## 3DではTrail3Dをそのまま使える

[Trail3D](https://docs.godotengine.org/en/latest/tutorials/3d/using_trail_3d.html) は、シーン上で動いた軌跡を描く3Dノードです。今回は空の3Dシーンに平行投影のカメラを置き、赤い残像（幅0.55、寿命0.4秒）を出す最小構成にしました。約35msおきに5地点へ動かし、発生を止めたあと0.65秒待ちます。

Windows / RTX 4080 SUPER / Compatibilityで、320×180のSubViewportを撮った結果です。

| 撮影した場面 | 赤の条件を満たした画素数 |
| --- | ---: |
| 発生させる前 | 0 |
| 移動中 | 2,659 |
| 発生停止後、0.65秒待った時点 | 0 |

画素数は `r > 0.65 && g < 0.3 && b < 0.3` を数えた一例で、速度の測定ではありません。確認できたのは、動きに沿って描かれ、発生を止めると消えることまで。ネイティブの `Trail3D` を任意時刻へシークさせる実験ではありません。

## 2Dリプレイでは「いつ見ても同じ時刻」を作る

ログの点を再生フレームごとに足すと、普通に再生したときは3点、いきなり目的地に飛んだときは1点、といった差が出ます。リプレイの巻き戻しボタンを押しただけなのに、残像の寿命まで変わっては困ります。

そこで、時刻 `t` を受け取るたびに、元データから **`t - 寿命` 以上、`t` 以下の点**を取り出します。ここで使うのは実時間ではなく、リプレイの時刻です。

次は、空プロジェクトの `replay_trail.gd` に置いて、`godot --headless --path . --script res://replay_trail.gd` で確認できる例です。Godotの実行ファイル名は環境に合わせて置き換えてください。

~~~gdscript
extends SceneTree

const SAMPLES = [[0, 0], [100, 8], [200, 20], [300, 32], [400, 50]]
const LIFE_MS = 220

func _initialize() -> void:
	run.call_deferred()

func redraw(line: Line2D, t: int) -> PackedVector2Array:
	var points := PackedVector2Array()
	for sample in SAMPLES:
		if t - LIFE_MS <= sample[0] and sample[0] <= t:
			points.append(Vector2(sample[1], sample[1] * 0.5))
	line.points = points
	return points

func run() -> void:
	var normal := Line2D.new()
	var seek := Line2D.new()
	root.add_child(normal)
	root.add_child(seek)
	for t in [0, 100, 200]:
		redraw(normal, t)
	var played := redraw(normal, 300)
	var jumped := redraw(seek, 300)
	assert(played == jumped)
	assert(jumped == PackedVector2Array([
		Vector2(8, 4), Vector2(20, 10), Vector2(32, 16),
	]))
	print("play/seek 300 ms: ", jumped)
	print("rewind 100 ms: ", redraw(normal, 100))
	print("expired 700 ms: ", redraw(normal, 700))
	quit()
~~~

同じ時間範囲の取り方を4.8正式版と4.7.2で実行し、以下の点列を確認しました。

| 操作 | 残る点（入力順） |
| --- | --- |
| 300msまで再生／直接300msへ | (8,4)、(20,10)、(32,16) |
| 100msに巻き戻す | (0,0)、(8,4) |
| 700msへ進める | なし |

これは `Line2D` に渡った点列の比較で、画素の完全一致までは測っていません。点が1個なら線分はできません。また、この例では間の点を補間していないので、滑らかさが必要なら再生時とシーク時で同じ補間を使います。

## 自分のゲームで試すなら

- **時間**：停止中は `t` を固定、1.5倍速では `t` の進み方だけを変える。尾の色を変えるなら点の年齢も `t - sample_time` から求める。
- **軌跡の切れ目**：瞬間移動や弾の差し替えをまたいで線を結ばない。別の区間としてそれぞれ描く。
- **規模**：長い試合では全件を毎回読む必要はない。時刻順の配列なら、先頭を二分探索し、寿命内のぶんだけ読む。
- **比較**：通常再生、直接ジャンプ、巻き戻しで、同じ `t` の点列・区間・点の年齢を比べる。画面の見え方は別に実機で見る。

要点は、残像を「前フレームの続き」ではなく「この時刻の絵」として作ること。巻き戻せる演出が増えても、比較すべきものは同じです。
