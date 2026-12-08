---
title: "40,500戦で違反ゼロ。それでもリプレイにバグがあった"
emoji: "🧪"
type: "tech"
topics: ["ゲーム開発", "godot", "python", "テスト", "デバッグ"]
published: false
---

40,500戦を回して、検査で見つかった違反は0件。ところがリプレイの確認項目にAP（行動ポイント）を加えると、戦闘開始時にズレが見つかった。戦闘側はルールで決めたAPから始まるのに、リプレイ側は0から始めていた。まだ誰も動いていないのに、もう話が合わない。

この2つの結果は矛盾しない。40,500戦を回した時点では、リプレイ側のAPを比べていなかったからだ。以下では、開発中の戦術RPG『Lord of Visions（LoV）』の事例から、何を比べるか、どうやって失敗した1戦に戻るかを紹介する。末尾のPythonサンプルでは、被弾ログを1件抜いて、検査が本当に止まるところまで試せる。

:::message
40,500戦は2026年12月8日の開発ログに基づく報告値。測定時点の10種類の検査と、その後の追加検査は分けて記す。Pythonサンプルは架空のゲームで、LoVのソースコードや戦闘データは使っていない。
:::

## 40,500戦の内訳

12月8日の開発ログに記録された測定対象は、物語戦と対戦の2種類のルールだ。

| 対象 | 戦闘数 | 何を変えたか |
| --- | ---: | --- |
| 物語・1戦目 | 18,000 | 物語の戦闘を順に選び、味方編成を生成 |
| 物語・持ち越しの2戦目 | 4,500 | 1戦目終了時の状態を引き継いで戦闘 |
| 対戦 | 18,000 | 盤面と両陣営の編成を生成 |
| 合計 | 40,500 | 当時の10種類の検査で違反0件 |

物語と対戦はそれぞれ測定時点のルールを使った。同じ開発ログには通常の全体試験7,087件の成功も記録されているが、これはファズの40,500戦とは別の試験だ。

なお、1つの入力を同じ条件でもう一度実行したり、ログなしで実行したりする検査がある。40,500は検査対象の戦闘の集計数であり、内部のシミュレーション実行回数そのものではない。

戦闘時間の上限である1,000 Tickまで進んで引き分けになった戦闘は82戦。40,500戦全体で割ると約0.20%だ。うち3戦を開発側で確認したところ、硬いユニット同士で削り切れなかったと報告されている。残り79戦について、個別調査の結果は確認できていない。

引き分けは、不具合とは限らない。仕様で決めた上限で正常終了する引き分けと、処理が戻らないハングは別物だ。前者はゲームバランスの調査対象にもなるが、後者は実行系の問題である。

## 勝ったかどうかではなく、壊れてはいけないものを調べる

戦術ゲームでは、編成を1つ変えただけでも勝敗が変わる。すべての組み合わせについて「こちらが勝つのが正解」と書いておくのは現実的ではない。

そこで使うのが不変条件（invariant）だ。どんな戦闘結果であっても、守られていなければならない条件を定義する。

たとえば、最大HPが100なら、戦闘中のHPは0〜100の範囲にある。味方が全滅しても構わないが、HPがマイナス100になってはいけない。生きている2体が同じマスに立てないゲームなら、その条件も調べる。

LoVでは、乱数で戦闘入力を作るファズテストと、こうした性質を検査する方法を組み合わせている。一般にプロパティベーステストに近い考え方だ。

測定時点の実装にあった10種類の検査は、次のとおり。

| 検査 | 守られてほしい性質 |
| --- | --- |
| `script_errors` | 実行時のスクリプトエラーが発生しない |
| `result_ok` | エラーを理由に戦闘が停止しない |
| `ends` | 戦闘が規定のTick上限内で終了する |
| `slow` | 測定時間が設定した閾値を超えない |
| `stops` | チェック地点でHPなどの範囲、生死、位置、占有マス、リプレイの状態が矛盾しない |
| `drift` | リプレイの積み上げとturnの記録がずれず、全イベントを適用できる |
| `input` | 戦闘が渡された入力辞書を書き換えない |
| `again` | 同じ入力で再実行したログの指紋と終了Tickが同じ |
| `no_log` | ログを取らなくても勝者・終了Tick・終了理由・ユニット結果が同じ |
| `key_order` | 辞書のキー順とユニットの配列順を逆にしてもログの指紋が同じ |

`stops` の中には複数の検査がある。測定時点では、HP、TP、奥義値、ゲージの範囲と、APが負にならないことなどを調べていた。リプレイとの比較項目にはHP・TP・生死・ゲージ・生存中の位置と向きがあった。APと奥義値のリプレイ照合、APの上限チェックは後から追加されたものだ。

`slow` はマシンや実行条件に依存する性能の見張りで、数学的な不変条件とは少し性質が違う。既定値は5,000 msだが、今回の測定で実際に指定した閾値や時間分布までは確認できていない。

「同じ入力なら同じ結果」だけでは、毎回同じように間違えるバグは見つからない。そこで、範囲や盤面の整合性も別に調べる。既存の仕様単位のテストをなくして、ファズだけで済ませるつもりもない。

## リプレイは、戦闘をもう一度回すこととは違う

戦闘エンジンが作ったログを再生する仕組みがあるなら、そこにも別の検査経路を作れる。

```text
                    ┌ 戦闘エンジン ── 実際の状態（HP、位置など）
同じ初期入力 ────┤          │                        │
                    │          └─ イベントログ          │ 比較
                    └ リプレイ状態 ← イベントを順に適用 ┘
```

LoVの道具は、戦闘を一定Tickまで進め、そこまでのイベントを `ReplayState` に適用する。そして戦闘側の状態と照合する。チェック間隔は既定で10 Tick、変更もできる。戦闘結果だけが同じでも、途中の状態が違えば不一致として検出できる。

たとえば、戦闘側ではHPが10から6に減ったのに、リプレイが被弾イベントを1件読み飛ばしてHP10のままだったとする。最終的な勝敗だけ比べていたら見逃す可能性がある。途中のHPを比較すれば、「戦闘側6、再生側10」という具体的な差が手に入る。

### 初期APは、ログを再生する前に決まる

冒頭のズレは、戦闘開始時の初期APがイベントログに出ないことに起因する。リプレイ側はログを適用する前に自分で初期状態を作る必要があるのに、その値を設定していなかった。

修正ではリプレイの初期化時にルールの `ap_start` を設定し、別の回帰テストで、戦闘側・再生側の初期APをルールデータの値と照合するようにした。

また、10 Tickごとの比較では、チェック地点の間だけで発生して消える異常を見逃す可能性がある。重要な処理についてはイベント単位や1 Tick単位の検査、Tick 0の初期状態検査も併用したい。

## seedを保存するだけでなく、戦闘番号も保存する

ファズテストでいちばん避けたい報告は、「さっきは壊れたんですけど、もう一度やったら直りました」だ。開発中は何度も聞きたくない台詞である。

乱数を使うときは、乱数列を再現できるseedを固定する。ただし、1つの乱数生成器で延々と編成を作る方式では、何万件目かの入力を取り出すために、その前の生成処理まで同じ順で繰り返す必要がある。

LoVでは、戦闘番号 `i` と生成の試行番号 `t` も使い、各入力を作る前に `hash([seed, i, t])` から乱数生成器を初期化している。入力検査を通らない候補は最大30回まで作り直す。これで、先行する戦闘を回さずに、目的の番号へ飛べる設計になる。

Godotをヘッドレスで実行する。仮に137番で問題が見つかったら、元のseedと同じ版を指定し、開始番号を137、戦闘数を1にする。末尾のPythonサンプルも同じ考え方で、`--from=137 --battles=1` で1戦だけを取り出せる。

出力には、問題の種類、seed、戦闘番号、モード、入力辞書などがJSON Lines（1行1 JSON）で記録される。持ち越しの2戦目で起きた問題は、元の戦闘番号から1戦目も再現する必要がある。

seedが同じでも、データの選択肢やその順番、乱数生成の実装を変えれば、以前とは異なる編成が生成されることがある。再現用にはseedと戦闘番号だけでなく、コードのコミット、ルールの版、エンジンの版、実行オプション、入力そのものを残しておきたい。入力を書き換える種類の不具合に備えて、元の入力は検査前のコピーを別に保存するとよい。

見つかった戦闘は、それ自体を固定の回帰テストにしておく。可能なら装備やユニットを1つずつ減らし、同じ異常が起きる最小の例にする。ファズは発見の道具、回帰テストは二度と同じ穴に落ちないための道具だ。

## 新しい装備を足したとき、ファズの道具も進化しているか

ゲームを作っていると、新しい技や装備が増える。それなのにテストの入力生成器だけが半年前のデータを使い続けていたら、何万戦回しても新機能に触れない。

LoVの生成器は、キャラクター、技の候補、装備、武器、反応、特性、石などをルールデータから選ぶ。生成対象として書いた固定のID一覧を維持するのではなく、ゲーム側のデータを候補に使う。物語戦は戦闘IDを順に巡回し、対戦では盤面の候補もデータから選ぶ。

さらに、戦闘入力のスキーマと、生成器が扱う項目を照合している。

| 分類 | 意味 |
| --- | --- |
| `UNIT_GEN_KEYS` / `TEAM_GEN_KEYS` | 生成器が扱うと宣言した項目 |
| `UNIT_SKIP` / `TEAM_SKIP` | 直接は生成しない項目とその理由 |
| `uncovered` | 入力スキーマにあるのに、どちらにも記載がない項目 |

たとえば、後から「天候」という入力項目を追加したのに、生成方法も除外理由も書いていなければ、`uncovered` に出せる。テスト対象が古くなったことを検出する仕組みだ。

ただし、今回の実装ではすべての項目や組み合わせを総当たりしたわけではない。コスト上限や必須ユニットの条件は外し、戦闘の核の検査に焦点を当てている。手書きのAI条件行（ガンビット）もこの道具の生成対象ではなく、自動生成された行を使う。別の試験と役割分担する設計だ。

また、生成対象の名前をリストに足すだけでは、その項目を実際に生成する処理を書き忘れても `uncovered` から消える可能性がある。そこで次に欲しいのは、項目名だけではなく、各英雄・装備・技・効果が実際に何回入力に現れ、何回発動したかという集計だ。

- 入力に含まれた回数と、戦闘で効果が発動した回数を分ける。
- 生成候補の拒否理由と、何度作り直しても生成できなかった戦闘数を集計する。
- 特に珍しい組み合わせは、乱数任せにせず固定ケースを用意する。

この3つは追加で取り組みたい検査・集計であり、40,500戦で網羅性が測定済みという意味ではない。`uncovered` の実測値や各効果の出現・発動回数の内訳も、参照できた報告には載っていない。

## 0件を信用するために、テストをわざと壊す

検査で0件だったとき、もう1つ気になることがある。本当に異常がないのか。それとも検査が異常を見つけられないのか。

PRの説明には、リプレイ側で被弾記録を7件に1件適用しない変更と、戦闘後に入力辞書へキーを追加する変更を故意に入れ、`stops`、`drift`、`input` などが異常を検出したと記されている。検査を検査するわけだ。

報告後の実装では、入力検査時の書き換えや生成断念の検出、リプレイ照合の項目追加、持ち越し状態の検査、ログ再実行時の比較強化なども行った。同期的な戦闘処理から戻らない場合に備え、別スレッドの監視も加えられた。

もう1つ、実行が最後まで終わったことと、検査に合格したことは違う。LoVの道具は、通常の不変条件違反を見つけても最後まで実行できれば終了コード0を返す設計だ。利用側でJSONLの最終行が要約かどうかに加え、問題数、実際の戦闘数、生成不能数、未対応項目を確かめる必要がある。CIで使うなら、終了コードだけを見て緑にしない。

## 最小の再現コード：一本道の戦闘をファズする

ここからは記事用の架空ゲームだ。一本道の左右に射手か番兵を置き、交互に行動する。射程内なら攻撃、射程外なら1マス接近する。盾は最大HPを2増やす。盤面幅は4〜6マス。戦闘ルールには乱数を使わず、初期入力の生成だけに使う。

| ロール | 最大HP（盾なし） | 射程 | ダメージ |
| --- | ---: | ---: | ---: |
| 射手（archer） | 4 | 2 | 2 |
| 番兵（guard） | 6 | 1 | 3 |

生存ユニットの位置とHPの範囲、ログを適用したリプレイ、再実行、ログの有無、入力順、入力の不変性を検査する。20手で打ち切り、勝者がいない場合は引き分けとして扱う。

Python 3の標準ライブラリだけで動く。`fuzz_tiny_battle.py` として保存する。

```python
import argparse
import json
import random
from collections import Counter
from copy import deepcopy

# 架空のゲームのデータ: (最大HP, 射程, 攻撃力)
ROLES = {"archer": (4, 2, 2), "guard": (6, 1, 3)}
GEAR = {"none": 0, "shield": 2}  # 最大HPへの加算
UNIT_SCHEMA = {"id", "role", "gear", "x"}  # 本番では入力定義を参照
GEN = {
    "role": lambda r, w, i: r.choice(sorted(ROLES)),
    "gear": lambda r, w, i: r.choice(sorted(GEAR)),
    "x": lambda r, w, i: r.randrange(0, w // 2) if i == 0
    else r.randrange(w // 2, w),
}
SKIP = {"id": "陣営番号から固定で設定する"}
LIMIT = 20


def require(ok, message):
    if not ok:
        raise AssertionError(message)


def generate(seed, index):
    r = random.Random(f"{seed}:{index}")  # 戦闘ごとに独立
    w = r.choice([4, 5, 6])
    return {"width": w, "units": [
        {"id": i, **{k: f(r, w, i) for k, f in GEN.items()}}
        for i in range(2)
    ]}


def initial(raw):
    return {u["id"]: [u["x"], ROLES[u["role"]][0] + GEAR[u["gear"]]]
            for u in raw["units"]}


def snapshot(state):
    return tuple((i, *state[i]) for i in sorted(state))


def fight(raw, log=True):
    units = {u["id"]: u for u in raw["units"]}
    state = initial(raw)
    max_hp = {i: state[i][1] for i in state}
    events, checkpoints = [], []
    winner = None

    def check(tick):
        cells = []
        for i, (x, hp) in state.items():
            require(0 <= hp <= max_hp[i], f"HP: tick={tick}, id={i}")
            if hp > 0:
                require(0 <= x < raw["width"], f"out of board: tick={tick}")
                cells.append(x)
        require(len(cells) == len(set(cells)), f"overlap: tick={tick}")
        if log:
            checkpoints.append(snapshot(state))

    check(0)
    for tick in range(1, LIMIT + 1):
        a = (tick - 1) % 2  # 入力配列の順ではなくID順
        b = 1 - a
        x, _ = state[a]
        y, hp = state[b]
        _, reach, damage = ROLES[units[a]["role"]]
        if abs(x - y) <= reach:
            delta = -min(hp, damage)
            state[b][1] += delta
            event = (tick, "hit", b, delta)
        else:
            delta = 1 if y > x else -1
            state[a][0] += delta
            event = (tick, "move", a, delta)
        if log:
            events.append(event)
        check(tick)
        if state[b][1] == 0:
            winner = a
            break
    return (winner, tick, snapshot(state)), events, checkpoints


def check_replay(raw, events, checkpoints, bug=False):
    state = initial(raw)
    require(snapshot(state) == checkpoints[0], "replay: tick=0")
    require(len(events) + 1 == len(checkpoints), "event count")
    dropped = False
    for tick, kind, target, delta in events:
        # 故意にリプレイだけ1回被弾を取りこぼす
        if bug and kind == "hit" and not dropped:
            dropped = True
        else:
            state[target][0 if kind == "move" else 1] += delta
        got, want = snapshot(state), checkpoints[tick]
        require(got == want, f"replay: tick={tick}, expected={want}, actual={got}")


def test_case(raw, bug=False):
    before = deepcopy(raw)
    result, events, checkpoints = fight(raw)
    check_replay(raw, events, checkpoints, bug)
    require(fight(raw) == (result, events, checkpoints), "repeat")
    require(fight(raw, log=False)[0] == result, "no_log")
    other = dict(reversed(list(raw.items())))
    other["units"] = [dict(reversed(list(u.items())))
                      for u in reversed(raw["units"])]
    require(fight(other) == (result, events, checkpoints), "order")
    require(raw == before, "input mutated")


def main():
    p = argparse.ArgumentParser()
    p.add_argument("--seed", type=int, default=42)
    p.add_argument("--from", dest="start", type=int, default=0)
    p.add_argument("--battles", type=int, default=1000)
    p.add_argument("--bug", action="store_true")
    args = p.parse_args()
    if args.start < 0 or args.battles < 1:
        p.error("from >= 0 and battles >= 1 required")
    uncovered = UNIT_SCHEMA - GEN.keys() - SKIP.keys()
    require(not uncovered, f"uncovered: {sorted(uncovered)}")
    seen = Counter()
    for i in range(args.start, args.start + args.battles):
        raw = generate(args.seed, i)
        original = deepcopy(raw)
        try:
            test_case(raw, args.bug)
        except AssertionError as e:
            print(json.dumps({"kind": "problem", "seed": args.seed,
                              "i": i, "bug": args.bug, "message": str(e),
                              "input": original}, ensure_ascii=False))
            return 1
        seen[f"width:{raw['width']}"] += 1
        for u in raw["units"]:
            for k in ("role", "gear"):
                seen[f"{k}:{u[k]}"] += 1
    print(json.dumps({"kind": "summary", "battles": args.battles,
                      "problems": 0, "coverage": dict(sorted(seen.items()))}))
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

### まず正常な1,000戦

```bash
python fuzz_tiny_battle.py --seed=42 --battles=1000
```

Python 3.13.5で実際に実行した結果は、次のとおり（読みやすいように整形）。

```json
{
  "kind": "summary",
  "battles": 1000,
  "problems": 0,
  "coverage": {
    "gear:none": 975,
    "gear:shield": 1025,
    "role:archer": 1011,
    "role:guard": 989,
    "width:4": 304,
    "width:5": 353,
    "width:6": 343
  }
}
```

ロールと装備は1戦2人分なので、それぞれの合計は2,000。盤面幅の合計は1,000。どの候補も一度は生成されたと分かるが、これで全組み合わせや全効果の網羅を証明できるわけではない。

### 次に、リプレイだけをわざと壊す

`--bug` を付けると、リプレイ側だけが最初の被弾イベントを1件読み飛ばす。137番の戦闘を例に試す。

```bash
python fuzz_tiny_battle.py --seed=42 --from=137 --battles=1 --bug
```

実行すると、終了コード1で止まり、次の問題が出る。

```json
{
  "kind": "problem",
  "seed": 42,
  "i": 137,
  "bug": true,
  "message": "replay: tick=1, expected=((0, 0, 4), (1, 2, 4)), actual=((0, 0, 4), (1, 2, 6))",
  "input": {
    "width": 5,
    "units": [
      {"id": 0, "role": "archer", "gear": "none", "x": 0},
      {"id": 1, "role": "archer", "gear": "shield", "x": 2}
    ]
  }
}
```

青の射手（ID 0）が赤の射手（ID 1）を攻撃した1手目で、戦闘側の赤のHPは6→4。ところが、リプレイ側では6のままだ。最終結果を見る必要もなく、食い違いが起きた場所が分かった。

盾の性能がすごいわけではない。リプレイが攻撃された事実を忘れているだけだ。

もう一度同じコマンドを実行すれば、同じ生成条件・同じ故障モードで同じ入力になる。`--bug` を外して再実行すると、この戦闘は違反0件で終了コード0になる。

```bash
python fuzz_tiny_battle.py --seed=42 --from=137 --battles=1
```

サンプルでは、ゲーム側の入力定義を模した `UNIT_SCHEMA` と `GEN` / `SKIP` の差集合も検査している。たとえば `UNIT_SCHEMA` に `poison` を追加して生成方法も除外理由も書かなければ、戦闘を始める前に未対応項目として止まる。自分のゲームに移すなら、エンジンが実際に受理する入力定義からこの集合を作る。

このコードは、LoVの全機能の移植ではない。1手1イベントで、初期状態の作り方は戦闘とリプレイで共用している。その共通部分にバグがあると、両方が同じように間違える可能性がある。LoVで見つかった初期APのような問題を調べるなら、ルールデータから期待する初期値を求めて別途比較する。持ち越し、ハング監視、入力検査での再生成、複数イベントが同Tickに発生するケースも省略している。

## 40,500戦を回しても、まだ分からないこと

確認できたのは、測定時点のルールと生成方法で、当時の検査が違反を報告しなかったことまでだ。

特に、次の点は未確認、または測定とは別の課題として残る。

| 項目 | 今回の結果から言える範囲 |
| --- | --- |
| 新しい検査の結果 | APの照合などを強化した後、同規模で再測定した結果は未確認 |
| 全機能・全組み合わせ | 生成候補は広いが、各値・組み合わせ・効果の発動を網羅したとは確認できない |
| 生成の成功率 | 元の要約JSONLを確認できていないため、拒否・生成断念・未対応項目の件数は未確認 |
| リプレイ表示 | 内部状態の比較であり、描画・演出・シーク時の見た目の正しさまでは保証しない |
| 実行環境 | 開発ログではコンテナでの全体試験が成功。Windows実機での確認、環境をまたいだ決定性は未確認 |
| ゲームバランス | 何戦勝てるか、楽しいか、理不尽ではないかは別の検査が必要 |

そもそも、乱数で生成した戦闘が独立で、実際のプレイヤーの戦闘と同じ分布であるとは限らない。「0/40,500だからバグ率は0%」とは言えないし、全状態の正しさを証明したことにもならない。

## まとめ

自分のゲームなら、まず1項目だけ選ぶ。リプレイがあるなら、被弾直後のHPを戦闘側と比べるところから始めたい。動いたらイベントを1件抜いて、検査が実際に失敗するかを確かめる。そこから次の3つを取り入れていく。

- 何が起きても守られるべき条件を明文化する。
- seed・戦闘番号・入力・版を残して、見つけた異常を再現できるようにする。
- 新しいゲーム機能が増えたとき、生成器と検査にも漏れがないか調べる。

個人開発では、どの装備の組み合わせで不具合が出るかを、人間が全部確認するのは難しい。だからこそ、自動テストには勝敗が正常かどうかではなく、ゲームの世界が壊れていないかを見張ってもらう。

40,500戦を手で確認するのは大変だが、再現できる1戦なら調べられる。

私が欲しいのは「全部大丈夫でした」という安心だけではなく、「137番の1手目で、HPが2ずれています」という、直す場所が分かる報告なのだ。
