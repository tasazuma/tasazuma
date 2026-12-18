# 浅妻 利明 / Toshiaki Asazuma (`crelua`)

**曖昧なアイデアや要求を整理し、実際に動く仕組みとして形にすることで、その価値と実現可能性を検証するエンジニアです。**

1998年から25年以上、Webシステムの企画・要件定義・設計・開発・運用に携わってきました。
要件やドキュメントが揃っていない状況で、要求・制約・未決事項を整理し、実装や検証ができる課題に分解する仕事を得意としています。

現在は個人事業（屋号：`crelua`）として、Java / Spring Boot・TypeScriptを中心とした設計・開発支援とあわせ、**人間とAIがそれぞれの能力を活かし、継続的に協業できる仕組みの設計・実践・検証**に取り組んでいます。

---

## 🤝 こんな方とつながりたいです

| | |
|---|---|
| 💼 **お仕事を相談したい方** | 要件整理・方式検討、AI導入・開発プロセス改善、AIワークフロー／ハーネス設計、プロトタイプ・PoC、既存システムの解析・性能改善など → [連絡先](#-contact--links) |
| 🚀 **ex-dayに関心のある方** | 開発だけでなく、地域情報の提供や企画など、さまざまな関わり方を歓迎します → [ex-day](https://github.com/ex-day) |
| 🤖 **AIとの協業について話したい方** | 人間とAIの役割分担、コンテキスト設計、エージェントの実行管理、品質評価、協業プロセスの改善などについて情報交換しましょう |

---

## 🤖 Human-AI Collaboration Engineering ― 人間とAIの協業設計

AIそのものの能力だけに依存するのではなく、**人間とAIが協業する仕組みそのものをエンジニアリングすること**を目指し、以下の3つを軸に実践・検証しています。

- **壁打ちと意思決定（Collaboration）**: AIとの対話で目的・要求・制約・選択肢を整理し、結論だけでなく判断の背景や理由も知識として蓄積・共有します。
- **ミニマムループ（Minimum Loop）**: 作業を「1責務1PR」などの独立した単位に分解し、実行・評価・修正の役割を分離して安定した実行プロセスを構築します。
- **改善ループ（Improvement Loop）**: レビュー指摘・再試行・実行時間・コストなどの実績を分析し、知識・SKILL・コンテキスト・ツールを継続的に改善します。

```mermaid
flowchart LR
    H["人間 × AI<br/>壁打ち・意思決定"] --> ML

    subgraph ML["ミニマムループ (1責務1PR)"]
        direction LR
        E["実行"] --> R["評価"]
        R -->|修正| E
    end

    ML --> D["成果物確認"]
    ML -->|実績| I["改善ループ<br/>分析・改善"]
    I --> K["知識・SKILL・<br/>dec-log"]
    K -.-> H
    K -.-> E
```

- **設計の軸**: 定型処理のプログラム化 / 特定モデル・ツールへの依存隔離 / 最小権限とセキュリティ境界の明確化

> **探索は人間とAIで行い、確立した知識は仕組みに変え、そこで生まれた余力を次の探索に投入する。**

---

## 🛠 主な個人プロジェクト

### `ex-day` ― いつもの一日に、ちょっとした発見を
[Website](https://ex-day.com) / [GitHub](https://github.com/ex-day)

ユーザー投稿の体験知をもとに、スキマ時間の過ごし方や「ちょっと寄り道してみよう」と思える体験を対話形式で提案するローカル体験レコメンドサービスです。
- PostgreSQL / PostGIS / pgvector を活用したデータ・検索設計
- 意思決定ログ（`dec-log`）による判断の背景・理由の蓄積と、却下案の蒸し返し抑制

### `agent-runner` ― AIエージェント実行基盤（公開準備中）
複数のAIエージェントを活用した開発ワークフローの自動化と、協業方法を検証するための Go 製実行基盤です。
- タスクキューによる実行・状態管理と、AIツール／モデルの違いを吸収する抽象化インターフェース
- SKILL駆動の標準化、「1責務1PR」の実装・レビュー・修正ループと実績分析

### `dock` ― 人間とAIの協業を支える共通基盤（設計中・非公開）
開発・記事制作・動画制作など、異なる活動に共通する協業の仕組みをCoreに集約し、分野固有の機能をプラグインとして分離するローカルファーストの協業基盤です。

現在は実行基盤となる **`agent-runner`（Go製 / 公開準備中）** を先行して検証しており、今後その知見を取り込みながら設計を確定・公開する予定です。

- 共通プロバイダー層によるAIツール抽象化と、CLI・MCP・APIを通じた外部連携
- タスクキューによる実行・状態管理、SKILL駆動の標準化、「1責務1PR」の実行・評価ループ
- ローカル実行・最小権限・認証情報の分離・ログ非記録方針を重視したセキュリティ設計

### 一人開発室 ― 人間とAIの協業の実践記録
[GitHub / solo-dev-room](https://github.com/solo-dev-room) / [note](https://note.com/brave_echium7688)

個人開発やAIとの協業における試行錯誤・失敗・改善の過程を記事や動画で発信しています。制作そのものも検証対象とし、得られた知見を開発プロセスや `dock` の設計に還元しています。

---

## 🔍 主な実績（抜粋）

- **SDV開発基盤（自動車メーカー向け）**：HILS接続時の通信遅延を、ネットワーク・通信方式・シミュレーション負荷に分けて検証し、ボトルネックを特定。VEOSとAWS環境でRTFを測定・分析
- **仮想環境構築フレームワーク**：要求・制約・未決事項を整理し、ベンダーとの論点調整やアーキテクチャ案の比較検討を推進
- **大規模データの性能調査**：数千万件規模のテーブルでインデックスが効いていないことを特定し、改善方針を整理
- **技術選定**：保守性に課題のあるライブラリを調査し、代替ライブラリへの移行を提案・実施
- **技術面での調整・支援**：ベンダー（オフショアを含む）や関係者との論点調整、コードレビュー、メンバーへの技術支援。要件定義から運用まで一通り経験

---

## 💻 技術スタック

| 分野 | 技術 |
|---|---|
| Backend | Java / Spring Boot / Go / Node.js / Express / Python / PHP / Laravel |
| Frontend | TypeScript / React / Vue.js / Next.js / Vite / Zod |
| Data | PostgreSQL / PostGIS / pgRouting / pgvector / MySQL / Oracle / SQLite |
| Cloud / Infra | AWS / Docker / GitHub Actions / Jenkins / Linux |
| AI / Agent | ChatGPT / Codex / Claude / Gemini / GitHub Copilot / MCP / SKILL |
| Testing / API | OpenAPI / Testcontainers |
| その他 | SDVシミュレーション環境（VEOS・HILS） |

---

## 🧪 興味のあるテーマ

Human-AI Collaboration Engineering / Harness Engineering / Context Engineering / AI Agent Orchestration / 知識管理・意思決定記録・長期記憶 / ローカルLLMとクラウドAIの協調 / R&D・PoC / Developer Experience / 位置情報・地域情報のデジタル活用 / シミュレーション・仮想開発環境

---

## 📫 Contact / Links

お仕事のご相談、プロジェクトへの参加、AIとの協業に関する情報交換など、お気軽にご連絡ください。

- ✉️ Email: `asazuma.work [at] gmail.com`
- 🌐 Website: https://crelua.com
- 📝 Zenn: https://zenn.dev/tasazuma
- 📓 note: https://note.com/brave_echium7688
- 💬 ex-day: [Discussions](https://github.com/orgs/ex-day/discussions)
- 🏢 Organizations: [crelua](https://github.com/crelua) / [solo-dev-room](https://github.com/solo-dev-room)
