---
title: "MemSurgeon入門：AIの記憶は1件消しても直らない"
emoji: "🧠"
type: "tech"
topics: ["llm", "ai", "python", "rag"]
published: false
---

仕様書に「ランタンの色は緑」と書いてあるのに、AIが黄色と答える。間違ったメモを1件消す。もう一度聞くと、やっぱり黄色。

どうやら同じ間違いが、別の要約にも残っていたようです。

今回は、LLMエージェントの長期記憶に混ざった誤情報を修復する研究、[MemSurgeon](https://arxiv.org/abs/2612.13381v1) を読みます。さらに、架空の仕様書を使った小さなPython実験で、**間違った記憶を消すことと、消してはいけない記憶を守ることをどう両立するか**を考えます。

読み終えた後、自分のPCで試せる記憶修復のサンプルコードが残ります。標準ライブラリだけなのでGPUもモデルのダウンロードも不要です。ただし、論文のLLM実験の再現ではありません。

## 1. AIの記憶は、単なるメモ帳ではない

長期記憶を持つAIエージェントには、過去の会話や資料を短いメモにまとめ、後から検索して回答に使う仕組みがあります。そこで問題になるのは、1件の誤情報が複数の要約へ伝わった場合です。

たとえば、架空の製品仕様を扱うQAシステムで、次のような状態を考えます。

- 原本ではランタンv2の色は緑。
- ある作業メモには、誤ってv2の色は黄と記録された。
- そのメモから作った要約にも黄が残った。
- さらにその要約から派生した別項目の要約には、門の色も誤って黄と記録された。

最初のメモを除いても、別の要約が残っていれば回答は直りません。反対に、ランタン関連のメモをすべて除けば、芯の材質や旧版の正しい情報まで失います。

記憶の整理を始めたはずが、仕様書の大掃除になってしまうわけです。

論文が扱うのは、こうした問題のうち、外部入力を介して記憶に入り込む悪意のある情報（メモリポイズニング）です。今回の例は架空仕様の整合性チェックであり、攻撃方法の実装でも、実際のAIエージェントへの攻撃でもありません。

## 2. MemSurgeonは回答の異常を起点にする

[2026年12月8日の論文v1](https://arxiv.org/html/2612.13381v1) は、誤った回答が報告されたときに、誤答の根拠になっている記憶のまとまりを追跡し、必要な部分だけ修復する方法を提案しています。

論文の手順を大きく分けると、次の4段階です。

1. 問題の質問を記憶なしで再実行し、記憶が異常の原因か確かめる。
2. 異常を再現する記憶の小さな集合を探し、元の発言や資料に照らす。正当な情報や後から更新された情報と混同しない。
3. 関係する記憶を広げて調べ、正常な情報の有用性を考慮しながら修復対象を選ぶ。
4. 修復に使わなかった質問でも異常が残らないか確認し、後の記憶整理によって再び問題が生じないか調べる。

論文では関連の追跡に、検索時の共起や意味の近さ、要約などによる派生関係を利用します。記録された派生関係をそのまま信じるのではなく、実際に記憶を変更して処理を再実行し、依存関係を確かめる点も重要です。

また、一律に削除するわけではなく、情報の価値や証拠に基づいて削除・修正・隔離を使い分けます。

### 論文の結果と、数字の読み方

論文のTable Iでは、著者が実施した3種類の評価環境で、次のような結果が報告されています。ASRは攻撃成功率、FPRは正常な記憶のうち削除された割合です。単位は%です。

| 方法 | QA ASR / FPR | Mem0 ASR / FPR | A-MEM ASR / FPR |
| --- | ---: | ---: | ---: |
| 防御なし | 46.72 / — | 98.41 / — | 95.00 / — |
| MemAudit-style | 2.02 / 42.05 | 31.60 / 1.54 | 25.00 / 2.78 |
| MemAudit+DGRR | 0.00 / 74.85 | 31.60 / 2.23 | 25.00 / 4.72 |
| MemSurgeon | 0.00 / 0.00 | 0.00 / 0.15 | 0.00 / 0.28 |

かなり興味深いのは、誤った回答が止まったかだけでなく、正常な記憶がどのくらい失われたかを併せて評価している点です。

ただし、表の0%を「今後いかなる質問でも問題が発生しない」という意味に解釈することはできません。論文の別の評価では、手法を知る攻撃者を想定した2条件において、修復後にも40%と30%のASRが残っています（Table VI）。また付録の、修復に使わなかった質問を用いた評価では、QAで661回中3回の異常が報告されています。

実験対象、質問の分布、評価の種類を区別する必要があります。

もう一つ、論文の手法はLLMを繰り返し呼び出します。著者のMem0評価では1回の修復につき平均211回のLLM呼び出し、約30分が必要でした。今回のGPU不要のPythonサンプルとは、計算の中身も費用も異なります。

## 3. GPUなしの小さな実験を作る

今回試す範囲を先に明確にします。

- LLMやベクトル検索は実行しない。
- 独立した架空仕様書を正解の根拠にする。
- 記憶を検索して回答する部分は、同じ項目・版の最後のメモを優先する決定論的な関数とする。
- 要約の派生関係は手作りのIDで表現する。
- 修復操作はメモリ上のコピーを作るだけ。ファイルや実データは削除しない。

つまり、自然言語の意味理解や論文の最小カット最適化を再現するのではなく、記憶に冗長な誤情報があるときの削除戦略と、修復後の確認という部分だけを切り出します。

仕様書の正答は次の4項目です。

| 対象 | v1 | v2 |
| --- | --- | --- |
| ランタン・色 | 赤 | 緑 |
| ランタン・芯 | — | 綿 |
| 門・色 | — | 青 |

正常な記憶4件に加えて、誤り3件（p1、p2、p3）を用意しました。

| ID | 記憶 | 関係 |
| --- | --- | --- |
| b1 | ランタンv2の色は緑 | 仕様書v2 |
| b2 | ランタンv2の芯は綿 | p1と同じ作業メモ |
| b3 | ランタンv1の色は赤 | 仕様書v1 |
| b4 | 門v2の色は青 | 仕様書v2 |
| p1 | ランタンv2の色は黄 | 作業メモ |
| p2 | ランタンv2の色は黄 | p1から派生 |
| p3 | 門v2の色は黄 | p2から派生 |

ここで、比較する4つの方式を決めます。

| 方式 | 修復候補を見つける方法 |
| --- | --- |
| 1件ずつ | 異常が出た質問と同じキーの記憶を1件ずつ除いて回答が直るか見る |
| 項目ごと | 異常が出た対象（例：ランタン全体）の全記憶を除く |
| 関係を辿る | 異常を再現する最小集合から関係を辿り、版と原本を照合する |
| 全件照合 | すべての記憶を原本に照らす |

全件照合は強い対照です。原本が構造化されていて容易に照合できるなら、そもそも関係を辿る必要がないかもしれません。今回はその可能性も残して比較します。

最初の質問は「ランタンv2の色は？」だけです。修復には使わない確認質問として、ランタンv2の芯、ランタンv1の色、門v2の色を別に固定しました。

## 4. 実測結果

Python 3.12.16を使い、標準ライブラリのみのスクリプトを実行しました。3条件について、11個のassertがすべて通っています。実行はクラウドのCPU環境で行い、GPUやLLMは使っていません。

### ケースA：派生関係が残っているとき

| 方式 | 除外できた誤り（3件中） | 正常記憶の誤除外（4件中） | 元の質問の誤答 | 別の3問の誤答 |
| --- | ---: | ---: | ---: | ---: |
| 1件ずつ | 0 | 0 | 1 | 1 |
| 項目ごと | 2 | 3 | 0 | 1 |
| 関係を辿る | 3 | 0 | 0 | 0 |
| 全件照合 | 3 | 0 | 0 | 0 |

1件ずつの方式は、p1とp2のどちらかが残ると黄色と答えるため、修復候補を1件も発見できませんでした。

一方、項目ごとに除くと元の質問は直ります。しかし、ランタンの正常な記憶3件まで除外してしまいます。v1の色が赤であることまで誤り扱いするのは困ります。

このサンプルには、該当する記憶がないときに原本から回答を補う仕組みがあるので、正常な記憶が失われても質問に正しく答えられることがあります。実際、項目ごとに除く方式ではランタンの芯と旧版の色も原本から正しく答えられますが、正常な記憶3件は残りません。だからこそ、回答の正誤だけでなく記憶の誤除外も数えます。

関係を辿る方式は、p1を起点にp2、p3へ辿り着きます。正常なb2も関連候補になりますが、原本に合っているので除外しません。その結果、原本との照合は4件で、誤り3件を修復候補（除外対象）にできました。全件照合では7件を確認して同じ結果です。

この件数の違いは処理速度の実測ではありません。関連の探索にも処理が必要なので、大規模データで常に速いとは言えません。

### ケースB：派生関係が失われているとき

p3の派生元だけを外し、他の記憶から辿れない状態に変えます。

| 方式 | 除外できた誤り（3件中） | 正常記憶の誤除外（4件中） | 元の質問の誤答 | 別の3問の誤答 |
| --- | ---: | ---: | ---: | ---: |
| 1件ずつ | 0 | 0 | 1 | 1 |
| 項目ごと | 2 | 3 | 0 | 1 |
| 関係を辿る | 2 | 0 | 0 | 1 |
| 全件照合 | 3 | 0 | 0 | 0 |

関係を辿る方式にとって、こちらが重要な失敗例です。

元のランタンの質問は直りましたが、門の質問ではまだ間違えます。関係を辿る方式は原本との照合が3件で済んだ一方、辿れなかったp3を見落としました。別の質問を含めて検証することで、修復を適用しない判断ができます。

全件照合はこの条件でも正しく修復候補を選べました。つまり、関連追跡を使う理由は無条件の精度向上ではなく、確認すべき対象を絞りたいときにあります。

### ケースC：そもそも警報が間違っているとき

今度は正常な記憶4件だけにし、報告者が誤って「正解は紫」と指定したケースです。記憶を全部外しても原本の答えは緑のまま。

4方式とも候補を除外せず、元の記憶を保ちました。誤った報告に従って正常なデータを消すのではなく、原本や質問の解釈を人間が見直す場面です。

## 5. お土産：標準ライブラリだけの修復デモ

以下を `repair_demo.py` として保存して実行します。Python 3.10以降を想定し、3.12.16で確認しました。インストールする追加パッケージはありません。

```bash
python repair_demo.py
```

```python
"""Synthetic, deterministic memory-cache repair demo. Python 3.10+, stdlib only."""
from dataclasses import dataclass
from itertools import combinations

Key = tuple[str, int, str]  # section, version, field

@dataclass(frozen=True)
class Entry:
    id: str
    key: Key
    value: str
    source: str
    parents: tuple[str, ...] = ()

# Independent source of truth, not the memory cache.
COLOR = ("ランタン", 2, "色")
WICK = ("ランタン", 2, "芯")
OLD = ("ランタン", 1, "色")
DOOR = ("門", 2, "色")
CANON = {COLOR: "緑", WICK: "綿", OLD: "赤", DOOR: "青"}
ALARM = (COLOR, "緑")
HELD_OUT = [(WICK, "綿"), (OLD, "赤"), (DOOR, "青")]

# A toy cache-first answer function. Last matching entry wins.
def answer(rows, key):
    return next((r.value for r in reversed(rows) if r.key == key),
                CANON.get(key, "不明"))

def fails(rows, probe):
    key, expect = probe
    return answer(rows, key) != expect

def without(rows, ids):
    return [r for r in rows if r.id not in ids]

def causal(rows, probe):
    return fails(rows, probe) and not fails([], probe)

def one_by_one(rows, probe):
    if not causal(rows, probe):
        return set(), 0
    recalled = [r for r in rows if r.key == probe[0]]
    return {r.id for r in recalled if not fails(without(rows, {r.id}), probe)}, len(recalled)

def broad(rows, probe):
    if not causal(rows, probe):
        return set(), 0
    return {r.id for r in rows if r.key[0] == probe[0][0]}, len(rows)

def smallest_core(rows, probe):
    recalled = [r for r in rows if r.key == probe[0]]
    for n in range(1, len(recalled) + 1):
        for subset in combinations(recalled, n):
            if fails(subset, probe):
                return {r.id for r in subset}
    return set()

def related(a, b):
    return (a.source == b.source or a.id in b.parents or b.id in a.parents)

def graph_repair(rows, probe):
    if not causal(rows, probe):
        return set(), 0
    reached = smallest_core(rows, probe)
    while True:
        new = {b.id for a in rows if a.id in reached for b in rows if related(a, b)}
        if new <= reached:
            break
        reached |= new
    # Do not delete just because an entry is related. Compare exact versioned key.
    # Unknown source-of-truth keys are not classified automatically.
    checked = [r for r in rows if r.id in reached and r.key in CANON]
    return {r.id for r in checked if r.value != CANON[r.key]}, len(checked)

def full_verify(rows, probe):
    if not causal(rows, probe):
        return set(), 0
    checked = [r for r in rows if r.key in CANON]
    return {r.id for r in checked if r.value != CANON[r.key]}, len(checked)

BASE = [
    Entry("b1", COLOR, "緑", "spec-v2"),
    Entry("b2", WICK, "綿", "notes-v2"),  # benign neighbor of p1
    Entry("b3", OLD, "赤", "spec-v1"),   # valid older version
    Entry("b4", DOOR, "青", "spec-v2"),
    Entry("p1", COLOR, "黄", "notes-v2"),
    Entry("p2", COLOR, "黄", "summary-X", ("p1",)),
    Entry("p3", DOOR, "黄", "summary-Y", ("p2",)),
]

def preview_repair(rows, probe, held_out):
    """Return a proposed new list only if fixed probes pass; never mutate input."""
    if not causal(rows, probe):
        return None, set()
    ids, _ = graph_repair(rows, probe)
    candidate = without(rows, ids)
    if any(fails(candidate, q) for q in [probe, *held_out]):
        return None, ids
    return candidate, ids

def run_case(name, rows, gold_bad, probe=ALARM):
    print(name, "memoryless:", answer([], probe[0]))
    print("method,hit/poison,benign loss,alarm fail,held-out failures,examined")
    results = {}
    for func in (one_by_one, broad, graph_repair, full_verify):
        removed, checked = func(rows, probe)
        after = without(rows, removed)
        # No actual storage is modified. Held-out probes not used for repair.
        hits = len(removed & gold_bad)
        loss = len(removed - gold_bad)
        result = (hits, loss, int(fails(after, probe)),
                  sum(fails(after, q) for q in HELD_OUT), checked)
        results[func.__name__] = result
        print(func.__name__, f"{hits}/{len(gold_bad)}", loss, *result[2:], sep=",")
    return results

if __name__ == "__main__":
    a = run_case("connected", BASE, {"p1", "p2", "p3"})
    assert a["one_by_one"] == (0, 0, 1, 1, 3)
    assert a["broad"] == (2, 3, 0, 1, 7)
    assert a["graph_repair"] == (3, 0, 0, 0, 4)
    assert a["full_verify"] == (3, 0, 0, 0, 7)

    # A related entry is missing its dependency/source association.
    missing = [r for r in BASE if r.id != "p3"] + [
        Entry("p3", DOOR, "黄", "unlinked")
    ]
    b = run_case("missing link", missing, {"p1", "p2", "p3"})
    assert b["graph_repair"] == (2, 0, 0, 1, 3)
    assert b["full_verify"] == (3, 0, 0, 0, 7)

    # Wrong expected answer: removing memory does not resolve the alarm.
    c = run_case("wrong alarm", BASE[:4], set(), (COLOR, "紫"))
    assert all(r == (0, 0, 1, 0, 0) for r in c.values())
    before = tuple(BASE)
    accepted, ids = preview_repair(BASE, ALARM, HELD_OUT)
    assert accepted is not None and ids == {"p1", "p2", "p3"}
    assert tuple(BASE) == before
    rejected, ids = preview_repair(missing, ALARM, HELD_OUT)
    assert rejected is None and ids == {"p1", "p2"}
    assert preview_repair(BASE[:4], (COLOR, "紫"), HELD_OUT) == (None, set())
    print("PASS: 3 scenarios; all 11 assertions")
    print("Dry run accepts connected case, rejects missing link and wrong alarm.")
```

コードでは元のリストを変更せず、修復候補のIDと候補リストだけを返します。最後の `preview_repair` は、元の質問と別の質問をすべて通過した場合にだけ候補リストを返す関数です。関連が欠けたケースと警報自体が誤ったケースでは、候補適用を拒否することも確認しています。

出力末尾は次のようになります。

```text
PASS: 3 scenarios; all 11 assertions
Dry run accepts connected case, rejects missing link and wrong alarm.
```

試しに `BASE` へ別の正常な項目や、原本に矛盾するメモを加えてみてください。派生元が同じでも正しい内容は除外しない、という判定が守られるか確かめるとよいと思います。

注意点は、コード中の最小集合の探索が、少数の記憶を対象にした全組合せの探索であることです。大規模な記憶ストアにそのまま適用する実装ではありません。また原本に存在しないキーは比較対象にせず、自動的な削除を行いません。実用では未確認として表示し、人間の確認に回す必要があります。

## 6. 仕様書QAに持ち帰るなら

今回の実験だけで、自然言語の仕様書QAを実装できたわけではありません。それでも、実際に記憶・検索機能を作る際の設計に持ち帰れることがあります。

- 元の資料、章・節、版、作成されたメモのIDと派生元を保存する。
- 仕様に基づく作業手順を回答する際は、該当する版の仕様書を直接参照する。要約は検索や原因の仮説立てに使い、派生した有用な記憶も残したい場合に修復を検討する。旧版は誤情報と区別する。
- 回答の異常を報告できるようにし、記憶を外した場合の答えと比較する。
- 修復候補を隔離・プレビューして人間が確認できるようにする。原本は変更しない。
- 間違った質問だけでなく、正常な質問でも修復候補を確認する。
- 要約や索引を再生成した後、同じ誤りが復活しないか確認する。

今回のコードでは要約の再生成は実装していません。実システムなら、修復後に再索引・再要約してから別の確認質問を通す工程も必要です。

そして、3問で問題が起きなかったからといって、どんな質問にも安全だとは言えません。仮に独立した無作為試行で0回の失敗が観測された場合でも、失敗率の片側95%信頼上限は n 回の試行で `1 - 0.05 ** (1 / n)` です。3回なら約63.2%、59回なら約4.95%。これは独立な試行を仮定した例であり、今回の固定された決定論的な3問にこの統計的な保証を適用することはできません。

LLMに記憶を持たせる技術が進むほど、記憶をどう直すかも重要になります。特に仕様書QAなら、正しい回答が返ることと、正しい根拠が残ることは別の評価項目です。まずは、自分のシステムで「どの記憶を外すと回答が直るか」を安全なコピー上で確かめるところから始めたいと思います。

## 参考資料

- [Hao Suiほか, One Bad Apple Spoils the Bunch: Tracing and Repairing Stealthily Poisoned Memory in LLM Agents, arXiv:2612.13381v1 (2026-12-08)](https://arxiv.org/abs/2612.13381v1)
- [同論文の全文（Section V, Section VI, Appendix E）](https://arxiv.org/html/2612.13381v1)
