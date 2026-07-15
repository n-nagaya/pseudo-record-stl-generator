# Pseudo Record Generator

ブラウザだけで動く、擬似レコード用STLジェネレータです。

## 使い方
1. `index.html` をChrome / Edge / Safariで開く
2. 外径、溝ピッチ、溝幅、深さ、変調条件を設定
3. 「プレビュー更新」
4. 「STLを書き出す」
5. Formlabs PreFormへ読み込み、向き・サポート・レジン条件を設定

## 生成モデル
- 円盤状基板
- 外周マージンと内周マージンを個別設定
- アルキメデス螺旋状の溝
- 溝中心線に横方向の正弦変調
- 単一周波数、チャープ、段階周波数、無変調
- V溝、丸溝、矩形溝

## 出力時の検証
- 溝領域、円盤外周・中心穴との干渉、溝深さと基板厚を検証し、破綻する条件ではSTL出力を停止
- 溝幅・変調振幅に対するピッチ不足を警告
- 変調1周期あたりの円周方向サンプル数が8点未満の場合に警告
- チャープと段階周波数は局所cycles/revを積分した連続位相で生成
- 各角度断面へ溝肩・溝底を明示的に挿入する適応メッシュで、スライス時にも連続する溝を生成
- バイナリSTLへ三角形を直接書き込み、中間の巨大な三角形配列を保持しない

## 実験上の注意
- `cycles/rev × rpm / 60` が概算刺激周波数
- 初期造形では溝幅0.4 mm以上、深さ0.15 mm以上を推奨
- 高周波パターンはSTL分割数が不足すると再現されない
- 人体への長時間装着や高速回転には安全評価が必要

## 実レコードの参考寸法

以下は市販レコードやマスタリング工程のおおよその参考値です。実際の溝ピッチ・幅・深さは、収録時間、音量、周波数成分、カッティング方式によって変化します。

| 項目 | 参考値 |
| --- | ---: |
| 12インチ盤の直径 | 約300 mm |
| 10インチ盤の直径 | 約250 mm |
| 7インチ盤の直径 | 約170〜175 mm |
| 通常の中心穴径 | 約7.2 mm |
| 7インチ盤の大穴 | 約38 mm |
| 12インチLPの最外記録半径 | 約146.05 mm |
| 12インチLPの最内記録半径 | 約60.33 mm |
| 平均的な溝ピッチ | 約0.08〜0.13 mm/rev |
| 一般的な溝幅 | 約0.04〜0.05 mm |
| 溝深さ | 数十 µm程度。最大約0.04 mmの例がある |
| 水平変調振幅 | 一般音源で約0.02 mm、低音の強い音源で約0.07 mmの製造例 |
| 垂直変調振幅 | 約0.005〜0.01 mmの製造例 |

AESの技術論文では、12インチLPの記録半径を外側146.05 mm、内側60.325 mmとし、片面22.5分の例から平均溝ピッチを約0.115 mmと見積もっています。歴史的な試験盤には200〜320 grooves/inch、すなわち約0.127〜0.079 mm/revの条件があります。プレス工場TAKTの製造目安では、一般音源の溝幅40 µm、水平振幅20 µm、垂直振幅10 µmが例示されています。

参考資料：

- [AES: Sizes and Shapes That Matter](https://www.aes.org/e-lib/download.cfm/22236.pdf?ID=22236)
- [Library of Congress: Preservation and Storage of Sound Recordings](https://tile.loc.gov/storage-services/master/mbrs/recording_preservation/manuals/REPORT--Preservation%20and%20Storage%20of%20Sound%20Recordings%20%28Lemcoe%2C%20M.M.%29%20%281957%29.pdf)
- [TAKT Direct: Recommended Value Specification for Vinyl Mastering](https://www.takt-direct.com/templates-faq/)
- [Stamper Discs: The physical attributes of a stamper](https://www.stamperdiscs.com/?p=4004)

本ツールの初期値（溝幅0.45 mm、深さ0.22 mm、ピッチ0.8 mm/rev）は実レコードより大幅に拡大されています。これは音声再生用の実寸複製ではなく、3Dプリンターで形状を残しやすくするための試験片向け設定です。

## 現在の試作環境

- プリンター：Bambu Lab A1 mini（熱溶解積層方式）
- 標準ノズル：0.4 mm
- 最大造形寸法：180 × 180 × 180 mm

A1 miniは0.2 mmノズルにも対応しています。細い溝を比較する場合は0.2 mmノズルが有利と考えられますが、造形結果は積層ピッチ、線幅、速度、材料、スライサー設定にも左右されます。まず0.4 mmノズルで拡大溝を試し、必要に応じて0.2 mmノズルと寸法を比較してください。

機体仕様：[Bambu Lab A1 mini公式仕様](https://jp.store.bambulab.com/products/a1-mini)

## 内周マージンの定義
本ツールでは、中心穴の縁から溝開始位置までを内周マージンとします。12インチLPでは約57 mmですが、多くはラベル・リードアウト領域です。
