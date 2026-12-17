---
title: "AIにAWSを触らせるなら、先に権限と課金を設計しろ。無料アカウントではGPUが立たなかった実践記録"
emoji: "🔐"
type: "tech"
topics: ["aws", "iam", "llm", "claude"]
published: true
---

## はじめに：持たない側の続き

1本目の記事では、GPUを持たない側の人間が、借りたA100とクラウドのAIエージェントを組み合わせてLLMを回す話を書いた。あのときの俺の役割は「AIルーター（Human Edition v1.0）」で、タスクをどっちのクラウドに振るかを決めて、出てきた数字を見るのが仕事だった。

今回はその続きで、「借りるなら、借りる操作そのものもAIに任せたい」という話になる。AWSのGPUインスタンスを、AIエージェント（Muse）に起動させて、ベンチを回させて、止めさせる。そこまで任せるには、先に権限と課金の設計が要る、という実践記録だ。

先に言っておくと、今回の俺は Human Edition v2.0.8 にバージョンアップした（.8 は、後述するGPUクォータで承認された 8 vCPU の 8）。v1.0 の頃と比べて、AIに任せる範囲が広がった分、人間の仕事は減らなかった。むしろ IAM の分離、課金ガード、足場の構築、クォータ申請といった「設計と判断」の仕事に寄って、はっきり増えた。この記事は、その増えた仕事の中身の記録でもある。

当初の前提は軽かった。「どうせ閉じる予定の無料アカウントだし、失敗しても被害は小さい」。ところがこの前提は、最初の起動で崩れる。

## 1. 有料化の壁

AWSの無料アカウントにはクレジットが合計 $180 分あった（確定済みの使用金額 $1.03 を引いた Total available credit は $178.97）。この範囲で g5.xlarge（NVIDIA A10G を積んだGPUインスタンス）を立てて Qwen3-32B のベンチを回す、というのが当初の計画だった。

ところが、無料プランのままでは g 系のインスタンスがそもそも起動できなかった。GPUインスタンスを立てるには、有料プランへの移行が必要だった。

無料アカウントでは無料枠の対象になっているものしか使えず、g系は当然その対象外だ。クレジットが残っていても関係ない。結局、渋々アカウントを有料化するボタンを押した。クレジット自体は有料化後も残ったので、当面の支払いはクレジットから出る。ただし性質は変わった。無料アカウントのつもりでいた頃は「失敗しても被害は小さい」で済んだが、有料アカウントでは、止め忘れたインスタンスや作りっぱなしのリソースが、そのまま実費に変わる。クレジットが尽きた先ではカードに請求が行く。

ここで決めた方針は1つだけ。**AIに触らせるのは、権限と課金のガードを設計してからにする。** 順番を逆にしない。

## 2. 設計：何を渡して何を渡さないか

まず IAM ユーザーを分けた。自分用のユーザーとは別に、Muse 専用の IAM ユーザー（muse-ec2）を用意し、権限は EC2 周りに絞る。人間が使う管理権限と、AIに渡す権限は、最初から別物として扱う。

次にキー。Muse にアクセスキーを直接渡すのはやめた。キーは Muse から見えない場所に置き、Muse はラッパー経由で `aws` コマンドを実行できるだけにする。つまり Muse が持つのは「コマンドを叩く手」だけで、「鍵そのもの」は持たない。この分離の具体的な仕組みは4章で書く。

渡すものと渡さないものをまとめると、こうなる。

- 渡す：絞った IAM ユーザーでの EC2 操作と、限定した SSM 操作（どちらもラッパー経由）、決められたリージョンとインスタンスタイプの範囲
- 渡さない：アクセスキーそのもの、素の `sudo`、自分の管理者権限、IAM を変更する権限

## 3. 課金ガードの設計

方針は **Deny（拒否）を積む** ことだ。許可するものを細かく数えるより、お金に直結する操作と範囲外の操作を明示的に止めるほうが、設計の意図が読みやすいと考えた。

なお、この IAM ポリシーを作る作業は、AWS のコンソールをポチポチする作業でもある。筆者は頭が蒸発しそうになりながらクソ重いコンソールをポチポチしていた。途中から頭が蒸発していたが、蒸散して戻ってきたので無事である。

### Allowは AmazonEC2FullAccess、そこからDenyで削る

Muse用のIAMユーザー（muse-ec2）には、AWS管理ポリシーの `AmazonEC2FullAccess` を直接アタッチし、そのうえで下のDenyポリシーをインラインで追加している。

`AmazonEC2FullAccess` の中身は次のとおりだ。

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Action": "ec2:*", "Effect": "Allow", "Resource": "*" },
    { "Effect": "Allow", "Action": "elasticloadbalancing:*", "Resource": "*" },
    { "Effect": "Allow", "Action": "cloudwatch:*", "Resource": "*" },
    { "Effect": "Allow", "Action": "autoscaling:*", "Resource": "*" },
    {
      "Effect": "Allow",
      "Action": "iam:CreateServiceLinkedRole",
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "iam:AWSServiceName": [
            "autoscaling.amazonaws.com",
            "ec2scheduled.amazonaws.com",
            "elasticloadbalancing.amazonaws.com",
            "spot.amazonaws.com",
            "spotfleet.amazonaws.com",
            "transitgateway.amazonaws.com"
          ]
        }
      }
    }
  ]
}
```

EC2だけでなく、ロードバランサ、CloudWatch、Auto Scalingまで丸ごと許可されている。Denyに `DenyAutoScalingAndLoadBalancers` を入れているのはこのためだ。一方で `iam:PassRole` は含まれていないので、インスタンスにIAMロールを付けて権限を広げる経路は、Allowの時点でない。

IAMの評価は、明示的なDenyが1つでも当たれば拒否、Denyが無くAllowがあれば許可、どちらも無ければ拒否、という順だ。なので、FullAccessが付いていても、Denyに当たる操作は止まる。「広いAllowを、Denyで削る」設計である。

この方式の弱点は、AWSがEC2に課金系のアクションを新しく足したとき、Denyが追いつかないことだ。リザーブドインスタンスやCapacity Blockの購入も `ec2:*` に含まれるので、Denyに書かない限り許可されたままになる（後述の最終版では購入系もDenyに入れた）。

出典: [AmazonEC2FullAccess - AWS Managed Policy](https://docs.aws.amazon.com/aws-managed-policy/latest/reference/AmazonEC2FullAccess.html)

### Deny側：MuseEC2Guardrails（最終版）

以下が、実際にIAMへ入っている最終版だ。2026-12-10に、Sidの改名（`OnlyVirginiaRegion` → `OnlyAllowedRegions`。東京も許可しているのに名前がバージニア限定だった）、`DenyModifyVolume` の追加、効いていなかった `ec2:ModifyVolume` を `LimitDiskSize` から外すこと、`DenyCommitmentsAndReservations` の追加、の4点を入れた。入れる前にIAM Access Analyzerのポリシー検証を通して指摘はゼロ、入れたあと読み直して同じ中身になっていることを確かめた。

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "OnlyAllowedRegions",
      "Effect": "Deny",
      "Action": "ec2:*",
      "Resource": "*",
      "Condition": {
        "StringNotEquals": { "aws:RequestedRegion": ["us-east-1", "ap-northeast-1"] }
      }
    },
    {
      "Sid": "OnlyAllowedInstanceTypes",
      "Effect": "Deny",
      "Action": "ec2:RunInstances",
      "Resource": "arn:aws:ec2:*:*:instance/*",
      "Condition": {
        "StringNotLike": {
          "ec2:InstanceType": ["g5.xlarge", "g5.2xlarge", "g6e.xlarge", "t3.micro", "t3.small"]
        }
      }
    },
    {
      "Sid": "DenyStartDisallowedInstanceTypes",
      "Effect": "Deny",
      "Action": "ec2:StartInstances",
      "Resource": "arn:aws:ec2:*:*:instance/*",
      "Condition": {
        "StringNotLike": {
          "ec2:InstanceType": ["g5.xlarge", "g5.2xlarge", "g6e.xlarge", "t3.micro", "t3.small"]
        }
      }
    },
    {
      "Sid": "DenyModifyToDisallowedInstanceTypes",
      "Effect": "Deny",
      "Action": "ec2:ModifyInstanceAttribute",
      "Resource": "arn:aws:ec2:*:*:instance/*",
      "Condition": {
        "Null": { "ec2:Attribute/InstanceType": "false" },
        "StringNotLike": {
          "ec2:Attribute/InstanceType": ["g5.xlarge", "g5.2xlarge", "g6e.xlarge", "t3.micro", "t3.small"]
        }
      }
    },
    {
      "Sid": "LimitDiskSize",
      "Effect": "Deny",
      "Action": ["ec2:RunInstances", "ec2:CreateVolume"],
      "Resource": "arn:aws:ec2:*:*:volume/*",
      "Condition": {
        "NumericGreaterThan": { "ec2:VolumeSize": "256" }
      }
    },
    {
      "Sid": "DenyModifyVolume",
      "Effect": "Deny",
      "Action": "ec2:ModifyVolume",
      "Resource": "*"
    },
    {
      "Sid": "DenyCostTraps",
      "Effect": "Deny",
      "Action": ["ec2:CreateNatGateway", "ec2:AllocateAddress"],
      "Resource": "*"
    },
    {
      "Sid": "DenyCommitmentsAndReservations",
      "Effect": "Deny",
      "Action": [
        "ec2:PurchaseReservedInstancesOffering",
        "ec2:PurchaseHostReservation",
        "ec2:AllocateHosts",
        "ec2:CreateCapacityReservation",
        "ec2:CreateCapacityReservationFleet",
        "ec2:PurchaseCapacityBlock"
      ],
      "Resource": "*"
    },
    {
      "Sid": "DenyAutoScalingAndLoadBalancers",
      "Effect": "Deny",
      "Action": ["autoscaling:*", "elasticloadbalancing:*"],
      "Resource": "*"
    }
  ]
}
```

### 各Statementの狙い

| Sid | 何を止めるか | 狙い |
| --- | --- | --- |
| `OnlyAllowedRegions` | us-east-1とap-northeast-1以外のEC2操作 | 知らないリージョンにインスタンスが立つのを防ぐ。GPUクォータを取ったのもこの2リージョンだけ |
| `OnlyAllowedInstanceTypes` | 許可リスト以外のインスタンスタイプの起動 | 高額なGPUインスタンスを間違って（あるいはAIが勝手に）立てるのを防ぐ |
| `DenyStartDisallowedInstanceTypes` | 許可リスト外のタイプのインスタンスの起動 | タイプを変えられても、起動させない最後の関門 |
| `DenyModifyToDisallowedInstanceTypes` | 許可リスト外のタイプへの変更 | 「許可タイプで作る、止める、タイプを変える、起動する」の迂回路を塞ぐ。変更後のタイプで判定するので、許可タイプへの変更とタイプ以外の属性変更は通す |
| `LimitDiskSize` | 256GiBを超えるボリューム | 容量課金の暴走を防ぐ。g5.2xlargeに上げる場合のEBS 256GiBが上限 |
| `DenyModifyVolume` | 既存ボリュームのサイズ変更 | サイズ条件では拡張を止められなかったので、変更そのものを止める。拡張は人間がやる |
| `DenyCostTraps` | NAT Gateway、Elastic IPの確保 | 立てたまま忘れると課金が続く、典型的な「課金の罠」 |
| `DenyCommitmentsAndReservations` | リザーブドインスタンス、Dedicated Hosts、Capacity Reservation、Capacity Blockの購入 | 買うと取り消しにくい約束を、AIにさせない |
| `DenyAutoScalingAndLoadBalancers` | Auto Scaling、ロードバランサ全般 | 台数が勝手に増える、あるいは常時課金になる仕組みを丸ごと塞ぐ |

### 予算アラートと停止し忘れ対策

予算側の安全網として、AWS Budgets に月 **$20** の予算を置いている。通知は3つで、実費が予算の85%を超えたとき、100%を超えたとき、月末の予測が100%を超えそうなときに届く。2026-12-15時点で、12月の使用額は約$9.8で、全額クレジットで相殺されて実際の請求は$0だ。通知はまだ一度も鳴っていない。

最初は「何かおかしなことが起きたら最初に気づくためのトリップワイヤ」として$1/月で置いたのだが、ベンチで実際に課金が発生しても鳴らなかった。当時は、Budgetsがクレジットで相殺された後の実費で判定しているためだと考えた。ところが今の$20の予算は、実績がクレジットを引く前の使用額（約$9.8）と同じ額で表示されている。つまり、この予算はクレジットを引いていない。予算によって「クレジットを含める」かどうかの設定が違うらしく、$1の方はもう無いので確かめられない。結局、予算は$20/月にした。教訓は単純で、予算を作るときに詳細オプションでクレジットを含めるかどうかを確かめることだ。ここを見落とすと、安全網を置いたつもりで判定基準に負ける。

なお、Budgets は通知するだけで、インスタンスを止めたり、操作を拒否したりはしない。使いすぎをその場で止めるのは IAM の Deny の役目で、Budgets は「Deny をすり抜けて何かが課金されていないか」に気づくための見張りだ。

正直に書くと、インスタンスの自動停止の仕組みは入れていない。停止し忘れへの備えは、この Budgets アラートと、手動での terminate と、Muse 側の追跡チェックだけだった。しかもその追跡チェック自体が一度漏れた。g5.2xlarge を本人が止めた後も、追跡側は「まだ起動中」と誤認して確認が来たことがある。ガードは仕組みの設計だけではなく、運用の側でも漏れる、というのがこの章のオチだ。

### 追記：Denyを積んだだけでは閉じなかった（2026-12-07 実地検証）

記事を書くにあたって、ポリシーが本当に効いているかを、ラッパー経由の DryRun で実地検証した。結果、作成時（起動・作成）以外の操作に穴が見つかった。

- **ModifyVolume が素通りした。** 既存ボリュームを 300GiB に拡張する操作が DryRunOperation（＝通る）になった。`LimitDiskSize` は RunInstances と CreateVolume しか見ておらず、「作るときは止めるが、育てるのは止めていなかった」。
- **ModifyInstanceAttribute も素通りした。** 停止中のインスタンスのタイプを、許可リスト外の g5.12xlarge に変更する操作が通った。StartInstances 側の認可も通っていたので、「許可タイプで作る → タイプ変更 → 起動」という迂回路が成立していた。

対策として、ModifyInstanceAttribute に Deny を追加した。最初は `ec2:InstanceType` で条件を書いていたが、このキーはインスタンスの今のタイプ、つまり変更前のタイプを見ていると考えられる。そこで、変更後の値を見る `ec2:Attribute/InstanceType` で判定するように書き換え、タイプを変える操作のときだけ効くように `Null` 条件を付けた。muse-ec2 の権限で dry-run を打った結果は次のとおりだ（2026-12-10検証）。

- 許可リスト外の g4dn.xlarge への変更： UnauthorizedOperation で止まる
- 許可タイプの g5.xlarge への変更： DryRunOperation で通る
- `--attribute instanceType --value` という別の書き方での g4dn.xlarge への変更： UnauthorizedOperation で止まる
- 削除保護の切り替えのような、タイプ以外の変更： DryRunOperation で通る

`Null` 条件が要るのは、`StringNotLike` はキーが無いと真になるためだ。これが無いと、タイプ以外の属性変更まで全部止まってしまう。なお、仮に条件キーが効かなくても、`DenyStartDisallowedInstanceTypes` が許可リスト外のタイプの起動を止めるので、最後の関門は残る。

ModifyVolume については、`LimitDiskSize` に `ec2:ModifyVolume` を足しても、300GiBへの拡張は DryRunOperation のまま通った。`ec2:VolumeSize` は変更後ではなく、変更前のサイズで判定されるようで、サイズの条件では拡張を止められない。そこで ModifyVolume を丸ごと Deny し、拡張が必要なときは人間が自分のユーザーでやる運用にした。再検証では、300GiB・100GiBどちらの変更も UnauthorizedOperation で止まることを確認している（2026-12-10）。

教訓は単純で、**「Deny を積んだ」だけでは閉じたことにならない**。作成時の操作だけではなく、変更・拡張・起動といった後からの操作まで、DryRun で実地に叩いて初めて「閉じた」と言える。

## 4. 踏み台PCの問題：結局どこでコマンドを叩くのか

1本目の記事では「ローカルにあるのはブラウザと人間の判断だけ」と書いた。ところが2本目では、Museに `aws` コマンドを叩かせるために **シェルを動かす踏み台PCが必要** になり、その前提は成立しなかった。

（踏み台サーバという言葉があるが、それのPC版だ。AIは直接AWSに触らず、いったんこのPCに入って、ここからコマンドを叩く。）

要約すると、構築したのはこういう形だ。

> 私のPCにTailscale経由で繋げて、専用のユーザには指名パッケージだけを入れるラッパーとawsのラッパーだけ（素のsudoは渡さず、awsコマンドの危険なオプションは弾かれる）。awsの認証情報は別ユーザのところに保存してMuseが見れないようにする。Museはsudoersでawsrunner権限でそのラッパーを叩けるようになってる

### 検討した案

- **ラズパイでWoL：** 必要なときだけ操作用のマシンを起こす案。当初は、起こす側のラズパイを常時つけておく必要があり、踏み台のアイドルも推測で2〜4W程度しかない（負荷や画面の状態で変動する）ので、つけっぱなしのほうが早いし安い、として没にした。ところが後日、発掘された Raspberry Pi 3B+ が手に入ったので話が変わった。2026-12-11にPiを常設し、sabusabuと同じセグメントに置いて、WoLのマジックパケットを送る専用コマンド（`wake-sabusabu`）を用意した。翌12-12に実際にsabusabuが起きることを確認済みだ（BIOSのWake-up on LANはAC接続時のみ有効）。Piの役割はWoL送信だけに絞り、他のホストへの接続やサブネットルーター化はさせない。おかげでsabusabuは夜間（23時〜7時ごろ）は切る運用になった。夜間に起こすのは本当に必要なときだけで、平日から平日への夜は起こさない、という決まりもセットで決めた。
- **CloudShell：** ブラウザ上でawsコマンドが使えるので、ローカルに何も置かない構成にできるかもしれない案。調べてみると、ブラウザだけでも `aws` コマンド自体は叩ける。ただし認証はコンソールにログイン中の本人のIAMをそのまま継承するので、muse-ec2 のような絞った別ユーザーとして動かせない。ラッパー設計の要であるユーザー分離も再現できない。何より、CloudShell は本人のブラウザの中にしかなく、Muse が SSH で届く場所にない。よって没。

### 結論：踏み台PCと、起こす係のPi

踏み台PCとして、**sabusabu** を使う。会社の払い下げで手に入れたノートPCだ。昼間と作業中はつけっぱなし、夜間は切って、必要なときは常時起動のRaspberry Pi 3B+からWoLで起こす。

| 項目 | 内容 |
| --- | --- |
| CPU | Intel Core i3-7100U |
| メモリ | 16GB DDR4 |
| OS | Arch Linux |
| 形状 | ノートPC |
| 消費電力 | アイドル時、マシン全体で2〜4W程度（推測。CPUのみ1〜3Wはbtopの表示値で、負荷や画面の状態で変動する）。仮に24時間つけっぱなしでも月約1.4〜2.9kWh、電気代は月数十円オーダー（実際は夜間オフ） |

重い計算は一切させず、やっているのは「Museの指示を受けて、権限を絞ったIAM経由でawsコマンドを実行する」ことだけだ。

### 構築の手順

1. **接続：** Muse が「SSHさせたい」と言ったので、Tailscaleに参加させるリンクを発行し、人間が参加させた。
2. **ACL：** Tailscale側で、Museの端末の到達範囲を sabusabu だけに絞った（後からPiを追加したときも、到達範囲はsabusabuとPiだけに絞り直した）。同じネットワークには自宅サーバ群や自分のスマホもいるので、ここを絞るのが先だ。
3. **パッケージ導入のラッパー：** 公式リポジトリの指名パッケージだけを入れる専用ヘルパー（`/usr/local/bin/muse-install`、root所有・755）を用意し、素の `sudo` は渡していない。引数は正規表現 `^[a-zA-Z0-9][a-zA-Z0-9@._+-]*$` で検証してから `pacman -S --needed --noconfirm` を叩く作りだ。先頭が英数字でなければならないので、`--config`、`--hookdir`、`--root`、`--dbpath` のようなハイフン始まりのオプションは、そもそも引数として通らない。`--root=/tmp` や `-Syyu` が「bad name」で弾かれることは実測済みだ。パッケージのインストールスクリプトはrootで動くので、「公式リポジトリの指名パッケージだけ」という境界そのものが安全条件になる。
4. **AWS CLIの導入と専用ユーザの作成：**

```bash
sudo pacman -S aws-cli-v2
sudo useradd -m awsrunner
sudo chmod 700 /home/awsrunner
sudo -u awsrunner -H aws configure
```

5. **awsコマンドのラッパー：** Museには `aws` を直接叩かせず、次のラッパー経由でだけ実行させる。rootの所有、権限は755（Museが書き換えられない）にしてある。

```bash
#!/bin/bash
set -euo pipefail
export HOME=/home/awsrunner

if [[ "${1:-}" == "sts" && "${2:-}" == "get-caller-identity" && $# -eq 2 ]]; then
  :
elif [[ "${1:-}" == "ec2" ]]; then
  :
elif [[ "${1:-}" == "ssm" ]]; then
  case "${2:-}" in
    send-command|get-command-invocation|list-command-invocations|describe-instance-information) : ;;
    *) echo "denied: ssm ${2:-}" >&2; exit 1 ;;
  esac
else
  echo "denied: only 'ec2', 'ssm (limited)' and 'sts get-caller-identity'" >&2; exit 1
fi

for a in "$@"; do
  case "$a" in
    *file://*|*fileb://*|--endpoint-url*|--profile*|--ca-bundle*|--cli-input-*|--no-verify-ssl|--debug)
      echo "denied option: $a" >&2; exit 1 ;;
  esac
done

exec /usr/bin/aws --region us-east-1 "$@"
```

6. **sudoers：** Muse のユーザーが実行できるのは、2本のラッパーだけだ。`sudo -l` で見える許可は次の2行だけで、他には何もない。

```
muse ALL=(awsrunner) NOPASSWD: /usr/local/bin/muse-aws
muse ALL=(root) NOPASSWD: /usr/local/bin/muse-install
```

Muse は `sudo -u awsrunner /usr/local/bin/muse-aws ec2 ...` の形で叩く。ここで大事なのは、`SETENV` タグを付けないことと、`env_keep` に `AWS_*` を足していないことだ（どちらも実機で確認済み）。AWS CLI は `AWS_ENDPOINT_URL` や `AWS_PROFILE`、`AWS_CA_BUNDLE` といった環境変数でも挙動が変わるので、ラッパーでオプションを弾いても、環境変数が素通りすると意味がなくなる。

### ラッパーの考え方：許可リスト方式

- **使えるのは&#32;`ec2`、限定した&#32;`ssm`&#32;4操作、`sts get-caller-identity`&#32;だけ。** それ以外のサブコマンドは最初に弾く（拒否リストではなく許可リスト）。SSMは当初入れていなかったが、借りたインスタンスへSSHなしでコマンドを送る必要が出たため、2026-12-14に `send-command`、`get-command-invocation`、`list-command-invocations`、`describe-instance-information` の4つだけを足した。
- **SSMの&#32;`send-command`&#32;は重さが違う。** これは対象インスタンス上で任意のコマンドを実行できる操作なので、EC2の起動・停止と同列には扱えない。足すなら、対象インスタンスを絞るIAM側の設計とセットで考えるべきで、3章のDeny積み上げとは別に詰める余地が残っている。
- **危険なオプションは名前で弾く。**
    - `file://` / `fileb://`：ファイルの中身を引数に流し込む経路を塞ぐ
    - `--endpoint-url`：別のエンドポイントに向けさせない
    - `--profile`：別の認証情報に切り替えさせない
    - `--ca-bundle` / `--no-verify-ssl`：通信の検証を弱めさせない
    - `--cli-input-*`：JSON/YAMLで一括入力させて、引数チェックをすり抜けさせない
    - `--debug`：出力が増えて、秘匿情報が混ざるのを避ける
- **ホームは700。** Museのユーザが `awsrunner` の認証情報を直接読めないようにしてある。ラッパー経由でしか使えない、というのが肝だ。
- なお、末尾の `--region us-east-1` はデフォルト指定で、後ろの引数で `--region` を渡せば上書きできることは実測済みだ（ap-northeast-1 は通り、eu-west-1 は explicit deny で弾かれた）。届く範囲は3章のIAM側リージョンDenyが担保しているので、実害は許可済み2リージョン間の切替まで、という整理だ。

振り返ると、この環境構築そのものが段階的な権限設計だった。到達範囲を絞り、実行できるものを2本のラッパーに絞り、認証情報を別のユーザーの家に隔離する。「AIに足場を用意する」ことが、そのまま「AIにどこまで触らせるか」の設計になっていた。

### 3層の守り

| 層 | 何で守るか |
| --- | --- |
| ネットワーク | Tailscale ACL（到達範囲はsabusabuと、WoL送信だけのPi） |
| OS | 専用ユーザ（awsrunner）とラッパー |
| AWS | 絞ったIAM（3章） |

1本目の「頭脳・手足・人間」と同じ3層構造だが、こちらは「AIにどこまで触らせるか」の3層だ。

### コラム：長時間つけっぱなしの踏み台PC、何を選ぶか

Museに `aws` コマンドを叩かせる踏み台PCは、長時間つけっぱなしになる（うちでは夜間は切り、PiからWoLで起こす）。性能はほとんど要らないので、選ぶ基準は **性能ではなく、アイドル時の消費電力と安定性** だと考えている。

**おすすめの結論**

- **新品なら：** N100かN150
- **中古なら：** 会社落ちPCの第6〜第7世代のU付きCPU（Linuxで使う前提）
- **中古をすすめる理由：** Windows 11の公式要件を満たさない機種が多く、会社の入れ替えで安く流れている。それでいて踏み台として使うには十分な性能があり、アイドル消費電力も低く収まりやすいからだ。

**本命：U付きCPUの6〜7世代のノート/小型機（中古）**

- 私のsabusabu（Core i3-7100U）がまさにこれで、CPUだけなら1〜3Wだった（btopの表示値）。マシン全体でもアイドル2〜4W程度という推測で、実測値ではない。もともと負荷や画面の状態で変動する数字なので、桁が合っていれば十分だと思っている。
- Uは低消費電力向けのモバイル用CPUで、常時起動と相性がいい。会社の払い下げ品なら安く流れている。
- タワー型は避けたほうがいい。他人の実測では、デスクトップのOptiPlex 7050がアイドルで28W、古いタワー型サーバーは80Wとされている。同じ世代でも、形状でここまで変わる。
- 中古なので、ファンのほこり、SSDの状態、ノートの場合はバッテリーの劣化を確認する。常時AC接続で使うなら、外せるバッテリーは外す、外せないなら充電上限を設定する、などの対策が要る。
- 古い世代はBIOS更新が止まっていることがある。ネットワークにつなぐなら、その点は理解した上で使う。
- Win11に非対応なので安い、ということは、裏を返すとWindowsで使いたい人には向かない。ここで紹介するのは、Linuxで踏み台として使う前提だ。

**新品なら：N150（N100の後継）**

- N100はEコア4つ（4コア/4スレッド）でTDP 6W。N150はその後継で、同じ電力枠で6〜10%速いとされている。
- 保証があり、手間が少ないのが利点だ。
- ただし、アイドル消費電力は **機種で倍近く変わる**。他人の実測では、自宅サーバー用途で5〜6W、ファンレス機のレビューでは10.5〜12Wだった。TDPの数字は実消費と直結しないので、買う前にレビューの実測値を確認する。

**選び方の軸**

| 軸 | 見るもの |
| --- | --- |
| アイドル消費電力 | 同じ機種のレビューでの実測値（TDPは参考程度） |
| 形状 | ノート型・小型機・ミニPC。タワー型は避ける |
| 安定性 | 冷却、メモリ増設・SSD換装の可否、Linuxの対応状況 |
| 状態（中古） | ファン、SSD、バッテリー、BIOS更新の有無 |

※ コラム内の消費電力の数字は他人の実測値（参考値）で、自分の環境での実測ではない。出典：

- https://dev.to/selfhostingsh/intel-n100-mini-pc-the-self-hosters-best-friend-3mcf
- https://servethehome.com/fanless-intel-n100-firewall-and-virtualization-appliance-review/4
- https://www.cnx-software.com/2024/05/04/intel-processor-n95-vs-n97-vs-n100-vs-core-i3-n305-benchmarks-comparison/

## 5. GPUクォータの現実

権限と足場ができても、GPUインスタンスはすぐには立たない。EC2にはサービスクォータがあり、G系インスタンスは「Running On-Demand G and VT instances」の vCPU 数で上限が管理されている。新規アカウントの初期値は実質ゼロに近く、まず増枠申請が要る。

申請したのは us-east-1 と ap-northeast-1 の2リージョン（3章のリージョンDenyと対応している）。それぞれ 16 vCPU を申請して、返ってきた承認は両リージョンとも **8 vCPU** だった。半分である。ただし 8 vCPU あれば、g5.xlarge（4 vCPU）か g5.2xlarge（8 vCPU）のどちらか1台は立つので、ベンチ用途なら当面は足りる、という判断をした。

その後、g5.2xlarge（8 vCPU）と g6e.xlarge（4 vCPU）を同時に立てて Qwen3-32B の比較をしたくなり、16 vCPU へ再申請した（計算上は 12 vCPU でも足りる）。用途と計画を説明して進捗確認のフォローアップも入れた結果、2026-12-14に16 vCPUへの引き上げが承認された。申請から承認まで、結局それなりの日数がかかった。

クォータは「申請すれば通る手続き」ではなく「用途を説明して交渉するもの」に近い。ここも人間の仕事である。

## 6. 実践：g5.xlargeで環境を建てさせる

設計が済んだら、あとは Muse に建てさせる。分担はこうだった。

- **Muse がやった：** ラッパー経由での g5.xlarge の起動、同日の g5.2xlarge の起動、起動後の確認（450GBのローカルNVMe、A10G の搭載確認）まで。
- **人間がやった：** クォータ申請と再申請、インスタンスの停止判断と実行。

つまずいた点も実話として残しておく。

1. **最初のテスト起動は、キーペア未設定で SSH 不可のままだった。** 起動は成功するが入れない、という一番間抜けな失敗。鍵は先に用意する。
2. **DryRun の時点でガードレールの動作が見えた。** 許可外の g5.12xlarge は DryRun で拒否され、許可済みの g5.xlarge は DryRun OK。対象外リージョン（eu-west-1）は明示 deny で弾かれた。設計した Deny が机上のものではなく実際に効いている、と起動前に確認できたのは大きかった。
3. **DLAMI の罠。** これは次の 6.5 章にまとめた。

ベンチ対象は Qwen3-32B の Q4\_K\_M（GGUF、約19.8GB、全層GPUオフロード）。結果は7章に置く。

なお g5.2xlarge の方は、ベンチ完了後に本人が止めた（3章で書いた通り、追跡側がしばらく「起動中」と誤認していたのはご愛嬌）。

## 6.5 環境構築の実測

GPUインスタンスが立っても、環境構築で普通に詰まる。詰まったのは Deep Learning AMI（DLAMI、Ubuntu 22.04）の中身だった。

- **ルートボリュームは約73GBしかない。** しかも `/usr/local` に CUDA ツールキットが4世代分入っていて、そのままでは満杯になる。未使用の世代を消すと約31GB空く。
- **llama.cpp の公式プリビルドが動かない。** 公式のビルド済みバイナリは glibc 2.38 前提で、DLAMI の Ubuntu 22.04 は glibc 2.35。よってソースビルド必須になる。
- **ビルドはアーキテクチャを絞る。** A10G は sm\_86 なので `-DCMAKE_CUDA_ARCHITECTURES=86` を指定する。全アーキ向けに焼くと、低速なvCPUでは数時間コースになる。
- **EBS ルートからのモデルロードが遅い。** 19.8GB の GGUF を EBS ルートから mmap ロードすると約18分かかった（単純平均にすると約18MB/s。mmap ロードなので、逐次読みの平均値ではない。ロード中に見えた読み速度の瞬間値は 37MB/s 程度だったが、「平均37MB/s」とは書けない）。

対して g5.2xlarge には 450GB のローカル NVMe（インスタンスストア）がある。モデルとビルドを NVMe に置いたら、CUDA 世代の掃除からビルド、モデルのダウンロード、ベンチまで一式が約20分で終わった。読みの速さが、そのまま人間の待ち時間になる。

## 7. 実測：コストと時間

測ったモデルは両方とも Qwen3-32B Q4\_K\_M、全層GPUオフロード。llama.cpp のベンチ結果はこうなった。

| インスタンス | pp512（tok/s） | tg128（tok/s） | 料金 |
| --- | --- | --- | --- |
| g5.xlarge（A10G） | 858.65 ± 75.35 | 23.75 ± 0.02 | 約 $1.006/h |
| g5.2xlarge（A10G） | 1096.87 ± 19.72 | 23.87 ± 0.00 | $1.212/h |

pp512（プロンプト処理）は vCPU が倍の 2xlarge で約28%伸びたが、tg128（生成）はほぼ横ばい。生成側はGPU律速で、CPUを盛っても伸びない、という当たり前の結果が数字で確認できた。g5.2xlarge のベンチ全体は、モデルロード込みで 52.3 秒だった（EBS ロードの約18分とは別物）。

コスト感はこうだ。g5.xlarge のベンチは約2.2時間回して約 $2.2。g5.2xlarge はセットアップ一式約20分で済むので、時間単価は少し高くても総額では大差ない。合計 $180 分のクレジットに対して、確定済みの使用金額 $1.03 にこのベンチ分が積み上がった程度だ。予算は結局$20/月（3章）で、この規模のベンチなら通知が鳴る前に終わる。

1本目の Colab（A100 80GB を抽選で借りる運用）と比べると、性格が違う。Colab は「当たればデカいが、当たるかは運」。AWS は「単価は地味だが、申請と設計さえ済ませれば、いつでも同じ環境が立つ」。再現性が要るベンチでは、後者のほうが精神衛生がいい。

## まとめ：AIに任せるなら、設計は人間がやる

今回の実践から、AIにクラウドを触らせる前に人間が見るべき点を5つにまとめる。

1. **権限：** AI専用のIAMを分ける。管理者権限をそのまま渡さない。Deny で「やってはいけないこと」を先に塞ぎ、作成時以外の操作（変更・拡張・起動）まで DryRun で実地検証する。
2. **キー：** アクセスキーはAIに見せない。別ユーザーの所有にして、ラッパー経由でのみ使わせる。
3. **課金：** 有料化の前提を甘く見ない。Budgets に予算アラート（結局$20/月にした）を置き、クレジットを含めるかどうかの判定基準まで確認する。止め忘れ対策は仕組みと運用の両方で見る。
4. **クォータ：** GPUは申請しないと立たない。欲しい構成から逆算して、早めに申請する。
5. **足場：** AIがコマンドを叩く Linux の足場が要る。到達範囲（ACL）と実行範囲（ラッパー）を絞った上で、自分の管理下に置く。夜間に切るなら、起こす係（うちではWoL送信だけのRaspberry Pi）にも同じ絞り込みが要る。

「無料のはずが有料になった」ことも含めて、これが借りる側のリアルだったと思う。AIに任せる範囲が広がるほど、人間の仕事は減るのではなく、設計と判断に寄っていく。Human Edition v1.0 から v2.0.8 への更新内容は、結局そこだった。

> ちなみにこの記事を書いている最中、AWS が「IAM エージェント／ワークロードアイデンティティ」をプレビューとして出した。エージェントやワークロードに SPIFFE 形式の固有アイデンティティを持たせ、STS が短命の認証情報を発行する、というものだ。ロールが「何ができるか」を決めるのは変わらず、アイデンティティが「どのエージェントが呼んだか」を CloudTrail に残せるようになる、という設計思想。対象は今のところ EKS（Pod Identity 経由）と Bedrock AgentCore の Runtime／Gateway だけ。
>
> つまり、俺が muse-ec2 で手作りした「エージェントに固有のアイデンティティを持たせる」という方向性は、AWS 公式も同じ方向を向いていた、という答え合わせになった。ただし今すぐ置き換えられるものではない。プレビューは EKS／AgentCore のアテステーションが前提で、sabusabu のような素の Linux ホストの上で SSH 経由で動く CLI エージェントには、まだそのままの形では使えない。だから今は手作りのガードレール＋ラッパー＋awsrunner 分離が現実解で、公式機能が広がったらそのときに乗り換えを検討する、という位置づけになる。

## 付録：再現手順の要点

1. IAM ユーザーを人間用と AI 用に分け、AI 用には EC2 の Allow と、本記事3章の Deny ポリシーを付ける。
2. 踏み台にする Linux マシンを用意し、Tailscale 等で到達範囲を絞る（ACL で AI の端末から踏み台だけに届くようにする）。夜間に踏み台を切るなら、同じセグメントにWoL送信だけをする常時起動の小型機（Raspberry Pi等）を置き、その到達範囲も絞る。
3. 認証情報を持つ専用 OS ユーザー（awsrunner）を作り、ホームを 700 にして `aws configure` する。
4. ラッパースクリプトを root 所有・755 で置き、AI のユーザーは sudoers でその2本のラッパー（aws用とパッケージ導入用）だけを実行できるようにする。`SETENV` は付けず、`env_keep` に `AWS_*` も足さない。パッケージ導入は、引数を正規表現で検証して指名パッケージだけ入れる専用ヘルパーに絞る。
5. GPU を使うなら、使うリージョンで G and VT クォータの増枠を先に申請する。
6. 起動前に `--dry-run` で、許可タイプが通り、許可外タイプと対象外リージョンが弾かれることを確認してから本起動する。

※ アカウントID、アクセスキー、接続情報などの固有情報は本記事には載せていない。再現する場合は各自の環境に読み替えてほしい。