# 英検準2級 でる順パス単（出る度A・B）トレーニング

旺文社『英検準2級 でる順パス単』の出る度A・B（単語・熟語）を、**1日30語の新出＋前日までのランダム復習15語**のペースで覚えるための静的Webアプリです。

## 主な機能
- **Day 1**: 新出 30語
- **Day 2以降**: Day 1〜前日までの学習済みプールからランダムに15語を抽出＋新出30語（計45語）
- **3つの学習モード**: フラッシュカード（Web Speech APIによる英語音声読み上げ対応）／4択テスト／赤シート一覧
- **進捗保存**: `localStorage` により、完了日数・習得済み単語・カスタムデータをブラウザに自動保存
- **CSV / TSVインポート**: 手持ちの単語・熟語リスト（最大1,200語＝40日分以上）を追加・差し替え可能

## GitHub Pages での公開手順
1. GitHub で新しいリポジトリを作成します。
2. このフォルダ内の `index.html` と `README.md` をリポジトリにプッシュします。
   ```bash
   git init
   git add index.html README.md
   git commit -m "Initial commit: Passtan Pre-2 trainer"
   git branch -M main
   git remote add origin https://github.com/<あなたのユーザー名>/<リポジトリ名>.git
   git push -u origin main
   ```
3. リポジトリの **Settings > Pages** を開き、Source を **Deploy from a branch**、Branch を `main` / `/ (root)` に設定して **Save** します。
4. 数分後に `https://<あなたのユーザー名>.github.io/<リポジトリ名>/` で公開されます。
