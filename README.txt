Memory Core v1.1.1 — ChatGPT受け渡し改善版

同梱ファイル
- index.html
- style.css
- app.js

主な内容
- Google風検索UI
- 簡易記録・詳細記録
- 既存のlocalStorageキー memory-core-v1-records を維持
- JSONバックアップ・読み込み・Markdown出力
- ChatGPT用JSON出力ボタン
- 会話整理ルールの保存・コピー
- ChatGPTへの受け渡し手順をライブラリ画面に表示

更新手順（スマートフォン）
1. 先にMemory CoreのJSONバックアップを保存してください。
2. ZIPを解凍します。
3. GitHubリポジトリの index.html / style.css / app.js を、それぞれ同名ファイルの内容で置き換えます。
4. Commit後、GitHub Pagesを再読み込みします。

重要
- 記録はGitHubではなく、利用中ブラウザのlocalStorageに保存されます。
- ChatGPTとの自動同期・自動送信はありません。JSONファイルを手動で添付・読み込みします。
- 既存データを引き継ぐため、保存キーは memory-core-v1-records のままです。
- 本番反映前に必ずJSONバックアップを取ってください。
