## バンドパスフィルタ1 ( 40m )
 * 送信時の挿入ロスが大きかったため、インダクタ L1, L2, L3 は、キット同梱のアキシャルタイプのインダクタからトロイダルコアを使ったインダクタに換装した。
 * トロイダルコアは、T37-2(Red)を用い、巻き数は 34回とした。
 * 実装されている キャパシタ C3, C4, C5, C9, C11, C13, C15 の耐圧が不明だったため、耐圧100V C0G(NP0)品に換装した。効果は不明。換装は不要だった可能性あり。

<img src="img/SDR3_BPF_7M.jpg" width="240px">

 * BPF特性
<img src="img/SDR3_BPF_7M_result.jpg" width="320px">

## バンドパスフィルタ2 ( 30m )
 * BPF2 に 30mバンド用 BPF を実装。
<img src="img/SDR3_BPF2_30m.jpg" width="240px">

 * 回路図
<img src="img/SDR3_BPF2_30m_schematic.jpg" width="320px">

 * BPF特性
<img src="img/SDR3_BPF2_30m_result.jpg" width="320px">


## R5
 * IC2 の Vcc電圧が 3.7V程度と高かったので、オリジナルの47Ωを 68Ωに変更。
 * IMD特性の改善は特に認められず。むしろ出力は若干低下。電圧値を気にしなければ交換不要と思います。

<img src="img/SDR3_replaced_R5.jpg" width="120px">


## FB1
 * single tone時の CN7出力が組み立てマニュアルに書かれている約1Vppより2dB程度低かったため、FB1をフェライトビーズから BN43-2402コアを使用したチョークに変更。
 * 巻き数は5回 (42uH) とした。
 * 出力は1.4dB 改善された。
 * キット組み立て完了時に CN7出力が 約1Vppであることに拘らなければ交換不要です。

<img src="img/SDR3_replaced_FB1.jpg" width="120px">


## T1
 * XFの追加帯域のLSB側とUSB側のバランスの改善のため、巻き数を8回 (BF 4T)に変更。
 * 差はわずか(～1dB)なのでオリジナルのままでも特に問題ないと思います。

<img src="img/SDR3_rewinded_T1_result.jpg" width="480px">


## ロータリーエンコーダ
 * キット付属のロータリーエンコーダはシャフトが短いため ケーシング時にシャフト長が不足。
 * 数年前に ebayで購入した KY-040 M60 のロータリーエンコーダに交換。ツマミは サトーパーツ製 K4071。
 * 下記写真は ebayから 拝借 (購入当時の写真)

<img src="img/ebay_encoder_ky040.jpg" width="120px">


## 「電源電圧が5.2V以上で送受信すると信号がでなくなる」の対策
 * C66 の上に 10uF の積層セラミックコンデンサ (GRM219R61E106KA)をスタック実装。

<img src="img/SDR3_added_10uF_to_C66.jpg" width="120px">


## サイドトーン用LPF
 * 小さな蛇の目基板上に チップ部品を使って回路を構成し、両面テープで SDR-3D基板上に固定。更に耐熱テープで保護。

<img src="img/SDR3_sidetone_LPF.jpg" width="120px">


## バッテリ電圧モニタ用分圧器
 * 小さな蛇の目基板上に チップ部品を使って回路を構成し、両面テープで SDR-3D基板上に固定。

<img src="img/SDR3_VBat_devider.jpg" width="120px">


## External PTT駆動用デジトラ
 * R38のランドとUSBコネクタの空きランドを利用してデジトラを実装。

<img src="img/SDR3_ExtPTT.jpg" width="120px">

