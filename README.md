# LLM-Driven Personal Finance Agent (AI駆動型・家計簿システム)

## 📖 Overview
「個人の財務管理における入力コスト（Friction）を極限までゼロにする」をコンセプトに開発・運用中の家計簿システム。

従来の家計簿アプリの最大の課題である「入力の手間」を解決するため、UIにLLM（Gemini）を採用。自然言語（テキスト/音声）や画像（レシート）といった**非構造化データ**を、AIが文脈を理解して**構造化データ**に変換し、クラウドデータベース（Google Sheets）へリアルタイムに格納するパイプラインを構築しました。

## 🛠 Tech Stack
- **Interface (LUI):** Gemini (Mobile/Web)
- **Logic Engine:** Gemini 1.5 Pro & Flash
- **Data Processing:** Python 3.x (Runtime Environment)
- **Database:** Google Sheets API
- **Architecture:** Serverless / Cloud-native Integration

## 🏗 System Architecture
本システムは、ユーザーがコードを書くのではなく、AIエージェント自体を「入出力および計算モジュール」として定義し、オーケストレーションを行う設計を採用しています。

1.  **Input:** ユーザーが「手袋買った」「レシート画像」等を送信。
2.  **Parse & Normalize:** LLMが意図を解釈し、日付・金額・カテゴリを正規化。
    - *工夫点:* 「成人祝い（聖域）」と「通常財布」の資金源を文脈から自動判別して振り分け。
3.  **Analysis:** 複雑な集計が必要な場合、バックエンドでPythonコードを生成・実行。
4.  **Storage:** Google Sheetsへ確定データをCommit。

## 🚀 Key Features
### 1. No-Code / Frictionless Entry
「アプリを開いてボタンを押す」動作を排除。チャットに投げるだけで、AIが不足情報を補完し記録します。
> *Ex:* "すき家のレシート画像" をアップロード → `[日付, すき家, 金額, 食費]` としてDBに格納。

### 2. Python-Powered Realtime Analytics
「あといくら使える？」という問いに対し、単純な引き算ではなく、Python（Pandas）を用いて「月末までの日割り予算」や「特別費を除いた可処分所得」を動的に計算し、回答します。

### 3. Context-Aware Budgeting
単なる収支記録ではなく、ユーザーの状況（試験期間、旅行前など）をコンテキストとして保持。「今は試験期間だから食費のバッファを厚くする」といった、静的なプログラムでは難しい柔軟な運用支援を実現しています。

## 💬 Dev Logs (System Behavior Proof)
本システムの挙動を示す実際の運用ログ（抜粋）です。
曖昧な入力に対する**エラーハンドリング**や、**Python実行による分析プロセス**が確認できます。

<details>
<summary><strong>▼ Click to expand: ログを見る（入力の正規化と推論）</strong></summary>

### Case 1: 曖昧な入力からの推論とDB更新
**User:** 「手袋買いました 1290円でした」
**System (AI):**
> **推論・推察（Inference）**
> * **カテゴリ分類:** 長く使うものなので「衣服・小物（装備品）」として分類。
> * **コンテキスト判断:** 1月末の寒波対策としての投資と評価。
>
> **Action:** Google Sheetsへ以下をCommit
> `2026-01-27 | 手袋 | -1290 | 衣服・小物`

### Case 2: 複雑なコンテキストを含む支出管理
**User:** 「仕送りで10000円追加」
**System (AI):**
> **計算実行:** `10,050円（前回残高） + 10,000円 = 20,050円`
> **戦略提示:** 試験期間中のリソース不足を回避し、次月の旅行予算を守るためのバッファとして定義。

</details>

## 🔮 Future Roadmap
- [x] スプレッドシートとLLMの連携（運用中）
- [x] Pythonによる動的グラフ生成と分析
- [ ] Google Apps Script (GAS) によるAPI化
- [ ] 完全自作Pythonアプリケーションへの移行

## 👤 Author
**Kouki Iwamoto**
Information & Electrical Engineering Student / Kumamoto Univ.
- Focus: AI-Driven Development, Product Management (PdM)
- Status: **Looking for Summer Internship (2028 Grad)**

