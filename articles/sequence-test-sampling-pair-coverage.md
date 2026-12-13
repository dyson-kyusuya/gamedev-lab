---
title: "テストを32件に間引いたら、操作の組み合わせを半分見落とした"
emoji: "🧪"
type: "tech"
topics: ["テスト", "javascript", "ゲーム開発"]
published: false
---

テストを全部回そうとすると、CIが終わるまでにコーヒーを2杯飲み干してしまう。そんな状況で「32件だけ残す」と決めたら、どの32件を選ぶでしょうか。この記事では、同じ32件の枠で操作の並びをどれだけ拾えるかを比べたうえで、外してはいけないケースを決める方法を試します。

題材は架空のゲーム内ショップです。購入を取り消したはずなのに、財布だけがその事実を知らない。そんな欠陥を見つけられる条件を、実際のゲームから切り離して考えてみます。

## 512列から32列を選ぶ

購入を `B`、取消を `C`、設定変更を `R` とし、ほかに5種類の操作を足します。この例では購入と取消以外の操作は残高を変えません。8種類から重複を許して3手選ぶと、全部で512通りです。

ここで数えるのは、隣り合う順序付きペアです。たとえば `RBC` なら `RB` と `BC` の2つで、離れた `RC` は数えません。同じ操作の連続も含めると全64種類になります。この段階ではあくまで操作名の並びだけを数えており、キャンセルできる注文があるかといった実行時の状態は別に見ます。

1. 等間隔：辞書順の先頭から16列おきに採用します。
2. 層化：先頭の操作で8グループに分け、各グループの9、25、41、57番目を採用します。
3. 新規ペア優先：まだ踏んでいないペアが最も多い列を1本ずつ採用します（同点は辞書順）。

## 件数は同じ、観測した範囲は違う

最初に仕込む欠陥は「購入した直後の取消だけ返金しない」というものです。検証では各操作のたびに残高と注文の有無を比べます。最終残高だけを見ていると、後続の操作で途中のズレが打ち消されて見えなくなる場合があるからです。

| 抽出 | 実行列 | 隣接ペア | 欠陥を拾った列 |
| --- | ---: | ---: | ---: |
| 等間隔 | 32 | 32 / 64 | 0 |
| 層化 | 32 | 36 / 64 | 1 |
| 新規ペア優先 | 32 | 64 / 64 | 1 |

等間隔は実装が簡単ですが、辞書順に並んだデータに対して飛ばす周期がきれいに噛み合ってしまいます。「とりあえず16件おきに間引けば偏らないはず」という根拠のない安心感が、見事に裏切られるパターンです。開始位置を16通りずらして試しても、拾えたペアは32〜36種類、欠陥を拾えた開始位置は8通りにとどまりました。等間隔が必ず見落とすわけではありませんが、テスト件数だけを見ていても「何を飛ばしたか」までは分からないことが見えてきます。

1列に含まれる隣接ペアは最大2つなので、64種類を埋めるには最低でも32列必要です。今回は貪欲法でちょうど収まりましたが、操作が無効になる条件や必須ケースが絡む実プロジェクトでは、同じ件数で全ペアを踏み切れるとは限りません。

## ペアを全部埋めても、3手の欠陥は残る

次に「設定変更→購入→取消」の3手が揃ったときだけ返金しない欠陥を仕込みます。正常なら残高は10、欠陥版では6になります。全512列をなめてみると該当するのは `RBC` だけで、32列に絞った3方式はいずれもこの列を選びませんでした。

`RB` と `BC` を別々のテストで踏んでいても、設定変更が残った状態で取消まで通ったことにはなりません。ペア網羅が100%になった緑のチェックマークを見て安心してテストを閉じると、財布はまだ4コイン少ないままです。

## 自分のテストに持ち帰るなら

1. セーブや残高など、壊れたら困る操作から検証対象を決めます。入力名だけでなく、成功した遷移とその前後の状態も記録しておきます。
2. 過去の障害や、特定の履歴が欠かせない列を必須枠に入れます。残りの枠に対して、まだ踏んでいない遷移を多く拾えるケースを選びます。
3. 同じ実行時間の中で、網羅できた操作・状態の広さと、意図的に仕込んだ欠陥の検出数を別々に比べます。1列ごとの実行時間が揃わないなら、件数だけでコストを比べないようにします。

再現例のように、隣接ペアは「残りのテスト枠をどこに使うか」を決める物差しとして便利です。ペア網羅率だけで本番テストの合否を決めきる必要はありません。

## 再現コード

次を1つの `sampling.js` に保存し、`node sampling.js` を実行します。依存ライブラリや乱数は使いません。

```js
const ops = [..."BCEFHRSU"]; // B: buy, C: cancel; other commands have no effect on this cart
const pool = ops.flatMap(a=>ops.flatMap(b=>ops.map(c=>a+b+c)));
const budget = 32;
const pairs = s => new Set([s.slice(0,2),s.slice(1)]);
const measure = xs => new Set(xs.flatMap(s=>[...pairs(s)])).size;
const stride = pool.filter((_,i)=>i%16===0);
const layered = ops.flatMap(op=>pool.filter(s=>s[0]===op).filter((_,i)=>i%16===8));
const allPairs = measure(pool);
const greedy = [], seen = new Set(), left = [...pool];
while(greedy.length<budget){
  const gain = s=>[...pairs(s)].filter(p=>!seen.has(p)).length;
  const best = left.reduce((a,b)=>gain(b)>gain(a)?b:a);
  left.splice(left.indexOf(best),1); greedy.push(best);
  for(const p of pairs(best))seen.add(p);
}
function play(seq, mutant){
  let coins=10, order=false, prev="";
  return [...seq].map(op=>{
    if(op==="B"&&!order){coins-=4;order=true;}
    if(op==="C"&&order){if(!mutant||prev!=="B")coins+=4;order=false;}
    prev=op;
    return coins+"/"+order;
  }).join(",");
}
const result = [stride,layered,greedy].map(xs=>({n:xs.length,cover:measure(xs),hits:xs.filter(s=>play(s,true)!==play(s,false)).length,first:xs.find(s=>play(s,true)!==play(s,false))??null}));
console.log(allPairs,result);
console.log([...Array(16).keys()].map(offset=>{const xs=pool.filter((_,i)=>i%16===offset);return [measure(xs),xs.some(s=>play(s,true)!==play(s,false))]}));
console.log("RBC selected", [stride,layered,greedy].map(xs=>xs.includes("RBC")));
const runTriple = s => [...s].reduce(([coins,active],op,i)=>{
  if(op==="B"&&!active)return [coins-4,true];
  if(op==="C"&&active)return [coins+(s.slice(0,i).endsWith("RB")?0:4),false];
  return [coins,active];
}, [10,false]);
const tripleHits=pool.filter(s=>runTriple(s).join("/")!==play(s,false).split(",").at(-1));
console.log(tripleHits,[stride,layered,greedy].map(s=>s.some(x=>tripleHits.includes(x))));
const detect=k=>1-Array.from({length:32},(_,j)=>(512-k-j)/(512-j)).reduce((a,b)=>a*b,1);
console.log(detect(16),8*detect(15)+56*detect(16));
```

最終行の数値は、32列を重複なしでランダムに選んだ場合（一様な非復元抽出）の理論値で、「最初の欠陥を1回以上拾う確率（約65%）」と「網羅ペア数の期待値（約41.38種類）」です。ランダム抽出の実測値や下限を保証するものではありません。

## 参考資料

- [Raunak, Kuhn \& Kacker: Ensuring Reliability through Combinatorial Sequence Coverage](https://www.nist.gov/publications/ensuring-reliability-through-combinatorial-sequence-coverage)：隣り合うイベントの組み合わせを測る背景。
- [Kuhnほか: Combinatorial Methods for Event Sequence Testing](https://www.nist.gov/publications/combinatorial-methods-event-sequence-testing)：順序付きイベント列を対象とする関連研究。この記事の指標はさらに隣接に限定しています。
- [Jia \& Harman: An Analysis and Survey of the Development of Mutation Testing](https://ieeexplore.ieee.org/document/5487526)：意図した変更がテストで検出されるかを見る考え方。今回の2欠陥から一般的な検出率は推定できません。
