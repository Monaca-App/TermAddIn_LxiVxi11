<img src="images/Monaca_store.png" align="right" width="130" alt="Monaca Mascot" />

# TermAddIn_LxiVxi11 - LAN（LXI）VXI-11 / ONC RPC 通信エクステンション

👉 [← TermAddIn 統合本体に戻る](https://github.com/Monaca-App/TermAddIn)  
👉 [← Monaca アプリ工房（トップ）に戻る](https://github.com/Monaca-App/store)

---

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-blue.svg)](https://www.microsoft.com/)
[![Excel](https://img.shields.io/badge/Excel-2016%20%2F%202019%20%2F%202021%20%2F%20M365-green.svg)](https://www.microsoft.com/excel)
[![Framework](https://img.shields.io/badge/.NET%20Framework-4.8-purple.svg)](https://dotnet.microsoft.com/)
[![Architecture](https://img.shields.io/badge/Architecture-TermAddIn%20Extension-orange.svg)]()
[![Status](https://img.shields.io/badge/Status-Released-brightgreen.svg)]()

## 📖 概要

**TermAddIn_LxiVxi11** は、Excel 総合通信アドイン **TermAddIn** 上で動作する **LAN（LXI）計測器向け VXI-11（ONC RPC / XDR）通信専用エクステンション（`TermAnalysis.LxiVxi11`）** です。

LXI Core 規格の必須プロトコルである **VXI-11** を Pure C#（`.NET Framework 4.8` 標準 `TcpClient`）で完全実装しており、NI-VISA や Keysight IO Libraries なしで Portmapper（TCP `111`）ポート解決・XDR 送受信・GPIB 互換の帯域外制御（ステータスバイト読取・デバイスクリア・トリガ・排他ロック）を実行できます。

また、サブアドレス指定（例: `gpib0,22`）により、 **LAN / GPIB ゲートウェイ（Keysight E5810A/B 等）経由でのレガシー GPIB 計測器（非 SCPI 機器含む）制御** にも対応します。

> [!NOTE]
> **提供ステータスおよび利用前提（実装済み・リリース版）**  
> 本エクステンションは [TermAddIn 本体](https://github.com/Monaca-App/TermAddIn) 上で動作する選択購入型の独立エクステンションとして提供しています。  
> ライセンスは **`TermAddIn_LxiVxi11` 個別ライセンス（一括 ¥49,000 / 月額 ¥4,400 / 週額 ¥1,500・税別）** です（ライセンス未配置時は 10 分間の期間限定試用モードで動作します）。

---

## ✨ 主な機能・特徴

1. **VISA レス Pure C# による VXI-11（ONC RPC / XDR）完全実装**
   * RFC 5531（ONC RPC Record Marking）および RFC 4506（XDR 4 バイト境界）を標準 `.NET` のみで実装。Portmapper（TCP `111`、`GETPORT`）による `DEVICE_CORE` ポート解決から `create_link` / `device_write` / `device_read`（END フラグ判定）/ `destroy_link` まで完結します。
2. **GPIB 互換の帯域外制御（STB・Clear・Trigger・Lock）**
   * 長時間測定中でも通信ブロックを起こさずにステータスバイトを取得できる **`LxiVxi11_ReadStb`** （GPIB シリアルポール相当）、プロトコルレベルの **`LxiVxi11_Clear`** / **`LxiVxi11_Trigger`** 、および複数クライアント競合を防ぐ **`LxiVxi11_Lock`** を搭載します。
3. **LAN / GPIB ゲートウェイ経由のレガシー計測器制御に対応**
   * サブアドレス（既定 `inst0`、ゲートウェイ時は `gpib0,22` 等）を指定でき、単独受信（`LxiVxi11_Receive`）＋共通受信ワークバッファ連携（`Set_Data`）により、非 SCPI 独自コマンド体系の計測器も [GpibAddIn](https://github.com/Monaca-App/GpibAddIn) と同じ設計思想でそのまま移植できます。
4. **IPv4 / IPv6 デュアルスタック ＆ 共通基盤 `TermAnalysis.Lxi.Core` 標準同梱**
   * 共通基盤 `TermAnalysis.Lxi.Core`（無償同梱）により、IEEE 488.2 バイナリブロック解析、IPv4 / IPv6 統一プロパティ UI、およびセッション管理機能を標準利用できます。
5. **生成 AI プロンプト ＆ `TermEmulator` 仮想スレーブ連携**
   * 計測器仕様書 PDF からのコマンド定義 CSV 自動生成 **生成 AI プロンプト（`*_prompt.md`）** に加え、 **サンプル CSV（`*.csv`）・ActiveX ボタン付き Excel サンプルブック（`*.xlsx`）・TermEmulator 用プロファイル（`*.temu.xml`）の 4 点セット（全 5 機種）** を標準同梱しています。 **[TermEmulator](https://github.com/Monaca-App/TermEmulator)** の `LxiVxi11` 仮想スレーブ（`TermAddIn_LxiVxi11.License` 相互共用）により、実機なしで基本 SCPI 応答を検証できます。

---

## 🖥️ GUI 画面の構成と操作方法

TermAddIn メイン画面の **[通信モード(M)]** で **$(System.Collections.Hashtable.Mode)** を選択し、 **[通信ポート(C)] ➔ [プロパティ(P)]** を開くと、本エクステンション専用の **「LXI VXI-11」タブ** が表示されます。

![TermAddIn_LxiVxi11 通信設定画面](https://github.com/Monaca-App/TermAddIn/raw/main/Manual/LxiVxi11/images/term_properties_lxivxi11.svg)

* **VXI-11（ONC RPC）接続設定**: 計測器の IP アドレス（IPv4 / IPv6 対応）、ポートマッパー（既定 `111`）、デバイス名（例: `inst0`）、および排他ロック・タイムアウトを設定します。
* **GPIB 互換操作**: `ReadStb`・`Trigger`・`Clear` 等の IEEE-488.2 相当操作の既定条件を画面から一括設定できます。
* **詳細マニュアル**: 各設定項目の詳細および TermEmulator 仮想機器連携手順は、 **[LxiVxi11 アドイン取扱説明書](https://github.com/Monaca-App/TermAddIn/blob/main/Manual/LxiVxi11/LxiVxi11取扱説明書.Md)** を参照してください。

---
## 🔌 提供コマンド一覧（`LxiVxi11_*`）

| コマンド名 | 主な役割・用途 |
| :--- | :--- |
| **`LxiVxi11_Open`** | ライセンス検証後、Portmapper 解決・`create_link` で指定 IP・サブアドレス（例: `inst0`, `gpib0,22`）へ接続 |
| **`LxiVxi11_Close`** | `destroy_link` を送信し、VXI-11 セッションを正常切断・解放 |
| **`LxiVxi11_Mode`** | 送信終端記号・通信タイムアウト時間等を動的変更 |
| **`LxiVxi11_Send`** | `device_write` によるコマンド文字列の非同期送信（変数展開対応） |
| **`LxiVxi11_Receive`** | `device_read` による単独受信（結果セルおよび共通受信ワークバッファへ格納） |
| **`LxiVxi11_Query`** | 送信＋受信を一括実行し、結果セル・共通ワークバッファ・指定変数へ格納 |
| **`LxiVxi11_ReadBlock`** | IEEE 488.2 バイナリブロック（波形・画面データ等）を受信・ファイル保存 |
| **`LxiVxi11_Clear`** | RPC `device_clear` による機器入出力バッファ・状態のクリア |
| **`LxiVxi11_ReadStb`** | RPC `device_readstb` による帯域外ステータスバイト（STB）読取 |
| **`LxiVxi11_Trigger`** | RPC `device_trigger` によるプロトコルレベル計測トリガ送出 |
| **`LxiVxi11_Lock`** | RPC `device_lock` / `device_unlock` による排他・共有ロック制御 |

---

## 📦 同梱サンプル資材（`Sample/LxiVxi11/`）

実機なしで即座に動作確認できる **4 点セット（Shift-JIS CSV マクロ・ActiveX ボタン付き Excel ブック・TermEmulator プロファイル・AI 自動生成プロンプト）** を全 5 機種分、および生成手順をまとめた指示書を **`Sample/LxiVxi11/`** に同梱しています（インストール時は `C:\Program Files (x86)\Monaca_App_Store\Monaca Sample\LxiVxi11\` へ配置されます）。

| 対象機種 | サンプルマクロ（CSV） | Excel サンプルブック | TermEmulator プロファイル | AI 自動生成プロンプト |
| :--- | :--- | :--- | :--- | :--- |
| **Keysight 34461A** （Truevolt DMM） | [`Keysight_34461A.csv`](./Sample/LxiVxi11/Keysight_34461A.csv) | [`Keysight_34461A.xlsx`](./Sample/LxiVxi11/Keysight_34461A.xlsx) | [`Keysight_34461A.temu.xml`](./Sample/LxiVxi11/Keysight_34461A.temu.xml) | [`Keysight_34461A_prompt.md`](./Sample/LxiVxi11/Keysight_34461A_prompt.md) |
| **Keysight E5810B + 3458A** （LAN/GPIB GW＋8.5 桁 DMM） | [`Keysight_E5810B_3458A.csv`](./Sample/LxiVxi11/Keysight_E5810B_3458A.csv) | [`Keysight_E5810B_3458A.xlsx`](./Sample/LxiVxi11/Keysight_E5810B_3458A.xlsx) | [`Keysight_E5810B_3458A.temu.xml`](./Sample/LxiVxi11/Keysight_E5810B_3458A.temu.xml) | [`Keysight_E5810B_3458A_prompt.md`](./Sample/LxiVxi11/Keysight_E5810B_3458A_prompt.md) |
| **R&S SMB100B** （RF 信号発生器） | [`RS_SMB100B.csv`](./Sample/LxiVxi11/RS_SMB100B.csv) | [`RS_SMB100B.xlsx`](./Sample/LxiVxi11/RS_SMB100B.xlsx) | [`RS_SMB100B.temu.xml`](./Sample/LxiVxi11/RS_SMB100B.temu.xml) | [`RS_SMB100B_prompt.md`](./Sample/LxiVxi11/RS_SMB100B_prompt.md) |
| **Tektronix 4 Series MSO** （オシロスコープ） | [`Tek_MSO4.csv`](./Sample/LxiVxi11/Tek_MSO4.csv) | [`Tek_MSO4.xlsx`](./Sample/LxiVxi11/Tek_MSO4.xlsx) | [`Tek_MSO4.temu.xml`](./Sample/LxiVxi11/Tek_MSO4.temu.xml) | [`Tek_MSO4_prompt.md`](./Sample/LxiVxi11/Tek_MSO4_prompt.md) |
| **横河計測 DLM3000** （オシロスコープ） | [`Yoko_DLM3000.csv`](./Sample/LxiVxi11/Yoko_DLM3000.csv) | [`Yoko_DLM3000.xlsx`](./Sample/LxiVxi11/Yoko_DLM3000.xlsx) | [`Yoko_DLM3000.temu.xml`](./Sample/LxiVxi11/Yoko_DLM3000.temu.xml) | [`Yoko_DLM3000_prompt.md`](./Sample/LxiVxi11/Yoko_DLM3000_prompt.md) |

* **AI 自動生成共通指示書**: [`Sample/LxiVxi11/指示書.txt`](./Sample/LxiVxi11/指示書.txt)

---

## 💻 動作環境・システム要件

| 項目 | システム要件 |
| :--- | :--- |
| **OS** | Windows 10 / Windows 11 (64bit / 32bit) |
| **対応 Excel** | Microsoft Excel 2016 / 2019 / 2021 / Microsoft 365 (デスクトップ版 32bit / 64bit) |
| **必須アドイン** | [TermAddIn](https://github.com/Monaca-App/TermAddIn) (Excel VSTO アドイン) |
| **ランタイム** | .NET Framework 4.8 / Visual Studio 2010 Tools for Office Runtime（※ NI-VISA / Bonjour 不要） |
| **インターフェース** | Ethernet (TCP/IP / IPv4・IPv6 デュアルスタック対応、Auto-IP 直結対応) |
| **対応プロトコル** | VXI-11 (ONC RPC / RFC 5531 / XDR / Portmapper TCP `111`)、mDNS (UDP `5353`)、LXI XML Identification |

---

## 🔗 LAN（LXI 規格）独立エクステンション・ラインナップ

| カテゴリ | エクステンション | 主な対象プロトコル・用途 | 価格（税別・一括） | ページ |
| :---: | :--- | :--- | :---: | :---: |
| **基本通信 ①** | **`TermAddIn_LxiRaw`** | SCPI Raw Socket (`5025`) ＋ バイナリブロック転送 | ¥32,000 | [詳細を見る](https://github.com/Monaca-App/TermAddIn_LxiRaw) |
| **基本通信 ②** | **`TermAddIn_LxiVxi11`** *(本ページ)* | VXI-11 (ONC RPC / `111`) ＋ 帯域外 STB・Clear・Trigger・Lock | ¥49,000 | 本ページ |
| **基本通信 ③** | **`TermAddIn_LxiHiSlip`** | HiSLIP (`4880` / 2ch) ＋ LXI 1.6 TLS 2.0 高速波形転送 | ¥49,000 | [詳細を見る](https://github.com/Monaca-App/TermAddIn_LxiHiSlip) |
| **LXI 拡張 ①** | **`TermAddIn_LxiEvent`** | LXI Event Messaging (UDP `5044`) ＆ Event Logs | ¥32,000 | [詳細を見る](https://github.com/Monaca-App/TermAddIn_LxiEvent) |
| **LXI 拡張 ②** | **`TermAddIn_LxiSync`** | IEEE 1588 PTPv2 時刻同期監視 ＆ Wired Trigger Bus (WTB) | ¥49,000 | [詳細を見る](https://github.com/Monaca-App/TermAddIn_LxiSync) |
| **運用拡張 ③** | **`TermAddIn_LxiMulti`** | 複数 LXI 計測器の同時セッション・エイリアス管理・並列クエリ | ¥32,000 | [詳細を見る](https://github.com/Monaca-App/TermAddIn_LxiMulti) |

---

## 💳 ライセンス・価格プラン（TermAddIn_LxiVxi11）

| プラン | 価格（税別） | ステータス |
| :--- | :---: | :---: |
| **一括購入（買い切りライセンス）**<br>無期限で永続利用できるライセンスです。 | **¥49,000** | 提供中 |
| **月額サブスクリプション**<br>月単位で利用できる定期プランです。 | **¥4,400** / 月 | 提供中 |
| **週額サブスクリプション**<br>短期評価や単発テスト向けのプランです。 | **¥1,500** / 週 | 提供中 |

* ※ **ライセンスファイル名**: `TermAddIn_LxiVxi11.License`
* ※ **配置先**: `%USERPROFILE%\Desktop\Monaca\License\TermAddIn_LxiVxi11.License`（または `%USERPROFILE%\Desktop\Monaca\TermAddIn_LxiVxi11.License`、`TermEmulator` 対応仮想スレーブと相互共用可能）
* ※ **ライセンス形態**: 1 ユーザー / 1 PC（ノードロック方式：`PC名` および `ログインユーザー名` に紐づけ）

---

## 📄 ライセンス & サポート

* **開発元**: [Monaca アプリ工房 (Monaca App Store)](https://github.com/Monaca-App/store)
* **親プロジェクト**: [TermAddIn](https://github.com/Monaca-App/TermAddIn)
* **Copyright**: Copyright (C) Monaca App Store 2026 All rights reserved.
* **お問い合わせ**: 不具合報告や機能要望は、GitHub の Issue までお気軽にお寄せください。
