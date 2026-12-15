---
title: "描画エラーは3件のまま。でも中身が入れ替わっていた"
emoji: "🧪"
type: "tech"
topics: ["godot", "テスト", "ゲーム開発", "javascript"]
published: false
---

描画エラーの数を「前より増えていないか」で監視すると、古い1件が消えて新しい1件が出てもテストは通ります。逆に、描画ごとなくなるとエラーが減って、かえって良くなったように見えます。

この記事では、警告を種類と部品ごとに数えるテストを、小さな再現コードで試します。持ち帰ってほしいのは、**ログが増えていないことと、画面が正しく出ることを、別のテストで確かめる**やり方です。

## なぜ件数を数えるのか

Godotでゲームを作るとき、描画の手前までを通して分岐や計算を確認するテストが役立ちます。Godotの [CanvasItem](https://docs.godotengine.org/en/stable/classes/class_canvasitem.html) は、描画コマンドを呼べる場所に制約があります。ゲーム中なら問題のないコードでも、テストから描画処理だけを直接呼ぶと、実際の描画とは実行される文脈が違います。

既存のテスト全部をすぐには直せない場合、「少なくとも悪化させない」と件数を見るのは手軽です。ただし、チェックしているのは表示の正しさではなく、観測した区間に出たメッセージの量。既知の3件が新しい3件に総入れ替えされても、数字だけは涼しい顔です。

以下の警告コードと結果は、説明用に自作したものです。Godotが同じ形式で警告を返すという意味ではなく、実ゲームの計測値でもありません。

## ログを、文字列ではなく「種類と部品」で数える

基準の実行では、盤面のテクスチャ警告が1件、エフェクトの矩形警告が2件出たとします。今回欲しいのは、前後の行が同じかではなく、「どの種類が、どの部品で、何件増えたか」です。

- **総数の検査**：基準の3件を超えたら失敗。
- **内訳の検査**：部品＋警告コードを一組の「署名」にして、どれか一組でも増えたら失敗。減少は改善候補として別に出す。
- **描画の契約の検査**：この場面で必要な描画要求があったかを見る。ログ比較とは独立させる。

`Aが1件・Bが2件` が `Aが2件・Bが1件` になっても、総数は3件、Setの中身はどちらも `{A, B}`。違いを拾うには、種類ごとの回数まで残します。順序やフレーム番号はこの例の判定には使いませんが、原因を調べるための生ログは捨てません。現実のテストではシナリオや対象OSで基準を分け、時刻・絶対パス・オブジェクトIDなどを、必要もないのに署名の一部にしない設計が扱いやすいです。逆に、部品を区別できる手掛かりがない場合は、区別できているふりをせずまず観測側を直します。

## 7ケースだけ比較した

| 入れた変化 | 警告数 | 総数だけ | 種類×部品の回数 | 描画要求 |
| --- | ---: | --- | --- | --- |
| 順序とフレームだけ違う | 3 | 通る | 通る | あり |
| 矩形警告が別種に交代 | 3 | 通る | 落ちる | あり |
| 矩形警告が別の部品へ移る | 3 | 通る | 落ちる | あり |
| 警告の種類は同じで回数だけ変化 | 3 | 通る | 落ちる | あり |
| 既知の警告を1件直す | 2 | 通る | 通る | あり |
| 描画要求を丸ごと飛ばす | 0 | 通る | 通る | なし |
| 描画要求はあるが新規警告が出る | 4 | 落ちる | 落ちる | あり |

架空ログの比較コードを実行して得た結果です。たとえば別種への交代なら、出力は `effects / invalid_rect: -1` と `effects / unknown_blend: +1`。消えたほうも出すので、調査の起点になります。「警告が移った」「回数だけ変わった」ところまで分けたのは、警告コードだけ・Setだけの実装だと、また見逃すからです。

その一方で、**両方のログ検査が通る0件の行**がこの例でいちばん大事です。警告を直した0件なのか、描画の入口ごと消した0件なのかは、ログだけでは分かりません。なおコード中の描画要求は意図して与えた真偽値です。レンダリング、色、描画順を検証した結果ではありません。

## 再現コード

外部ライブラリは不要です。下を `warning-diff.js` に保存し、`node warning-diff.js`。7ケースの判定が期待と違えば例外になります。

```js
const warn = (component, code, frame = 1) => ({ component, code, frame });
const a = warn("board", "texture_missing");
const b = warn("effects", "invalid_rect");
const c = warn("effects", "unknown_blend");
const hud = warn("hud", "invalid_rect");
const before = [a, b, b];

function counts(events) {
  const map = new Map();
  for (const { component, code } of events) {
    const key = JSON.stringify([component, code]);
    map.set(key, (map.get(key) ?? 0) + 1);
  }
  return map;
}

function changes(baseline, current) {
  const old = counts(baseline), now = counts(current);
  return [...new Set([...old.keys(), ...now.keys()])].sort()
    .map(key => ({
      signature: JSON.parse(key),
      delta: (now.get(key) ?? 0) - (old.get(key) ?? 0)
    }))
    .filter(({ delta }) => delta !== 0);
}

const cases = [
  ["順序とフレームだけ違う", [b, a, warn("effects", "invalid_rect", 9)], true],
  ["別の警告に入れ替わる", [a, b, c], true],
  ["同じ警告が別の部品へ", [a, b, hud], true],
  ["種類は同じで回数だけ変わる", [a, a, b], true],
  ["既知の警告を1件修正", [a, b], true],
  ["描画要求を丸ごと飛ばす", [], false],
  ["描画しているが新規警告が出る", [a, b, b, c], true]
];

const result = cases.map(([name, events, sawDrawRequest]) => {
  const diff = changes(before, events);
  return {
    name, count: events.length,
    totalGate: events.length <= before.length,
    signatureGate: diff.every(({ delta }) => delta < 0),
    requestGate: sawDrawRequest,
    diff
  };
});

const actual = result.map(r => [r.totalGate, r.signatureGate, r.requestGate]);
const expected = [
  [true, true, true], [true, false, true], [true, false, true],
  [true, false, true], [true, true, true], [true, true, false],
  [false, false, true]
];
if (JSON.stringify(actual) !== JSON.stringify(expected)) {
  throw new Error(JSON.stringify(result));
}
console.log(JSON.stringify(result, null, 2));
```

## ゲームのテストに持ち帰るなら

**まず1画面だけ**に入れます。たとえば、盤面の「選択枠を表示する」場面を決め、表示する場合としない場合を用意します。

1. **天井を残し、正体を足す。** 件数は全体の荒れ具合として残し、テスト名・プラットフォームごとに、既知の警告の種類と上限を小さな表にする。新規や増加は失敗にし、生ログと差分を添える。直せた既知の警告は、次にまた増えても許されないよう同じ変更で基準を下げる。減少を自動承認して画面の確認まで省略しない。
2. **呼ばれるべきものを別の観測で見る。** 枠が必要なら描画の入口を記録し、座標・種類・回数を期待値と比較する。枠が不要なら要求なしが正解。「どの枠を出すべきか」までモックに決めさせると製品の判定を試せないので、分岐は本物を通し、描画へ渡す最後の命令だけを記録する。
3. **最後の1枚は本当に描かせる。** CIのもう一つの短いテストか、実機で対象シーンを開き、枠が見えることを確かめる。画像比較にするなら固定カメラ、解像度、フォント、描画設定、フレームを揃える。全画面を毎回比較しなくても、「この小領域に枠が出る」「立体マップの床に隠れない」と確認点を絞れる。描画命令があっても、画面外にはみ出したり、透明だったり、別の要素に隠れたりすることはある。
4. **見逃しを一度わざと作る。** 古い警告1件の代わりに別の1件を出す。描画要求を抜く。前者はログの内訳、後者は描画の契約で落ちてほしい。同じテストが全部拾う必要はない。拾う担当を分けておくと、どこが弱いか分かる。

ここでの上限は、すでに出ている警告を増やさないためのものです。逆に「無効な入力を渡すと、指定の場所で警告が出る」ことがテストの目的なら、警告が消えても失敗です。[Clangの `-verify`](https://clang.llvm.org/docs/InternalsManual.html#verifying-diagnostics) は、期待した診断が出ない・場所が違う・余計な診断が出る、のいずれも検出します。[RustコンパイラのUIテスト](https://rustc-dev-guide.rust-lang.org/tests/ui.html#normalization) も、パスの環境差などを除いて出力を比較する一方、診断が指したテストの行・列は残します。どこまで一致させるかは、何を保証したいかで決めます。

署名を導入しても、計測区間外、別プロセス、拾えていないログ、壊れたパーサーは見えません。入力に既知の警告を1件混ぜて拾えるか試すと、観測系自体も確認できます。警告文しか得られない場合は、意味のある範囲だけ正規化し、未知の文言を一律に捨てず「分類不明」として残すのが安全です。

## 参考資料と、借りた考え方

- [Godot Engine: CanvasItem](https://docs.godotengine.org/en/stable/classes/class_canvasitem.html) と [Custom drawing in 2D](https://docs.godotengine.org/en/stable/tutorials/2d/custom_drawing_in_2d.html)：描画命令を呼べる文脈と再描画の仕組み。このサンプルはエンジン警告の収集方法を再現したものではありません。
- [OpenTelemetry: Logs Data Model](https://opentelemetry.io/docs/specs/otel/logs/data-model/)：イベントの種類、属性、本文、時刻の区別。種類と部品を署名にし、全文と時刻を調査用に分ける発想の参考です。専用の収集基盤を入れる必要はありません。
- [Prometheus: Instrumentation](https://prometheus.io/docs/practices/instrumentation/)：失敗の計数とラベルの種類数への注意。この例はローカルの回帰検査ですが、発生ごとに違うIDをラベルにしない考え方は共通です。
- [Google SRE: Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/)：内部ログを見る監視と、外から結果を見る監視の違い。ゲームでは、ログと最終フレームを別々に確かめるのに似ています。
- [Playwright: Visual comparisons](https://playwright.dev/docs/test-snapshots)：ブラウザの画像比較の公式文書。環境差に配慮する実例で、Godotの自動撮影手順ではありません。
- [Petrović & Ivanković, State of Mutation Testing at Google (ICSE-SEIP 2018)](https://research.google/pubs/state-of-mutation-testing-at-google/)／[Practical Mutation Testing at Scale (IEEE TSE)](https://research.google/pubs/practical-mutation-testing-at-scale-a-view-from-google/)：意図的な変更でテストの検出力を調べる実践と研究。この7ケースは手書きの欠陥例で、研究の実装や規模を再現したものではありません。

明日自分のゲームで試すなら、よく触る1画面を選び、**「警告の入れ替え」と「描画そのものの削除」を1回ずつ**。2つを別の手掛かりで落とせたら、同じ緑でも意味がはっきりします。