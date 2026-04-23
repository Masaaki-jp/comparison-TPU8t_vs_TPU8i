# Google TPU 8t vs TPU 8i: Interactive Architecture Analysis

2026年4月の「Google Cloud Next '26」で発表された第8世代TPU（TPU 8t / 8i）に関する技術分析と、アーキテクチャの比較をまとめたリポジトリです。エージェンティックAI時代に求められる「学習」と「推論」の分岐について、ハードウェアレベルの最適化を考察します。

---

## 🚀 概要：第8世代TPUのパラダイムシフト

Googleは第8世代において、従来の「万能型」から脱却し、特定のワークロードに特化した2種類のシリコン・アーキテクチャを導入しました。

- **TPU 8t (Training / "Sunfish"):** 大規模基盤モデルの学習に特化した計算の原動力。
- **TPU 8i (Inference / "Zebrafish"):** リアルタイム推論とエージェンティックAIに最適化されたエンジン。

---

## 📊 技術仕様比較 (Technical Specifications)

| 特徴 | TPU 8t (Training) | TPU 8i (Inference) |
| :--- | :--- | :--- |
| **開発コード名** | Sunfish | Zebrafish |
| **主な用途** | 大規模モデルの事前学習・微調整 | リアルタイム推論・エージェント実行 |
| **演算性能** | 12.6 PFLOPs (FP4) | 10.0 PFLOPs (FP8) |
| **メモリ (HBM)** | 216 GB (6,528 GB/s) | 288 GB (8,601 GB/s) |
| **オンチップ SRAM** | - | 384 MB (前世代比3倍) |
| **特化エンジン** | **SparseCore** (疎データ処理) | **CAE** (集団通信アクセラレータ) |
| **ネットワーク** | 3D トーラス | **Boardfly** (Dragonfly型) |

---

## 🛠 主要アーキテクチャの解説

### 1. TPU 8t: 学習スループットの極大化
* **SparseCore:** エンベディングのルックアップ等の不規則なメモリアクセスを専用処理。MXU（行列乗算ユニット）を純粋な計算に集中させます。
* **グッドプット (Goodput) 97%超:** 光回線交換（OCS）技術により、数千チップ規模の学習でも障害リンクを自動回避し、ダウンタイムを最小化。
* **FP4サポート:** ネイティブな4ビット量子化により、計算密度を実質的に倍増。

### 2. TPU 8i: 推論レイテンシの打破
* **CAE (Collectives Acceleration Engine):** チップ間の同期オーバーヘッドをハードウェアレベルで排除。MoE（混合エキスパート）モデルの動的ルーティングを高速化。
* **Boardflyトポロジ:** ネットワーク階層をフラット化。最大ホップ数を削減し、テールレイテンシ（遅延のばらつき）を最小限に抑制。
* **メモリの壁を打破:** 384MBの巨大なオンチップSRAMにより、KVキャッシュをダイ上に保持。

---

## 🌐 AI Hypercomputer インフラストラクチャ

第8世代TPUは、単なるチップではなく統合システムとして設計されています。

* **Axion CPU:** Armベースの独自CPUにより、ホストプロセッサのボトルネックを解消。
* **Virgo Network:** 光スイッチングを活用し、最大100万個のTPUをシームレスにリンクする惑星規模のファブリック。
* **第4世代液冷技術:** TSMC 2nmプロセスの高い計算密度を支える高度な熱管理システム。

---

## 🥷 著者について
**伊藤正章 (Masaaki Ito)**
サバイバルDXクリエイター / Hack Ninja。
「低スペックPCからでも最先端クラウドを武器にする」を掲げ、GCP教育やIT実践術を発信中。

* **Official Website:** [a-ninja.com](https://a-ninja.com/)
* **note:** [Survival DX Articles](https://note.com/masa_cloud)
* **YouTube:** [@hack-ninja](https://youtube.com/@hack-ninja)
* **GitHub:** [Masaaki-jp](https://github.com/Masaaki-jp/)

---

## 📚 参考文献
* Google Cloud Blog: "Gen 8 TPUs: Two chips for the agentic era" (2026-04-22)
* MLPerf Inference v6.0 Benchmarks

---
*Disclaimer: 本リポジトリの内容は、公開された技術資料に基づく分析であり、実際のパフォーマンスはワークロードや設定によって異なる場合があります。*
