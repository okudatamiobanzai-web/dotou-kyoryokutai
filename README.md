# 道東協力隊マップ

根室・釧路管内の地域おこし協力隊と、道東で尖った取り組みをしている人材を集約するデータベース。

## 構成

- `index.html` — ビューワー（単一ファイル、Vanilla JS）
- `members.json` — メンバーデータ
- GitHub Pages で配信

## データの追加・更新方法

GitHub の Web 編集で `members.json` を直接編集してコミット → Pages に自動反映。

新メンバー追加時のテンプレート：

```json
{
  "id": "municipality-slug-001",
  "name": "氏名",
  "kana": "シメイ",
  "municipality": "別海町",
  "joined_year": 2024,
  "term": null,
  "mission": "ミッション/テーマ",
  "affiliation": "所属/受入先",
  "hometown": null,
  "status": "active",
  "summary": "1行プロフィール",
  "tags": ["協力隊", "現役", "別海町"],
  "links": { "note": "", "instagram": "", "x": "", "facebook": "", "web": "" },
  "source_url": "",
  "kubo": { "met": false, "last_met": null, "memo": "" },
  "onodera": { "met": false, "last_met": null, "memo": "" }
}
```

## 運営

- 久保竜太郎（しるべ）
- 小野寺さん（オールアクション）

## ライセンス・取り扱い

掲載情報は各自治体公式HP・本人発信のSNS等の公開情報を集約しています。情報の修正・削除依頼は Issue まで。
