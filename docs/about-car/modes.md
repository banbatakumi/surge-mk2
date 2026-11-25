# 走らせ方の一覧

!!! summary "要点"
    - SURGE Mark.2 は、**10 種類以上の自動運転の方式**を GUI から切り替えて走らせられます。
    - 大きく分けると、**LiDAR で空いている方向を探す**・**カメラで道を見る**・**学習した方策で走る**・**地図を作って周回する**・**人や目的地に合わせる**の 5 系統です。
    - どの方式も、センサの入力・車への指令・安全機構は共通です。方式ごとの違いは「指令の作り方」だけです。


## 5 つの系統

| 系統 | 方式 | 使うセンサ | 地図 |
|---|---|---|---|
| **[LiDAR で空いている方向を探す](../autonomy/modes/lidar-reactive.md)** | Follow the Gap、Disparity Extender、Disparity Pursuit | LiDAR | 不要 |
| **[カメラで道を見る](../autonomy/modes/camera.md)** | 白線のライントレース | カメラ | 不要 |
| **学習した方策で走る**（[模倣学習](../autonomy/modes/imitation.md)・[強化学習](../autonomy/modes/reinforcement.md)・[E2E 融合](../autonomy/modes/e2e-fusion.md)・[ステレオ E2E](../autonomy/modes/stereo-e2e.md)） | カメラ画像から学ぶ模倣学習（カメラ E2E）、シミュレータで強化学習した方策（LiDAR E2E）、点群と画像から経路点を学ぶ E2E 融合、LiDAR を使わず左右の画像と視差から経路点を学ぶステレオ E2E | カメラ／LiDAR | 不要 |
| **[地図を作って周回する](../autonomy/modes/map-driving.md)** | 地図を作り、道路のつながりから経路を選んで周回する。分岐のあるコースにも対応 | LiDAR ＋ IMU ＋ 車速 | **作る** |
| **人や目的地に合わせる**（[対象を追う](../autonomy/modes/follow.md)・[駐車する](../autonomy/modes/park.md)） | 映像上で選んだ対象との距離を保って追う、指定した位置と向きに駐車する | カメラ ＋ LiDAR／LiDAR | 不要／局所のみ |

一覧の id・入力・パラメータは [走行モード](../autonomy/modes/index.md#一覧) にあります。

## 「地図なし」と「地図あり」の違い

- **地図なしの方式**は、そのときに見えているものだけで判断します。地図を作る手間がなく、初めての場所でもすぐ走れます。
- **地図ありの方式**は、最初に地図を作り、コース全体を見渡して**走行ラインと速度**を計算します。路面のグリップは走りながら学習し、速度に反映します。

→ [地図と自己位置推定](../autonomy/mapping.md)、[レーシングライン](../autonomy/raceline.md)

## 方式を足すのは簡単

新しい方式は、決まった形（`Planner`）に沿ったファイルを 1 つ書き、一覧に 1 行足すだけで加えられます。
パラメータを宣言すれば、GUI のスライダは自動で作られます（[走行モード](../autonomy/modes/index.md#planner-の約束)）。

## どこまで確かめたか

方式ごとに、実機で確かめたものと、シミュレータで確かめたものがあります。区別は [検証状況](../development/status.md) にまとめています。

---

**出典**: `raspi/auto/registry.py` の `PLANNERS`（[走行モード](../autonomy/modes/index.md) の一覧）、`PROTOPEDIA.md`。
