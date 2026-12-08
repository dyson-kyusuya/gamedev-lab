---
title: "UTF-8を3バイトずつ詰めると、小さなTransformerは速くなる？"
emoji: "🧪"
type: "tech"
topics: ["llm", "pytorch", "機械学習"]
published: false
---

[Summer110622/Pixel](https://github.com/Summer110622/Pixel)は、UTF-8をRGBに詰めて学習する実験だ。やっていることは、赤・緑・青の各チャンネルに1バイトずつ入れるだけ。画像ファイルは要らないし、GPUが文字の色を読んでくれるわけでもない。

そこで、架空の戦闘ログを使って、次の1バイトを予測するモデルと、次の3バイトをまとめて予測するモデルを手元で比較した。Transformerに渡す位置は3分の1になった。一方、学習速度は3倍にはならず、3回の測定で得た範囲はほぼ重なった。読者が自分のデータで試すときに、どの数字をそろえるべきかも整理する。

## 3バイトと1文字は別物

たとえば「Aあ😀B」はUTF-8で9バイト。16進数で3バイトずつ区切ると、次のようになる。

| 位置 | 3バイト |
| --- | --- |
| 1 | 41 E3 81 |
| 2 | 82 F0 9F |
| 3 | 98 80 42 |

「あ」は最初の塊に収まり切らず、絵文字も境目をまたぐ。それでも、元の長さを保持して連結すれば文字列は戻る。必要なのは3バイトの組であって、PNGでも色彩センスでもない。

今回は、3バイトを一つの巨大な語彙IDにしなかった。3つのバイト埋め込みを連結してTransformerに1位置として渡し、次の塊は各バイトの256通りを別々に予測する。同じ状態から3つを独立に出す簡単な設計なので、塊の中で先に選んだバイトを後の予測に使えない。ここは方式の制約で、文字化けせず生成できるという保証もない。

## 元のPixelでは、続きを正確に出すのが難しかった

作者の[実験コード](https://github.com/Summer110622/Pixel/blob/96b6df6e5bbfa7f8cdb91e972b05c483781e8b92/experiments/compare_training.py)と[記録](https://github.com/Summer110622/Pixel/blob/96b6df6e5bbfa7f8cdb91e972b05c483781e8b92/experiments/training_comparison.json)には、同じ英語テンプレートから作った448文で学習し、未見の組み合わせ64文で評価した比較がある。約12万パラメータ、300更新、3 seed。最後の6バイトを完全に当てた割合は、RGBが平均21.4%、逐次の1バイト版とBPE版がどちらも100%。未見データの予測損失も、順に0.752、0.222、0.210 bits/byteだった。これは一つの人工タスクで単語を正確に再現できたかの比較で、実用的な文章生成の評価ではない。作者の[技術文書](https://raw.githubusercontent.com/Summer110622/Pixel/main/paper/pixel.tex)も、スループットやGPUメモリはこの実験の測定対象外としている。

以下の手元実験は、3バイトの固定長グループと並列ヘッドという発想を借りた別検証。作者版はRGBの3値を正規化して線形射影し、こちらはバイト埋め込みを連結して射影する。データも指標も違うので、下のbits/byteを作者の表と直接比較したり、作者の精度結果を覆したりするものではない。役割は二つ。作者の実験は「続きを正確に出せるか」、こちらは「短い日英混在ログを学習したときに速度・メモリはどうなるか」を見る。

## 4080 SUPERで何が変わったか

日英混在の架空ログを12,000行生成し、別seedと未学習のユニットIDで作った1,600行から評価窓を取った。GPUはRTX 4080 SUPER、PyTorch 2.14.0+cu130。Transformerは2層、隠れ幅96、ヘッド4。入力と評価対象は元の96バイトを基準にし、各モデルで同じターゲット窓を使った。3バイト版は32位置、1バイト版は96位置。パラメータ差を確かめるため、1バイト版のFFN幅を192から352に広げた対照も加えた。

各モデルは3 seed。バッチ32、32回更新後に測定を開始し、残り700回の学習をGPU同期込みで計時。各モデルが学んだターゲットは1 seedあたり2,248,704バイト分（再出現あり）。表の速度は計時範囲の予測対象バイト数÷秒、確保メモリはPyTorchのピーク割り当て量。GPU全体や他プロセスのVRAMではない。bits/byteは未見データの予測損失を元の1バイトあたりに換算した値で、小さいほどよい。

| 方式 | パラメータ数 | 学習の万バイト/秒 | PyTorchピーク割り当て（MiB） | 未見bits/byte |
| --- | ---: | ---: | ---: | ---: |
| 1バイト、FFN 192 | 217,600 | 53.9〜55.4 | 61.5 | 1.454〜1.578 |
| 3バイト、FFN 192 | 279,552 | 53.4〜55.7 | 43.6 | 1.463〜1.467 |
| 1バイト、FFN 352 | 279,360 | 52.8〜55.9 | 68.2 | 1.445〜1.555 |

今回いちばんはっきりした差は速度ではなく、ピーク割り当て量だった。3バイト版は通常の1バイト版より約29%少ない。速度のレンジは重なり、品質も3バイト版が全seedで勝つわけではなかった。なお、3バイト版でも各位置で768個の出力値が必要で、96バイト分の出力は減らない。何が時間を占めたかはプロファイルしていない。1回約4秒の測定なので、小さな速度差を勝敗扱いしない。

人工ログ、短い文脈、小モデルでの予備実験。BPE版、日本語の自由文、長い文脈、実際の生成、無効UTF-8率は未測定。別の実装やGPUで同じ数字が出るとは言えない。

## 先行研究のどこに近い？

- [ByT5](https://arxiv.org/abs/2105.13626)：サブワード語彙を作らずUTF-8バイトで処理する例。今回の「バイトを入力にする」側。
- [MEGABYTE](https://arxiv.org/abs/2305.07185)：固定長のバイトパッチの間を大きなモデルで処理し、パッチ内を小さなモデルで順に予測。今回に近いが、塊の中の予測方法が違う。
- [Byte Latent Transformer](https://aclanthology.org/2025.acl-long.453/) と [H-Net](https://arxiv.org/abs/2507.07955)：前者は予測の不確かさでパッチの長さを変え、後者は区切りを学習する。3バイト固定が唯一の選択肢ではない。
- [PIXEL](https://arxiv.org/abs/2207.06991) と [PIXAR](https://aclanthology.org/2024.findings-acl.874/)：字形を描画して画像として扱う。見た目の似た文字を扱えるかという問いは、今回の生バイトとは別物。

## 自分のデータで試すなら

まず対象を一つだけ選ぶ。ゲームなら「ログの次の行を丸ごと作文」より、日英や記号が混ざるログで「接頭辞から既知のイベント名を補完する」ところから。単純な候補検索やn-gramも対照に置く。ローカルで動けば便利かもしれないが、検索で同じ仕事ができるなら検索を選ぶ。戦闘ルールやダメージの確定はモデルに任せない。

次に、1バイト版とパッチ版に同じテスト文・同じバイト数の窓を渡す。「同じ学習データ量」と「同じ経過時間」は別の比較なので、両方を見る。品質を保ったまま目的の時間かメモリが減る場合だけ採用し、日本語・英数字・記号で結果を分ける。生成するなら妥当なUTF-8率と補完の完全一致も別々に測る。

位置数が減っても、処理全体の速さが同じだけ伸びるとは限らない。まず見たいのは、GPUが何個数えたかより、同じ時間で目的の仕事がどれだけ正確になったかだ。

## 再現コード

CUDA対応のPyTorchを入れた環境で、下のコードを `pilot.py` に保存し、`python pilot.py` を実行する。外部データは不要。学習と評価に使う架空ログもこのコードで生成する。ピークはウォームアップを含み、速度はその後の700更新だけを計時する。

:::details Pythonコードを開く
```python
import math, time, random, json
import torch
from torch import nn
import torch.nn.functional as F
torch.set_float32_matmul_precision("high")
D="cuda"
B, BYTES, STEPS, WARM = 32, 96, 700, 32
def corpus(seed, lo, hi, n):
    r=random.Random(seed)
    labels=["cast/\u8a60\u5531","\u653b\u6483/strike","\u56de\u5fa9/heal","\u9632\u5fa1/guard"]
    return "".join(f"T{r.randrange(1000):03} U{r.randrange(lo,hi):02} > U{r.randrange(lo,hi):02} {labels[(j:=r.randrange(4))]} {r.randrange(75) if j!=3 else 0:02}\n" for _ in range(n)).encode()
train=torch.tensor(list(corpus(18,0,60,12000)),dtype=torch.long,device=D)
test=torch.tensor(list(corpus(19,60,80,1600)),dtype=torch.long,device=D)
class Tiny(nn.Module):
    def __init__(self,w,ff):
        super().__init__()
        self.w=w
        self.emb=nn.Embedding(256,96)
        self.merge=nn.Linear(96*w,96,bias=False)
        self.pos=nn.Parameter(torch.zeros(BYTES//w,96))
        self.core=nn.Sequential(*[nn.TransformerEncoderLayer(96,4,ff,dropout=0,batch_first=True,norm_first=True) for _ in range(2)])
        self.head=nn.Sequential(nn.LayerNorm(96),nn.Linear(96,256*w))
        self.register_buffer("mask",torch.triu(torch.ones(BYTES//w,BYTES//w,dtype=torch.bool),diagonal=1))
    def forward(self,x):
        x=self.merge(self.emb(x).reshape(x.size(0),-1,96*self.w))+self.pos
        for layer in self.core:
            x=layer(x,src_mask=self.mask,is_causal=True)
        return self.head(x).reshape(x.size(0),BYTES,256)
def windows(data,n,seed):
    g=torch.Generator().manual_seed(seed)
    return torch.randint(3,len(data)-BYTES,(n,B),generator=g).to(D)
offset=torch.arange(BYTES,device=D)
truth=windows(test,16,250)
grids=[(1,192),(3,192),(1,352)]
for seed in (10,11,12):
    positions=windows(train,WARM+STEPS,seed+400)
    for w,ff in grids[seed-10:]+grids[:seed-10]:
        torch.manual_seed(seed)
        model=Tiny(w,ff).to(D)
        with torch.no_grad():
            inp=train[positions[0][:,None]+offset-w]
            alt=inp.clone(); alt[:,-w:]=(alt[:,-w:]+73)%256
            torch.testing.assert_close(model(inp)[:,0],model(alt)[:,0])
        opt=torch.optim.AdamW(model.parameters(),lr=.001,fused=True)
        def loss(data,s):
            target=s[:,None]+offset
            return F.cross_entropy(model(data[target-w]).flatten(0,1),data[target].flatten())
        torch.cuda.reset_peak_memory_stats()
        for s in positions[:WARM]:
            opt.zero_grad(set_to_none=True); loss(train,s).backward(); opt.step()
        torch.cuda.synchronize()
        start=time.perf_counter()
        for s in positions[WARM:]:
            opt.zero_grad(set_to_none=True); loss(train,s).backward(); opt.step()
        torch.cuda.synchronize()
        seconds=time.perf_counter()-start
        peak=torch.cuda.max_memory_allocated()/1024**2
        with torch.no_grad():
            bpb=torch.stack([loss(test,s) for s in truth]).mean().item()/math.log(2)
        print(json.dumps(dict(seed=seed,width=w,ff=ff,params=sum(p.numel() for p in model.parameters()),seconds=round(seconds,3),target_bytes_per_second=round(B*BYTES*STEPS/seconds),peak_torch_MiB=round(peak,1),heldout_bpb=round(bpb,4))),flush=True)
        del opt, model
print(json.dumps(dict(device=torch.cuda.get_device_name(),torch=torch.__version__,train_corpus_bytes=len(train),test_corpus_bytes=len(test),training_target_bytes=B*BYTES*(WARM+STEPS))))
```
:::
