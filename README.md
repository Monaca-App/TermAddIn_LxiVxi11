<img src="images/Monaca_store.png" align="right" width="130" alt="Monaca Mascot" />

# TermAddIn_LxiVxi11 - LAN（LXI）VXI-11 / ONC RPC 通信エクステンション

👉 [← TermAddIn 統合本体に戻る](https://github.com/Monaca-App/TermAddIn)  
👉 [← Monaca アプリ工房（トップ）に戻る](https://github.com/Monaca-App/store)

---

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-blue.svg)](https://www.microsoft.com/)
[![Excel](https://img.shields.io/badge/Excel-2016%20%2F%202019%20%2F%202021%20%2F%20M365-green.svg)](https://www.microsoft.com/excel)
[![Framework](https://img.shields.io/badge/.NET%20Framework-4.8-purple.svg)](https://dotnet.microsoft.com/)
[![Architecture](https://img.shields.io/badge/Architecture-TermAddIn%20Extension-orange.svg)]()
[![Status](https://img.shields.io/badge/Status-Planning%20(Phase%202)-yellow.svg)]()

## 📖 概要

**TermAddIn_LxiVxi11** は、Excel 総合通信アドイン **TermAddIn** 上で動作する **LAN（LXI）計測器向け VXI-11（ONC RPC / XDR）通信専用エクステンション（`TermAnalysis.LxiVxi11`）** です。

LXI Core 規格の必須プロトコルである **VXI-11** を Pure C#（`.NET Framework 4.8` 標準 `TcpClient`）で完全実装しており、NI-VISA や Keysight IO Libraries なしで Portmapper（TCP `111`）ポート解決・XDR 送受信・GPIB 互換の帯域外制御（ステータスバイト読取・デバイスクリア・トリガ・排他ロック）を実行できます。

また、サブアドレス指定（例: `gpib0,22`）により、 **LAN / GPIB ゲートウェイ（Keysight E5810A/B 等）経由でのレガシー GPIB 計測器（非 SCPI 機器含む）制御** にも対応します。

> [!NOTE]
> **提供ステータスおよび利用前提（企画中・Phase 2 リリース予定）**  
> 本エクステンションは現在 **企画・設計段階（Phase 2 実装予定）** であり、[TermAddIn 本体](https://github.com/Monaca-App/TermAddIn) 上で動作する選択購入型の独立エクステンションとして提供予定です。  
> 予定価格は **`TermAddIn_LxiVxi11` 個別ライセンス（一括 ¥49,000 / 月額 ¥4,400 / 週額 ¥1,500・税別・予定）** を想定しています（ライセンス未配置時は 10 分間の期間限定試用モードで動作予定）。

---

## ✨ 主な機能・特徴

1. **VISA レス Pure C# による VXI-11（ONC RPC / XDR）完全実装**
   * RFC 5531（ONC RPC Record Marking）および RFC 4506（XDR 4 バイト境界）を標準 `.NET` のみで実装。Portmapper（TCP `111`、`GETPORT`）による `DEVICE_CORE` ポート解決から `create_link` / `device_write` / `device_read`（END フラグ判定）/ `destroy_link` まで完結します。
2. **GPIB 互換の帯域外制御（STB・Clear・Trigger・Lock）**
   * 長時間測定中でも通信ブロックを起こさずにステータスバイトを取得できる **`LxiVxi11_ReadStb`**（GPIB シリアルポール相当）、プロトコルレベルの **`LxiVxi11_Clear`** / **`LxiVxi11_Trigger`** 、および複数クライアント競合を防ぐ **`LxiVxi11_Lock`** を搭載します。
3. **LAN / GPIB ゲートウェイ経由のレガシー計測器制御に対応**
   * サブアドレス（既定 `inst0`、ゲートウェイ時は `gpib0,22` 等）を指定でき、単独受信（`LxiVxi11_Receive`）＋共通受信ワークバッファ連携（`Set_Data`）により、非 SCPI 独自コマンド体系の計測器も [GpibAddIn](https://github.com/Monaca-App/GpibAddIn) と同じ設計思想でそのまま移植できます。
4. **mDNS 自動発見・LXI XML 識別・バイナリブロック解析・Web UI 起動を標準同梱**
   * 共通基盤 `TermAnalysis.Lxi.Core`（無償同梱）により、`_vxi-11._tcp.local` の自動検出、LXI XML 識別、IEEE 488.2 バイナリブロック取得、および機器 Web UI 起動を標準利用できます。
5. **生成 AI プロンプト ＆ `TermEmulator` 仮想 VXI-11 スレーブ連携**
   * 計測器仕様書 PDF からのコマンド定義 CSV 自動生成 AI プロンプトを標準同梱予定です。また **[TermEmulator](https://github.com/Monaca-App/TermEmulator)** の `LxiVxi11` 仮想スレーブ（`TermAddIn_LxiVxi11.License` 相互共用）により、実機なしで VXI-11 通信・帯域外制御を検証できます。

---

## 🔌 提供予定コマンド一覧（`LxiVxi11_*`）

| コマンド名 | 主な役割・用途 |
| :--- | :--- |
| **`LxiVxi11_Open`** | ライセンス検証後、Portmapper 解決・`create_link` で指定 IP・サブアドレス（例: `inst0`, `gpib0,22`）へ接続 |
| **`LxiVxi11_Close`** | `destroy_link` を送信し、VXI-11 セッションを正常切断・解放 |
| **`LxiVxi11_Mode`** | タイムアウト・ロックタイムアウト・送信終端設定等を動的変更 |
| **`LxiVxi11_Send`** | `device_write` によるコマンド文字列の非同期送信（変数展開対応） |
| **`LxiVxi11_Receive`** | `device_read` による単独受信（結果セルおよび共通受信ワークバッファへ格納） |
| **`LxiVxi11_Query`** | 送信＋受信を一括実行し、結果セル・共通ワークバッファ・指定変数へ格納 |
| **`LxiVxi11_ReadBlock`** | IEEE 488.2 バイナリブロック（波形・画面データ等）を受信・ファイル保存 |
| **`LxiVxi11_Clear`** | RPC `device_clear` による機器入出力バッファ・状態のクリア |
| **`LxiVxi11_ReadStb`** | RPC `device_readstb` による帯域外ステータスバイト（STB）読取 |
| **`LxiVxi11_Trigger`** | RPC `device_trigger` によるプロトコルレベル計測トリガ送出 |
| **`LxiVxi11_Lock`** | RPC `device_lock` / `device_unlock` による排他・共有ロック制御 |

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

| カテゴリ | エクステンション | 主な対象プロトコル・用途 | 予定価格（税別・一括） | ページ |
| :---: | :--- | :--- | :---: | :---: |
| **基本通信 ①** | **`TermAddIn_LxiRaw`** | SCPI Raw Socket (`5025`) ＋ バイナリブロック転送 | ¥32,000 | [詳細を見る](https://github.com/Monaca-App/TermAddIn_LxiRaw) |
| **基本通信 ②** | **`TermAddIn_LxiVxi11`** *(本ページ)* | VXI-11 (ONC RPC / `111`) ＋ 帯域外 STB・Clear・Trigger・Lock | ¥49,000 | 本ページ |
| **基本通信 ③** | **`TermAddIn_LxiHiSlip`** | HiSLIP (`4880` / 2ch) ＋ LXI 1.6 TLS 2.0 高速波形転送 | ¥49,000 | [詳細を見る](https://github.com/Monaca-App/TermAddIn_LxiHiSlip) |
| **LXI 拡張 ①** | **`TermAddIn_LxiEvent`** | LXI Event Messaging (UDP `5044` / TCP) ＆ Event Logs | ¥32,000 | [詳細を見る](https://github.com/Monaca-App/TermAddIn_LxiEvent) |
| **LXI 拡張 ②** | **`TermAddIn_LxiSync`** | IEEE 1588 PTPv2 時刻同期監視 ＆ Wired Trigger Bus (WTB) | ¥49,000 | [詳細を見る](https://github.com/Monaca-App/TermAddIn_LxiSync) |
| **運用拡張 ③** | **`TermAddIn_LxiMulti`** | 複数 LXI 計測器の同時セッション・エイリアス管理・並列クエリ | ¥32,000 | [詳細を見る](https://github.com/Monaca-App/TermAddIn_LxiMulti) |

---

## 💳 ライセンス・予定価格プラン（TermAddIn_LxiVxi11）

> [!NOTE]
> **リリース準備中（予定価格）**  
> 本エクステンションは Phase 2 として開発予定です。以下は設計検討段階の予定価格（税別）であり、正式リリース時にインストーラーおよびオンライン決済リンクを公開します。

| プラン | 予定価格（税別） | ステータス |
| :--- | :---: | :---: |
| **一括購入（買い切りライセンス）**<br>無期限で永続利用できるライセンスです。 | **¥49,000** | 準備中（Phase 2 予定） |
| **月額サブスクリプション**<br>月単位で利用できる定期プランです。 | **¥4,400** / 月 | 準備中（Phase 2 予定） |
| **週額サブスクリプション**<br>短期評価や単発テスト向けのプランです。 | **¥1,500** / 週 | 準備中（Phase 2 予定） |

* ※ **ライセンスファイル名（予定）**: `TermAddIn_LxiVxi11.License`
* ※ **配置先**: `%USERPROFILE%\Desktop\Monaca\TermAddIn_LxiVxi11.License`（`TermEmulator` 対応仮想スレーブと相互共用可能）
* ※ **ライセンス形態**: 1 ユーザー / 1 PC（ノードロック方式：`PC名` および `ログインユーザー名` に紐づけ）

---

## 📄 ライセンス & サポート

* **開発元**: [Monaca アプリ工房 (Monaca App Store)](https://github.com/Monaca-App/store)
* **親プロジェクト**: [TermAddIn](https://github.com/Monaca-App/TermAddIn)
* **Copyright**: Copyright (C) Monaca App Store 2026 All rights reserved.
* **お問い合わせ**: 不具合報告や機能要望は、GitHub の Issue までお気軽にお寄せください。
