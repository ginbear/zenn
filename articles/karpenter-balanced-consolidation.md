---
title: "Karpenter の Balanced Policy で、日中のノード入れ替えを止める運用をやめられた"
emoji: "⚖️"
type: "tech"
topics: ["karpenter", "eks", "kubernetes", "aws", "sre"]
published: true
published_at: 2026-12-05 07:00
publication_name: "atrae"
---

## はじめに

Karpenter を K8s ノード運用の最適化のために導入した。開発環境では期待通りに動作して本番リリースしたところ、負荷の変動が大きい時間帯（日中）にはノードは頻繁に入れ替わるのに台数は減らず、Pod が作り直されるだけの状態が発生した。そこで、時間帯で consolidation（Pod を再配置してノードを最適化する機能）を止める暫定策で凌いでいた。

検索してみると、同じような状況になった人は他にもいるようだ。

- [aws/karpenter-provider-aws#7146](https://github.com/aws/karpenter-provider-aws/issues/7146): Underutilized の consolidation が連続して発生した報告
- [Karpenter's consolidation behaviour is counter-intuitive](https://blog.appliedcomputing.io/p/karpenters-consolidation-behaviour-5a6): 各ステップが論理的に続いた結果として、入れ替わりが止まらなかった事例

Karpenter を導入すればあとはいい感じにしてくれると期待していたが、思ったより調整や設定が必要で、こんなものかと思っていた。
そんな中、v1.14.0 から consolidationPolicy に `Balanced` が追加され、この設定でだいぶ緩和された、という記事です。

## 何が起きていたか

`consolidationPolicy: WhenEmptyOrUnderutilized` で運用すると、日中の disruption（ノードの回収）と NodeClaim（ノードの作成）がほぼ同数になり、ノード数はほぼ横ばい状態だった。「ノードを消しても残りのノードに載る」と判断して削除し、直後の負荷変動で新しいノードが作られる、という繰り返しである。この繰り返しのたびに Pod が作り直されるため、ArgoCD では大量の Progressing が並んでいた。

```mermaid
flowchart LR
    A["残りのノードに載る<br/>と判断"] --> B["ノードを削除<br/>Pod を作り直し"]
    B --> C["直後に負荷が増え<br/>Pod が Pending に"]
    C --> D["新しいノードを作成<br/>台数は元に戻る"]
    D --> A
```

Karpenter の前に採用していた Cluster Autoscaler だとうまい具合に鈍く反応してくれたので、この問題は起きていなかった。

### consolidateAfter と budget では止まらなかった

- `consolidateAfter`: 調整して伸ばすようにしたが、頻度は下がらなかった。待ち時間は変わっても、評価後に「消す」と判断される条件は変わらない
    - むしろ副作用として、負荷が落ち着いたあとの回収も `consolidateAfter` の分だけ遅れる
- budget の `nodes`: 同時に disrupt できる数の上限で、頻度の上限ではない。同時1台に絞っても、1台ずつ入れ替わり続けた

最終的に、budget の `schedule` で日中の Underutilized を止めた。入れ替えは減ったが、日中にできた空きは夜まで回収されない。

## Balanced

そんなある日、Karpenter の upgrade をする際に、[ドキュメント](https://karpenter.sh/docs/concepts/disruption/)で `Balanced` を知った（[v1.14.0](https://github.com/kubernetes-sigs/karpenter/releases/tag/v1.14.0)、2026年7月11日リリース以降）。[aws/karpenter-provider-aws#7146](https://github.com/aws/karpenter-provider-aws/issues/7146) にも、[Karpenter メンバーの名義（AI エージェントによる投稿）で](https://github.com/aws/karpenter-provider-aws/issues/7146#issuecomment-6330691618)、まさにこの種のチャーンを狙った policy なので `Balanced` を試してほしい、という趣旨のコメントが付いている。

[design doc](https://github.com/kubernetes-sigs/karpenter/blob/v1.14.3/designs/balanced-consolidation.md) によると、`WhenEmptyOrUnderutilized` は、ノードのコストが安くなるなら Pod を何個動かしても consolidation する。`Balanced` は、削減額と、動かす Pod の量の両方を見て、割に合うものだけを実行する。得が小さい入れ替えは見送られるが、普通の削除はそのまま通る。

まさに顧客（わたし）が本当に欲しかったものを見つけたという感じだった。

### スコア

ノード回収の判断は、削減できる割合と、動かす Pod の割合（disruption）を比べる次の式で行われる（v1.14.3 の [`balanced.go`](https://github.com/kubernetes-sigs/karpenter/blob/v1.14.3/pkg/controllers/disruption/balanced.go#L104-L105)）。

```
(savings / total_cost) / (disruption / total_disruption) >= 1/k
```

こんな感じで削減できる割合と動かす Pod の割合を比べるスコアを定義して評価している。よくできてる。

## 適用した設定

`consolidationPolicy` を `Balanced` にし、日中向けの budget を外した。

```diff yaml
 disruption:
-  consolidationPolicy: WhenEmptyOrUnderutilized
+  consolidationPolicy: Balanced
   budgets:
-    # 日中は Underutilized を止める
-    - nodes: "0"
-      schedule: "..."
-      duration: "..."
-      reasons: [Underutilized]
-    # 時間帯を絞って 1 台ずつ許可する
-    - nodes: "1"
-      schedule: "..."
-      duration: "..."
-      reasons: [Underutilized]
```
*抜粋。schedule と duration は省略している。*

## 結果

`Balanced` は、期待していたとおりに働いた。日中の完全停止をやめても入れ替えが過剰にならず、最適化もわずかに進んだ。

- 日中も最適化が走るようになった
  - 止めていた間は、日中に上がったノード数が下がらなかったが、適用後は負荷が下がるとノードも下がる
  - ただし台数の差はわずかで、大きくは減らない。止めていた時間帯は元々負荷が高く一定数のノードが必要なので、多少最適化が進む程度という想定どおりだった
  - 日中も動くようになった分、Pod の eviction は増えた

- 無駄な入れ替えはゼロにはならなかった
  - 回収の直後に新しいノードが作られるパターンは残っているが、件数は許容できる範囲に収まり、おかげで日中の完全停止をやめられた
  - 日中を止めない旧設定（`WhenEmptyOrUnderutilized`）では、数分おきに disruption が起きていた一方、`Balanced` 適用後は1日10件前後で桁違いに減っている
    - 旧設定は Karpenter のバージョンも負荷も違うので全く同じ条件での比較ではない

![disruption の発生回数の比較](/images/karpenter-balanced-churn.png)
*イメージ図。発生の密度は実測に基づき、位置はイメージ*

- 日中向けの budget が不要になり、設定が簡素になった
  - 地味に嬉しい

## まとめ

- 入れ替えの頻度は、`consolidateAfter` や budget の `nodes` では下げられなかった。`Balanced` にすると、日中の完全停止なしでも、頻度は許容できる範囲に収まった
- 台数は劇的には減らないが、日中も最適化が走るようになった。budget の設定も簡素になった
- 入れ替えはゼロにはならない。止めたい場面があれば、budget で止められる
