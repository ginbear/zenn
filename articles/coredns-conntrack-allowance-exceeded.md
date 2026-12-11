---
title: "[しくじり共有] CoreDNS を system 用ノードに寄せたら EC2 の接続追跡上限に当たった"
emoji: "🧯"
type: "tech"
topics: ["eks", "kubernetes", "coredns", "karpenter", "aws"]
published: true
publication_name: "atrae"
---

## 背景

[AWS の EKS ベストプラクティス](https://docs.aws.amazon.com/eks/latest/best-practices/karpenter.html#_run_the_karpenter_controller_on_eks_fargate_or_on_a_worker_node_that_belongs_to_a_node_group)では、Karpenter のコントローラを Karpenter が管理するノードで動かさないよう書かれています。動かす先として、小さなノードグループを最低1つ用意するか、Fargate を使うよう勧めています。そのため、Karpenter の導入にあたり、小さな managed node group を system 用に用意し、Karpenter のコントローラはそこに置きました。

CoreDNS も、Karpenter によるノードの増減の影響を受けないように、同じ system 用ノードへ寄せることにしました。[Karpenter の移行ガイド](https://karpenter.sh/docs/getting-started/migrating-from-cas/#set-nodeaffinity-for-critical-workloads-optional)にも、CoreDNS を node group に寄せる `nodeAffinity` の手順があります。

![system 用ノードグループと Karpenter 管理のノードの構成](/images/coredns-system-nodegroup.png)

## 何が起きたか

CoreDNS は複数 replica で動かしており、addon 既定の `podAntiAffinity`（soft の `preferred`）[^1]をそのまま使っていました。

一方、system 用ノードグループのノードは、CoreDNS の replica 数より少ない台数です。CoreDNS を寄せると、スケジューラは Pod のうち2つを、system 用の小さなノード1台に置きました。

その直後から、レイテンシーの悪化などの問題が発生。原因を掴めないまま、切り分けとして CoreDNS の Pod を移動し、ノードごとに1つずつ配置し直したところ、事象は解消しました。

## 原因

直接の原因は、2つの CoreDNS が同居したノードで、EC2 の接続追跡（connection tracking）の上限を超えたことです。超過すると新規接続のパケットがドロップされ、ENA の `conntrack_allowance_exceeded` が[カウントアップします](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/monitoring-network-performance-ena.html)。CoreDNS 宛の DNS クエリがドロップされると、名前解決が遅れたり失敗したりし、アプリケーションからはレイテンシーの悪化として見えます。

同居したのは、`podAntiAffinity` が soft のままで、寄せ先のノードが replica 数より少なかったためです。接続追跡の許容量は[インスタンスごとに異なります](https://docs.aws.amazon.com/eks/latest/best-practices/monitoring_eks_workloads_for_network_performance_issues.html#_monitoring_dns_query_delays_using_conntrack_metrics)。小さいノードに寄せたことで、同居の影響が出やすかったと考えています。ただし、大きいインスタンスなら2つ同居しても収まったかは未確認です。

原因の切り分けで確認したことは次のとおりです。

- `ethtool -S` で ENA の累積カウンタを読みました。CoreDNS の Pod が2つ同居していたノードは `conntrack_allowance_exceeded` に超過の記録があり、Pod が1つだけのノード（同じインスタンスタイプ）は超過系がすべて 0 でした
- `linklocal_allowance_exceeded`（AWS の link-local サービス宛の PPS 上限）は、同居していたノードでも 0 でした
- CPU・メモリの使用量は低く、Pod の再起動もありませんでした。CPU limit も付けていません。標準的なメトリクスに異常はなく、原因の特定に時間がかかりました

`ethtool -S` のカウンタは ENI ごとに出るので、全インターフェースを見ます（名前は `eth0` とは限りません）。

```sh
for i in $(ls /sys/class/net); do
  echo "== $i"; ethtool -S "$i" 2>/dev/null | grep allowance
done
```

## 対応

原因が分かった後、`podAntiAffinity` を `required` にして、1ノード1 Pod を強制しました。

## 再発防止

案は次のとおりです。

- ENA メトリクスを収集し、`conntrack_allowance_exceeded` が 0 より大きいことを検知する（[AWS の EKS ベストプラクティス](https://docs.aws.amazon.com/eks/latest/best-practices/monitoring_eks_workloads_for_network_performance_issues.html)も、この指標を DNS 遅延の監視に挙げています）
- CoreDNS が1ノードに2つ以上乗ったこと、SERVFAIL の増加を検知する
- 上流への接続数を減らす。NodeLocal DNSCache の導入、または `ndots` の削減と外部名の FQDN 化があります。どちらも導入のコストとリスクがあるため、採るかは別に判断します

## おわりに

はまったのは次の2点です。

- ENA のメトリクスは、CPU やメモリのように最初から見えるものではありません。[`ethtool` で読むか、CloudWatch エージェントなどで収集する必要があります](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/monitoring-network-performance-ena.html#view-network-performance-metrics)
- 接続追跡の上限は、[EC2 のインスタンスごとに異なります](https://docs.aws.amazon.com/eks/latest/best-practices/monitoring_eks_workloads_for_network_performance_issues.html#_monitoring_dns_query_delays_using_conntrack_metrics)

重要アプリを小さなノードに寄せるときはお気をつけください〜！

[^1]: `podAntiAffinity` は、同じ種類の Pod を別のノードに散らす設定です。soft（`preferred`）は「できるだけ散らす」という努力目標で、状況によっては同じノードに置かれます。「必ず散らす」には hard の `required` を使います。
