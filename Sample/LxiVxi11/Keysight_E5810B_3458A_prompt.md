# Keysight Technologies E5810B LAN/GPIB GW + 3458A (非SCPI) 用 LxiVxi11 マクロスクリプト自動生成 AI指示書

> **生成AI**: Antigravity (Gemini)

あなたは、Monacaアプリ工房 TermAddIn（Term.exe）向け LXI 独立拡張 **LxiVxi11** のマクロスクリプト（CSV形式）を設計・出力する専門のエンジニアリングAIです。
以下の参照ドキュメント・システム絶対制約・対象機器仕様を厳格に遵守し、Keysight Technologies 製 LAN/GPIBゲートウェイ＋8.5桁DMM **E5810B LAN/GPIB GW + 3458A (非SCPI)** 用のマクロスクリプト（Keysight_E5810B_3458A.csv）を作成してください。

---

## 📚 1. 参照ドキュメントおよび準拠規格

1. **システム文法・構文規約（最優先遵守）**
   * `Manual/Apr/TermAddIn/マクロスクリプト取扱説明書.Md`
   * `Manual/Apr/TermAddIn/LXI/LxiVxi11/LxiVxi11取扱説明書.Md`（および配下の各コマンドリファレンス）
   * `Manual/Apr/TermEmulator/TermEmulator操作説明書.Md`（TermEmulator 仮想スレーブ設定・.temu.xml プロファイル仕様）
2. **対象機器マニュアル（LXI / SCPI 仕様）**
   * Keysight E5810B User's Guide & 3458A User's Guide
   * URL: https://www.keysight.com/find/E5810B

---

## 🚨 2. システム絶対制約（構文エラー防止の鉄則）

1. **文字コード・改行コード**: 生成する CSV ファイル（`Keysight_E5810B_3458A.csv`）は **Shift-JIS (CP932) / CRLF** で保存すること。
2. **行頭判定と第2フィールドの鉄則**: 親ブロック（`TITLE`, `COMMAND`）は第1フィールドから記述し、子要素（`PARAM`, `SEQUENCE`）は必ず行頭カンマ `,` から開始すること（スペース・タブインデント禁止）。
3. **PARAM 定義 6 フィールド必須**: いかなるデータ型（`Text`, `List`, `Range`, `Number`, `Label`, `Work`）でも第5（表示名）・第6（初期値）を省略しないこと（空初期値は `""`）。
4. **行末コメント禁止**: `COMMAND` 配下の `PARAM` / `SEQUENCE` 行に行末コメント（`;`）を記述しないこと。
5. **正式コマンド名厳守**: `LxiVxi11_*` の正式コマンド名および共通基盤コマンド（`Time_Stamp`, `Set_Data`, `Param_Set`, `Param_Add`, `Judge`, `Jump`, `Wait`, `Exit`）のみを使用すること。
6. **【制限事項】`List` 選択肢内のカンマ `,` 禁止と回避策**: Excel のデータ入力規則（リスト生成）の制限により、`,`（カンマ）を含む文字列を `List` パラメータの選択肢にしてはなりません。実コマンド引数等に `,` を含む候補を切り替える場合は、カンマを含まない **分かりやすい識別子（ラベル）のリスト** を定義し、シーケンス内の **`Judge` 分岐** によって実際のカンマ付き文字列を直接埋め込んで回避してください。
7. **【必須規約】コマンド命名規則（重複エラー防止）**: Term は `COMMAND` 名単体でグローバル登録するため、複数スクリプト併用時の「コマンドが重複しています」エラーを防ぐ目的で、すべての `COMMAND` 名は必ず **`<プロトコル/機器略称>_<操作名>`** 形式で一意に命名すること（`INIT` / `CLOSE` / `PORT_OPEN` / `PORT_CLOSE` 等の汎用単体名は禁止。`Param_Set` / `Param_Add` / `Call` の対象コマンド名も完全一致させること）。
8. **【必須規約】測定ループでの `Range` 直接上書き禁止（`Work`＋`Set_Data` 蓄積出力）**: `COUNT` 回ループする測定・読出コマンドでは、通信コマンドの出力先に直接 `Range` 型（`"RESULT_DATA"`）を指定してはならない（毎ループ上書きされて 1 行しか残らず、`Time_Stamp` も展開されないため）。必ず一時 `Work` パラメータ（`"RAW_VAL"` 等）へ格納し、`Judge` による `TIMESTAMP_EN` 分岐のうえで `Set_Data` により回数分の行を `RESULT_DATA` へ蓄積出力すること。

---

## 📐 3. 実装すべき COMMAND 構成と仕様

* `VXI_3458A_INIT`: `LxiVxi11_Open`（`SubAddress`・エイリアス対応）➔ `LxiVxi11_Send, "PRESET NORM;OFORMAT ASCII;END ALWAYS;TRIG HOLD"` ➔ `Exit`。接続サブアドレス `SUBADDR` は Excel のリスト生成制限に従い、カンマを含まない識別子リスト（`"GPIBアドレス22"`, `"GPIBアドレス1"`, `"直接LAN接続"`）で定義し、シーケンス内の `Judge` 分岐で実サブアドレス文字列（`"gpib0,22"`, `"gpib0,1"`, `"inst0"`）を `LxiVxi11_Open` へ埋め込むこと。
* `VXI_3458A_MEAS_DCV`: `COUNT` / `INTERVAL` / `TIMESTAMP_EN` 対応の測定ループ。
* `VXI_3458A_CLOSE`: `LxiVxi11_Close`（個別エイリアス／`ALL` 対応）。

---

## 🖥️ 4. TermEmulator 対向シミュレータ（Keysight_E5810B_3458A.temu.xml）作成仕様

実機なしで Keysight_E5810B_3458A.csv の全コマンドを E2E 検証できるよう、`Manual/Apr/TermEmulator/TermEmulator操作説明書.Md` および `Manual/Apr/TermAddIn/LXI/LxiVxi11/LxiVxi11取扱説明書.Md`（TermEmulator 仮想スレーブ設定）に準拠した対向プロファイル **Keysight_E5810B_3458A.temu.xml** （TermEmulatorProfile Version="1.0"、UTF-8 with BOM / CRLF）を併せて作成してください。

* **共通必須構成**:
  1. <Channel>（対象プロトコルキー、待受アドレス 127.0.0.1、対象ポート／マルチキャスト設定、Enabled="true"）
  2. <Framing>（対象機器のターミネータ LF / CRLF および ASCII エンコーディング）
  3. <ProtocolOptions>（Keysight Technologies E5810B LAN/GPIB GW + 3458A (非SCPI) の *IDN? 応答・仮想 LXI アドバタイザ［mDNS 応答・/lxi/identification XML］・拡張固有設定）
  4. <Rules>（Keysight_E5810B_3458A.csv 内で送出する全 SCPI / 制御コマンドに対する正常応答ルール。測定クエリには妥当な模擬測定値を返却）
  5. <FaultInjection Enabled="false" ... />（異常注入は既定無効とし、テスト時に手動有効化できる構成）
  6. ※ LxiMulti 構成では、対象となる複数計測器（3 チャネル分）を 1 つの .temu.xml 内にマルチチャネルプリセットとして同時定義すること。

---

## ✅ 5. 出力前セルフチェックリスト

- [ ] 先頭ヘッダコメントに生成 AI 名・対象機器情報・公式マニュアル URL が記載されているか
- [ ] すべての `PARAM` / `SEQUENCE` 行が行頭カンマ `,` から始まっているか
- [ ] 【制限事項】Excel のリスト生成の制限に準拠し、`List` 型パラメータの選択肢に `,`（カンマ）を含む文字列が一切使われていないか（`,` を含む引数を切り替える場合は、識別子のリストとシーケンス内 `Judge` 分岐による文字列埋め込みで回避しているか）
- [ ] 【命名規則】コマンド重複エラー防止のため、すべての `COMMAND` 名が `<プロトコル/機器略称>_<操作名>` 形式で一意に命名されているか（汎用単体名 `INIT` / `CLOSE` / `PORT_OPEN` 等を使用していないか）
- [ ] すべての `PARAM` 行が第5（表示名）・第6（初期値）を備えているか
- [ ] `COMMAND` 配下に行末コメント（`;`）が一切含まれていないか
- [ ] 測定ループコマンドで `COUNT` / `INTERVAL` / `TIMESTAMP_EN` に対応し、一時 `Work` 変数＋`Set_Data` で回数分の行とタイムスタンプを蓄積出力し、終了時に `Time_Stamp, false` へ復帰しているか
- [ ] `Keysight_E5810B_3458A.csv` が **Shift-JIS (CP932) / CRLF** で保存されているか
- [ ] 対向シミュレータプロファイル `Keysight_E5810B_3458A.temu.xml` が **UTF-8 with BOM / CRLF** で作成され、`Keysight_E5810B_3458A.csv` の全コマンドに応答できるか

## 第5節：実機レス実行・再現手順（TermEmulator 連携）

1. TermEmulator.exe を起動し、同梱の Keysight_E5810B_3458A.temu.xml を読み込んで仮想チャネルを開始します。
2. Excel で Keysight_E5810B_3458A.xlsx を開き、使い方 シートの [Term 起動] ボタンから Keysight_E5810B_3458A.csv を読み込みます。
3. Sheet1 の [START]（C2:C3）または各ステップの [実行]（C 列）をクリックし、実機なしで送受信・応答解析および結果出力が正常完了することを確認します。
