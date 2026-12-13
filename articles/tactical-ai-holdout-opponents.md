---
title: "戦術AIは初対面にも勝てる？ 相手の配分だけで首位が最下位になる"
emoji: "♟️"
type: "tech"
topics: ["ゲーム開発", "ai", "javascript"]
published: false
---

戦術AIの候補をたくさん試して1位を選ぶ。別の相手に当ててもやっぱり1位。それでも「普段どんな相手と当たりやすいか」が変わるだけで、採用すべき作戦はひっくり返ります。この記事では、相手の顔ぶれ（ID）の違いとタイプ配分の違いを切り分け、さらに同じ戦績を重み付けし直すだけで順位がどう変わるかを確かめてみます。

## 7つの作戦を、3つの相手セットで測る

相手を速攻・守備・側面の3タイプに分け、作戦は速攻対策の `CounterRush`、守備対策の `CounterGuard` を含む計7つを用意します。ここでの勝敗は、作戦ごとのタイプ別しきい値と、相手ID・陣営から決まる疑似乱数で出す簡易モデルです（実際のゲームエンジンや学習済みモデルによる勝率ではありません）。

| セット | 速攻 : 守備 : 側面 | 役割 |
| --- | --- | --- |
| 探索 | 16 : 4 : 4 | 候補から1位を選ぶ |
| 初対面・同配分 | 16 : 4 : 4 | 初対面の相手で、同じ配分のまま測る |
| 初対面・均等 | 8 : 8 : 8 | タイプの偏りがない条件で見る |

各セットは24パターンで、IDの重複はありません。両陣営（陣営0と陣営1）を試すので1作戦あたり48戦、7作戦×3セットで計1,008戦の判定になります。同じセット内では、同じ相手と陣営に対する疑似乱数を作戦間で共有しました。比べたいのは作戦の良し悪しなので、作戦を変えるたびにサイコロまで振り直さない設計です。

## 相手を全員替えても、同じ配分なら首位

| 作戦 | 探索 | 初対面・同配分 | 初対面・均等 |
| --- | ---: | ---: | ---: |
| CounterRush | 31 / 48（1位） | 36 / 48（1位） | 20 / 48（7位） |
| CounterGuard | 19 / 48（7位） | 21 / 48（7位） | 28 / 48（1位） |

速攻対策は、速攻が多いセットなら相手を全員入れ替えても首位のままでした。ところが、均等セットになった途端に最下位へ沈みます。ただ、この時点では「配分」と「相手ID」の両方が変わっているため、配分のせいだと言い切るにはもう一段階必要です。

## 同じ48戦のまま、集計だけ変える

そこで「初対面・均等」セットの戦績を固定し、各タイプの勝率にかける重みだけを変えてみます。16:4:4と同じ比率の4:1:1で平均した場合と、1:1:1で平均した場合の比較です。

| 作戦 | 速攻 | 守備 | 側面 | 4:1:1 | 1:1:1 |
| --- | ---: | ---: | ---: | ---: | ---: |
| CounterRush | 12 / 16 | 2 / 16 | 6 / 16 | 58.3%（1位） | 41.7%（7位） |
| CounterGuard | 6 / 16 | 15 / 16 | 7 / 16 | 47.9%（4位） | 58.3%（1位） |

追加の対戦はゼロです。速攻対策が守備に苦戦した記録もそのまま。変えたのは、集計表で「速攻によく当たる環境」をどれだけ重く見るかだけです。コードもルールも1行も触っていないのに、重みをいじっただけで勝率表の王冠はあっさり移動します。

もっとも、均等配分の勝者がそのまま実環境で強いわけではありません。何を重く見るかは利用目的しだいです。また、均等セットの結果を見てから守備対策を選び直すと、いわゆる「答えを見てから本命を書き換える」状態になってしまい、そのセットは次回の独立した検証に使えなくなります。

## 自分のゲームで再現する手順

1. 探索用と検証用の相手を分けます。派生編成が似通っている場合は、ID単位だけでなく元の編成やプレイヤーごと分けると安心です。
2. 探索で選んだ作戦を固定してから、同配分の初対面セットと、用途に合わせた別配分で確認します。陣営を入れ替えるときに、配置やルールまで同時に変えないように気をつけます。
3. 総合勝率とあわせてタイプ別の分子・分母も出します。実ゲームで引き分け・時間切れ・異常終了が起きるなら別集計にし、総合勝率での扱いを先に決めておきます。
4. 配分はデータや目的から事前に決めます。後から変えるなら「こういう相手が増えたらどうなるか」を見る感度分析として扱い、一度も戦っていないタイプを重み付けだけで補おうとはしません。

最初の一歩としては、いま使っている対戦表に「相手タイプ」の列を1つ足すだけで十分です。次に相手を入れ替えたとき、「初対面に弱いのか」「相手タイプの配分が違ったのか」を混同せずに済みます。

## 再現コード

次を `opponents.js` に保存し、`node opponents.js` を実行します。疑似乱数は相手IDと陣営から決まるので、再実行しても数字は変わりません。

```js
// Disjoint opponent IDs per panel; synthetic scoring model, not a game engine.
const profiles=["rush","guard","flank"];
const policies=Object.entries({
  Rush:[74,35,56], Guard:[45,73,44], Flank:[47,46,75], Flex:[62,60,61],
  CounterRush:[91,23,36], CounterGuard:[35,90,39], CounterFlank:[40,27,89],
});
function make(start,mix){
  return mix.flatMap((n,p)=>Array.from({length:n},()=>p))
    .map((p,i)=>({id:start+i,p}));
}
const train=make(1,[16,4,4]);      // skewed matchmaking snapshot
const same=make(101,[16,4,4]);     // distinct opponents, same mix
const balanced=make(201,[8,8,8]);  // distinct opponents, different mix
function roll(id,side){
  let x=Math.imul(id*2+side+1,0x9e3779b1);
  x=Math.imul(x^(x>>>16),0x85ebca6b);
  return ((x^(x>>>13))>>>0)%100;
}
function evaluate(panel){
  return policies.map(([name,row])=>[name,panel.reduce((wins,o)=>wins+
    [0,1].filter(side=>roll(o.id,side)<row[o.p]+(side===0?5:-5)).length,0)])
    .sort((a,b)=>b[1]-a[1] || (a[0]<b[0]?-1:1));
}
console.log([train,same,balanced].map(evaluate));
console.log([train,same,balanced].map(xs=>profiles.map((_,p)=>xs.filter(o=>o.p===p).length)));
const mixWeights=[[4,1,1],[1,1,1]];
const byType=policies.map(([name,row])=>[name,profiles.map((_,p)=>balanced.filter(o=>o.p===p).reduce((n,o)=>n+[0,1].filter(s=>roll(o.id,s)<row[p]+(s===0?5:-5)).length,0))]);
for(const weights of mixWeights){
 console.log(byType.map(([name,ns])=>[name,ns,ns.reduce((s,n,i)=>s+n*weights[i],0)/(16*weights.reduce((a,b)=>a+b))]).sort((a,b)=>b[2]-a[2]));
}
```

## 参考資料

- [Cawley \& Talbot (2010): On Over-fitting in Model Selection and Subsequent Selection Bias in Performance Evaluation](https://www.jmlr.org/papers/v11/cawley10a.html)：候補の選択と最終評価を分ける背景。この記事は、過学習の大きさではなく相手配分による順位変動を示しています。
- [Wellman (2006): Methods for Empirical Game-Theoretic Analysis](https://cdn.aaai.org/AAAI/2006/AAAI06-248.pdf)：戦略同士の比較をシミュレーションで調べる背景。本記事では均衡を求めず、相手の分布を置いて集計します。
