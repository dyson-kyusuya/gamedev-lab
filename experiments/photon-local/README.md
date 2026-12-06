# PHOTON論文を読んで試したローカル検証

[再現用ZIP](./photon-local-repro.zip)には、架空のゲーム仕様、実行スクリプト4本、Qwen3-4Bの計測CSV（40問 × 3方式）が入っています。[PHOTON論文](https://aclanthology.org/2026.acl-long.1778/)の公式実装や追試ではありません。モデル重みや実プロジェクトのデータは含みません。

## まず試す（GPU不要）

ZIPを展開して `photon-local-repro` フォルダーで実行します。1行目は標準ライブラリのみ、2行目は NumPy が必要です。

```sh
python -B zenn-benchmark.py --fixture
python -B exact-index-probe.py
```

1行目は付属の `fixture.json` と同じ120行の仕様・40問を生成します。2行目は架空台帳を検索し、32,768件条件の完全一致方式では実在384件と該当なし128件をすべて正しく判定します。所要時間は環境依存です。

## GPUで動かす

- `attention-proxy.py`：CUDA上の合成注意計算。PHOTONの圧縮や復元を実装したものではありません。
- `learned-retrieval-probe.py`：CUDA上で小型モデルを学習し、全保持と旧情報の平均化を比較します。
- `zenn-benchmark.py`：CUDA上でQwen3-4Bの全文・キーワード検索・章検索を比較します。付属READMEの手順で `COMFY_ROOT` とBF16重みの `QWEN_WEIGHTS` を指定してください。PyTorch、Transformers、safetensors が必要です。元の実測は Windows / RTX 4080 SUPER / PyTorch 2.14.0+cu130。Qwen用スクリプトは空きVRAM 11 GiBを起動時に確認します。

Qwenの採点は手書きの会話形式に空の思考区間を付け、A〜Dが各1トークンと確認したうえで、候補4つのうち次トークンのスコアが最大のものを選びます。自由生成は測っていません。付属CSVの正解数は全文35/40、キーワード40/40、章検索40/40。このZIPの公開前確認では、合成データの再生成・CPU検索・CSVの再集計を実施しました。GPU計測は既存の実測値で、公開用ZIPからのGPU再実行はしていません。

ZIPの SHA-256: `ee577188fa39856fd1eba939c77949d55182f4cc43f1d815988418561cb795c2`
