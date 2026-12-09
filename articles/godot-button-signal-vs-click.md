---
title: "Godotでテストは通るのに、ボタンが押せない"
emoji: "🖱️"
type: "tech"
topics: ["godot", "gdscript", "test", "ゲーム開発"]
published: false
---

Godotでボタンの `pressed` を直接発火させるテストは通るのに、画面では押せない。透明なパネルを一枚置くだけで、この食い違いを再現できた。ボタンの処理を試すテストと、クリックがボタンまで届くかを試すテストを分けると、この手のバグを拾える。

## 透明でも、そこにいる

`Control` の下に `Button` を置き、同じ位置・大きさの `ColorRect` をあとから追加する。色のアルファ値はゼロ。見た目にはボタンしかないが、`ColorRect` は表示中で、入力の扱いは `mouse_filter` が決める。透明になったのは見た目だけ。受付の仕事はちゃんと続けていた。

同じボタンに対して、次の二通りで `pressed` が何回発火したかを数えた。

1. **直接発火**：`button.pressed.emit()` で、接続した処理が呼ばれるかを見る。
2. **座標から入力**：ボタン中央へ、マウスの移動・左ボタンの押下・解放を `Viewport.push_input(event, true)` で送り、GUIの入力経路を通す。

## Godot 4.7.2で試した結果

Windows版の Godot 4.7.2 stable で、下の再現コードをヘッドレス実行した。数字は操作1回あたりの発火回数。

| 透明なパネル | 直接発火 | 座標から入力 |
| --- | ---: | ---: |
| 非表示（比較用） | 1 | 1 |
| `MOUSE_FILTER_STOP` | 1 | 0 |
| `MOUSE_FILTER_PASS` | 1 | 0 |
| `MOUSE_FILTER_IGNORE` | 1 | 1 |

`PASS` で下のボタンに届かなかったのがポイント。今回のパネルとボタンは同じ親を持つ兄弟なので、パネルで処理されなかった入力が親へ進んでも、背後の兄弟であるボタンに送り直されるわけではない。飾り専用なら `IGNORE` が候補になる。逆に、背後を操作させないためのモーダルは `IGNORE` にしない。

入力の仕様は [Godot公式：ControlのMouseFilter](https://docs.godotengine.org/en/4.7/classes/class_control.html#enum-control-mousefilter) と [Viewport.push_input](https://docs.godotengine.org/en/4.7/classes/class_viewport.html#class-viewport-method-push-input) を参照。

## 手元で再現する

空のフォルダに次の `project.godot` と、下の `button_routes.gd` を置く。

```ini
config_version=5

[application]
config/name="ZennButtonRoutes"
```

```sh
godot --headless --path . --script res://button_routes.gd
```

実行ファイル名は環境に合わせて読み替えてほしい。4条件の結果が表示され、表と違う結果があれば終了コード1になる。

:::details button_routes.gd
```gdscript
extends SceneTree

var presses := 0

func _initialize() -> void:
	call_deferred("_run")

func _run() -> void:
	var vp := SubViewport.new()
	vp.size = Vector2i(240, 120)
	root.add_child(vp)
	var ui := Control.new()
	ui.size = Vector2(240, 120)
	vp.add_child(ui)
	var button := Button.new()
	button.text = "Deploy"
	button.position = Vector2(40, 30)
	button.size = Vector2(120, 50)
	button.action_mode = BaseButton.ACTION_MODE_BUTTON_RELEASE
	button.pressed.connect(func(): presses += 1)
	ui.add_child(button)
	var overlay := ColorRect.new()
	overlay.position = Vector2(40, 30)
	overlay.size = Vector2(120, 50)
	overlay.color = Color(0, 0, 0, 0)
	ui.add_child(overlay)
	await process_frame
	vp.notify_mouse_entered()
	var failures := 0
	for row in [["plain", false, Control.MOUSE_FILTER_STOP, 1],
			["STOP", true, Control.MOUSE_FILTER_STOP, 0],
			["PASS", true, Control.MOUSE_FILTER_PASS, 0],
			["IGNORE", true, Control.MOUSE_FILTER_IGNORE, 1]]:
		overlay.visible = row[1]
		overlay.mouse_filter = row[2]
		await process_frame
		presses = 0
		button.pressed.emit()
		var direct := presses
		presses = 0
		_click(vp, button.get_global_rect().get_center())
		var routed := presses
		print("%s direct=%d routed=%d" % [row[0], direct, routed])
		if direct != 1 or routed != row[3]:
			failures += 1
	quit(1 if failures else 0)

func _click(vp: SubViewport, point: Vector2) -> void:
	var motion := InputEventMouseMotion.new()
	motion.position = point
	motion.global_position = point
	vp.push_input(motion, true)
	for is_down in [true, false]:
		var click := InputEventMouseButton.new()
		click.button_index = MOUSE_BUTTON_LEFT
		click.pressed = is_down
		click.button_mask = MOUSE_BUTTON_MASK_LEFT if is_down else 0
		click.position = point
		click.global_position = point
		vp.push_input(click, true)
```
:::

## 自分の画面に足すなら

シグナルを直接発火させるテストは残す。その横に、よく使うボタンを一つ選んで、**実際の画面構成で座標からクリックして1回発火するテスト**を足す。さらに、モーダルで覆った状態では0回になることも確かめれば、押せないバグと、押せてはいけないのに押せるバグを両方拾える。

今回のコードが確かめるのは、`SubViewport` 内のGUIの入力経路まで。OSの実クリック、タッチ、ウィンドウの解像度違いまで保証するわけではない。そこは実際の画面で別に確かめる。
