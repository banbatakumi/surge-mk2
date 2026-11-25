# カメラで道を見る（line_trace）

!!! summary "要点"
    - 前方カメラの画像から**白線**を見つけ、それを**地面の座標**に直してから Pure Pursuit で追うモードです。学習は使いません。
    - 同じ考え方（学習なしの単純な画像処理）で、地図を使う走行の**矢印信号**も読みます。
    - 以前あった「走れる床」をセグメンテーションで見つけるモード（`ftg_cam`・`cam_centerline`）は、2026-11-20 に削除しました。カメラの取付位置が低く、使い物にならなかったためです（[下記](#カメラの取付高さという壁)）。

!!! info "【実機確認】（動作）"
    対象: [`line_perception_node.py`][line-py]・[`line_trace.py`][line-trace-py]・[`arrow_signal_node.py`][arrow-py]。確認した版: 上位 `8ee583b`（2026-11-20）。

## しくみ

```mermaid
flowchart LR
  C["前方カメラ<br/>160° 魚眼"] --> L["白線の検出<br/>（明るく無彩色・細い）"]
  L --> IPM["魚眼の補正と<br/>地面への逆投影（IPM）"] --> M3["line_trace"]
  C --> A["矢印信号の検出<br/>（色のしきい値と形）"] --> R["地図を使う走行の<br/>経路の切り替え"]
```

- **IPM（逆透視変換）**は、画像の中の位置を「床の上のどこか」に直す変換です。魚眼レンズの歪みを校正値で補正してから、カメラの高さと向きを使って床の座標に投影します。
- 判断（どこへ向かうか）は、すべて走行モードの側に書いてあります。認識のノードは「事実」を作るだけです。

### ライントレース

白線は「明るく、色が薄い（無彩色）」という単純な特徴で見つかるので、**学習済みのモデルを使いません**。
画面の下寄り（近く）と中央寄り（遠く）の 2 つの帯で白線の位置を求め、床の座標に直した点を Pure Pursuit の目標にします。

!!! bug "毛布や段ボールを白線と間違えた"
    実車で、帯の中に毛布・カーテン・段ボールのような大きく明るい面があると、白線ではなくそちらに引っ張られました。
    白線は数 cm 幅で**細い**ので、行ごとに幅が広すぎる明るい領域を除いてから位置を求めるようにしました。

白線を見失ったら**止まります**。コースアウトの方が、止まるよりずっと危険だからです。
このモードは障害物を避けません。白線の上をたどるだけの最小構成です。

### 矢印信号を読む

地図を使う走行では、大会のルールにある**矢印信号（電光掲示板）**を前方カメラで読み、経路を切り替えます（[地図を作って走る](map-driving.md)）。
ここでも学習は使わず、**色のしきい値と形のモーメント**で左・右・中央を見分けます。

シミュレータはカメラの画像を作らないので、学習用のデータは実物を撮るしかありません。
一方で表示は「3 種類の矢印 × 薄い色 3 系統」という閉じた問題なので、古典的な処理で足りる、という判断です。決められた色に入らない点灯は無視し、今の経路のまま走ります。

## 設計の詳細

### カメラの取付高さという壁

カメラは車体の低い位置にあり、IPM で遠くの床の位置を求めると、**高さのわずかな誤差が奥行きの大きな誤差**になります。
実車で「奥行きを掴むのが難しい」と分かったことが、IPM を通さずに画像から直接経路を学ぶ[模倣学習（カメラ E2E）](imitation.md)を作った理由です。

以前は、自分で教えたセグメンテーションのモデル（MobileNetV3-Small が土台）で画素ごとに「走れる床か」を出し、IPM で占有格子にしてから、
擬似 LiDAR として [Follow the Gap](lidar-reactive.md#follow-the-gap) に渡すモード（`ftg_cam`）と、走れる回廊の中心線を追うモード（`cam_centerline`）がありました。
正解のマスクは SAM（Segment Anything）を使う半自動のツールで作っていました。
2026-11-20 に、学習の道具（`ml_cam/`）・認識のノード（`cam_perception_node`）・両モードをまとめて削除しました。上位の `PROGRESS.md` の理由は「カメラが低く使い物にならないため」です。
カメラを使う走行は、画像から直接学ぶ方式（[模倣学習](imitation.md)・[E2E 融合](e2e-fusion.md)・[ステレオ E2E](stereo-e2e.md)）に絞られています。

<div class="sg-next" markdown>
<div markdown>
隣のしくみへ

- [模倣学習（カメラ E2E）](imitation.md)
- [ステレオ E2E](stereo-e2e.md)
- [LiDAR で空いている方向へ](lidar-reactive.md)
</div>
<div markdown>
さらに深く

- [センサ（カメラの配置と校正）](../../hardware/sensors.md)
- [経路追従と速度指令](../tracking.md)
</div>
</div>

[line-py]: https://github.com/banbatakumi/AutonomousCar_RasPi/blob/master/surge_mk2/raspi/nodes/line_perception_node.py
[line-trace-py]: https://github.com/banbatakumi/AutonomousCar_RasPi/blob/master/surge_mk2/raspi/auto/line_trace.py
[arrow-py]: https://github.com/banbatakumi/AutonomousCar_RasPi/blob/master/surge_mk2/raspi/nodes/arrow_signal_node.py
