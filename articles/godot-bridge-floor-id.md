---
title: "Godotの立体盤面設計：橋の上と下、同じマスなのに別の場所"
emoji: "🌉"
type: "tech"
topics: ["godot", "ゲーム開発", "javascript"]
published: false
---

橋の上と真下に、ユニットを1体ずつ置きたい。平面座標はどちらも `(2, 1)` です。でも、片方が橋を渡ったからといって、真下のユニットまで動いては困ります。

この記事では、**マスの識別・画面への投影・描画順・クリック・移動**を分けて、橋の上下を扱う方法を紹介します。Godotで設計するときの話ですが、挙動はエンジンなしで動くJavaScriptの小さな例で確かめます。

## まず「同じ場所」の意味を分ける

| 決めたいこと | 何を見るか | この例での答え |
| --- | --- | --- |
| 同じマスか | `(x, y, floor_id)` | 橋と地面は別々に占有できる |
| どこに表示するか | `(x, y)` と高さ | 橋の中心は地面より12px上 |
| どちらを手前に描くか | 描画順 | この場面では橋が手前 |
| どちらをクリックしたか | 当たり候補と選択規則 | 両方に当たれば橋を優先 |
| 歩いて行けるか | 隣接条件と接続 | 階段などがなければ上下を直接移動できない |

### 床IDは高さではない

今回の地面は `(2, 1, 0)`、橋は `(2, 1, 1)`。最後の数字は床の識別子です。**橋の高さを変えても、同じ床である限り床IDは変えません。** 逆に、同じ高さにある床でもゲーム上区別したいなら、別のIDを持てます。

Godotなら [`Vector3i`](https://docs.godotengine.org/en/4.8/classes/class_vector3i.html) は3整数を持てるので、盤面のキーに使えます。この例の `z` に入れるのは床ID。`z + 1` が上の階とは限らず、キー同士の距離も、そのまま移動距離にはなりません。橋がない平面マップは `floor_id = 0` のままで始められます。

### 絵の上下と、クリックの上下は別

サンプルでは平面のマスを幅64px・高さ32pxのひし形に投影し、高さ1につき画面のYを12px引きます。地面の中心は `(32, 48)`、橋は `(32, 36)`。中心は違いますが、ひし形が重なるので、その間の `(32, 42)` は両方に当たります。

このサンプルでは、見えている候補だけを集め、描画順 `order` をクリック時の優先度にも使うので、橋を選びます。これは**サンプルで選んだ規則**です。橋の下にいるユニットを操作したいゲームなら、床の表示を切り替える、候補を順送りする、現在の床を優先する、といった別の規則を選べます。絵の手前が、操作したい対象とは限りません。

Godot 4.8の [`CanvasItem`](https://docs.godotengine.org/en/4.8/classes/class_canvasitem.html#class-canvasitem-property-y-sort-enabled) でも、Yソートは描画順を決める機能で、入力の順序を決めるものではありません。[Viewportの2D物理ピッキング](https://docs.godotengine.org/en/4.8/classes/class_viewport.html#class-viewport-property-physics-object-picking-sort) を使うなら、ソートは描画の `z_index` とシーンツリー上の位置を参照し、[通知を1件に絞る設定](https://docs.godotengine.org/en/4.8/classes/class_viewport.html#class-viewport-property-physics-object-picking-first-only) は別です。以下のクリック処理はどちらの設定も再現せず、盤面側で独自に候補を選びます。

### 層をまたぐ移動は、つながっている場所だけ

この例では同じ床の水平移動と、床をまたぐ接続を分けます。上下の平面座標が一致していても、接続がなければ行き来できません。床をすり抜けて登れるなら、それは階段ではなく特殊能力です。階段やはしごを置くなら「どのマスからどのマスへ」を明示します。以下のコードで足すのは一方向の接続だけ。往復させたいなら逆向きも足します。

[van Toll、Cook、Geraertsの多層環境の研究（2011）](https://research-portal.uu.nl/en/publications/navigation-meshes-for-realistic-multi-layered-environments/) も、多層での経路探索を扱います。この記事の接続表は整数マス用の最小例で、論文のナビゲーションメッシュの実装ではありません。

## Node.jsで10件を確かめる

次のコードを `bridge.cjs` に保存し、`node bridge.cjs` を実行します。外部パッケージは不要です。

```js
const assert = require('node:assert/strict');
const ground = { id: 'ground', x: 2, y: 1, floor: 0, height: 0, order: 0 };
const bridge = { id: 'bridge', x: 2, y: 1, floor: 1, height: 1, order: 1 };
const cells = [ground, bridge];
const flatKey = c => [c.x, c.y].join(',');
const cellKey = c => [c.x, c.y, c.floor].join(',');

function project(c) {
  return [32 * (c.x - c.y), 16 * (c.x + c.y) - 12 * c.height];
}

function hit(c, px, py) {
  const [sx, sy] = project(c);
  return Math.abs(px - sx) / 32 + Math.abs(py - sy) / 16 <= 1;
}

function candidates(list, px, py) {
  return list.filter(c => c.visible !== false && hit(c, px, py))
    .sort((a, b) => b.order - a.order || a.floor - b.floor)
    .map(c => c.id);
}

function canStep(a, b, links) {
  if (a.floor !== b.floor) {
    return links.has(cellKey(a) + '>' + cellKey(b));
  }
  return Math.abs(a.x - b.x) + Math.abs(a.y - b.y) === 1
    && a.height === b.height;
}

assert.equal(new Map(cells.map(c => [flatKey(c), c.id])).size, 1);
assert.equal(new Map(cells.map(c => [cellKey(c), c.id])).size, 2);
assert.deepEqual(cells.map(project), [[32, 48], [32, 36]]);
assert.deepEqual(candidates(cells, 32, 42), ['bridge', 'ground']);
assert.deepEqual(candidates([ground, { ...bridge, visible: false }], 32, 42), ['ground']);
assert.deepEqual(candidates(cells, 32, 56), ['ground']);
assert.deepEqual(candidates(cells, 0, 0), []);
assert.deepEqual(candidates([bridge, ground], 32, 42), ['bridge', 'ground']);
assert.equal(canStep(ground, bridge, new Set()), false);
assert.equal(canStep(ground, bridge, new Set(['2,1,0>2,1,1'])), true);
console.log('10 checks passed');
```

結果は `10 checks passed`。同じ `(32, 42)` でも、何が見えているかで候補が変わり、配列に入れた順番では優先度が変わらないことを確かめました。

| 同じクリック座標 `(32, 42)` で | 候補（優先順） |
| --- | --- |
| 両方見えている | 橋、地面 |
| 橋を非表示にする | 地面だけ |
| 入力の配列を逆順にする | 橋、地面（順番は変わらない） |

ここで確認したのは合成例のキー・投影・クリック・移動です。Godotの実行時の描画や物理ピッキング、実ゲームでの挙動は測っていません。例えば実際の橋では、ユニットの足元を基準にした前後関係、欄干や橋桁の遮蔽、透明な部分での選択も別に決める必要があります。

## 自分の盤面で最初に試すなら

1. **同じ `(x, y)` に2マス置く。** 上下に別ユニットを置き、保存・読み込み後も2体が別々に残るかを見る。
2. **重なって見える点を1つ選ぶ。** 両方表示・片方非表示・生成順の逆転でクリックし、意図した候補を選べるかを見る。タイル絵の管理には複数の [`TileMapLayer`](https://docs.godotengine.org/en/4.8/classes/class_tilemaplayer.html) を使えますが、それだけで占有や選択の規則が決まるわけではありません。
3. **階段がない状態と、ある状態を比べる。** 前者では上下を直接移動できず、後者では指定した入口でだけ床を移れるかを見る。

自分なら、最初の回帰テストは「橋と地面を同時に占有できる」にします。ここが壊れていると、描画順やクリックを直しても、上下の一方がそもそも盤面に存在しないからです。
