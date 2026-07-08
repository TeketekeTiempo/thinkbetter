# ThinkBetter PWA 試作版

スマホで使うことを想定した、帰納・演繹・具体抽象トレーニング用のPWA試作版です。

## 使い方

1. `index.html` をブラウザで開く
2. できればローカルサーバーで配信する
   - 例: `python3 -m http.server 8000`
   - その後 `http://localhost:8000` を開く
3. iPhoneで使う場合は、Vercel / GitHub Pagesなどに置いてSafariで開き、「共有」→「ホーム画面に追加」

## 入力データの保存

- データはブラウザの `localStorage` に保存されます。
- `Data & Sync` 画面からJSONエクスポートできます。
- 改良版へ移行するときは、エクスポートしたJSONをインポートすれば引き継げます。

## データ設計

保存形式は以下です。

```json
{
  "schemaVersion": 1,
  "appName": "ThinkBetter",
  "createdAt": "...",
  "updatedAt": "...",
  "cards": [],
  "topics": [],
  "settings": {}
}
```

将来の改良版では、`schemaVersion` を見てマイグレーションできます。

## 現段階の機能

- Quick Capture
- News Thinking
- Concrete ↔ Abstract
- Random Sparks
- Reading Note
- Talk Topics
- AI Coach 風の簡易レビュー
- Weekly Review
- JSON export / import
- CSV export
- PWA manifest
- Service Workerによる簡易オフライン対応

## 注意

この版は端末内保存のみです。端末変更・ブラウザ削除・履歴削除で消える可能性があるため、定期的にJSON exportしてください。
