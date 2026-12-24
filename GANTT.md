# CTC発表準備 ガントチャート

> Notionの実データを元に作成。**日付が1つだけの予定はマイルストーン（0日）**として表示しています。実際の作業期間や完了状況は表しません。

```mermaid
gantt
    title CTC SP紹介プレゼン準備 (2026-12〜2027-02)
    dateFormat YYYY-MM-DD
    axisFormat %m/%d
    section 企画・構成
    まこ進捗報告 :milestone, e1, 2026-12-04, 0d
    見出し決定 :milestone, e2, 2026-12-06, 0d
    見出し・内容 :milestone, e3, 2026-12-08, 0d
    阿部さん・松本さんと相談 :milestone, e4, 2026-12-09, 0d
    見出しと内容の改善版をSlackで連絡 :milestone, e5, 2026-12-11, 0d
    松本さんと相談 :milestone, e6, 2026-12-15, 0d
    Slack提出 :milestone, e7, 2026-12-18, 0d
    section ミーティング
    ミーティング :milestone, e8, 2026-12-21, 0d
    ミーティング :milestone, e9, 2026-12-23, 0d
    ミーティング :milestone, e10, 2026-12-25, 0d
    ミーティング :milestone, e11, 2026-12-27, 0d
    ミーティング :milestone, e12, 2026-12-28, 0d
    ミーティング :milestone, e13, 2026-12-30, 0d
    section 最終決定・発表
    最終決定 :milestone, e14, 2027-01-01, 0d
    スライド完 :milestone, e15, 2027-01-03, 0d
    CTCさんへプレゼン :milestone, e16, 2027-02-12, 0d
```

## 予定一覧（Notion原本）

| 日付 | 予定 | 参照 |
|---|---|---|
| 2026-12-04 | まこ進捗報告 | [Notion](https://app.notion.com/p/42c09a68050b8044a2cdc9732e342cd9) |
| 2026-12-06 | 見出し決定 | [Notion](https://app.notion.com/p/42c09a68050b805aa657c3b8ca915e97) |
| 2026-12-08 | 見出し・内容 | [Notion](https://app.notion.com/p/42c09a68050b8011854cca913311afc9) |
| 2026-12-09 | 阿部さん・松本さんと相談 | [Notion](https://app.notion.com/p/42c09a68050b80dc8efcd71cd9295ce1) |
| 2026-12-11 | 見出しと内容の改善版をSlackで連絡 | [Notion](https://app.notion.com/p/42c09a68050b80ad9c20f97dc4906fa9) |
| 2026-12-15 | 松本さんと相談 | [Notion](https://app.notion.com/p/42c09a68050b80ff9d7cecce7a5714b6) |
| 2026-12-18 | Slack提出 | [Notion](https://app.notion.com/p/42c09a68050b80d5bde2d65901ba1485) |
| 2026-12-21 | ミーティング | [Notion](https://app.notion.com/p/42c09a68050b80a9b1bfcff6c6f74d2d) |
| 2026-12-23 | ミーティング | [Notion](https://app.notion.com/p/42c09a68050b8005bd22ee7918398e94) |
| 2026-12-25 | ミーティング | [Notion](https://app.notion.com/p/42c09a68050b80d78601daeff50ad1a9) |
| 2026-12-27 | ミーティング | [Notion](https://app.notion.com/p/42c09a68050b806a9ec4e103af107e19) |
| 2026-12-28 | ミーティング | [Notion](https://app.notion.com/p/42c09a68050b800096a1db77f3a7037a) |
| 2026-12-30 | ミーティング | [Notion](https://app.notion.com/p/42c09a68050b8003a434da0a1f18d3a0) |
| 2027-01-01 | 最終決定 | [Notion](https://app.notion.com/p/42c09a68050b80fc8939c0126294bfde) |
| 2027-01-03 | スライド完 | [Notion](https://app.notion.com/p/42c09a68050b80d59cb7e5c8f700e237) |
| 2027-02-12 | CTCさんへプレゼン | [Notion](https://app.notion.com/p/42809a68050b80b8a2f4df13d6866a3b) |

## データの扱い

- [Notion「CTC４期生」スケジュール](https://app.notion.com/p/42809a68050b80e8b765da0a89ab3a85) を2026-12-24に確認。
- 日付が未設定だった2026-12-05・2026-12-14の空タイトル行は、日付だけの記録として除外していません（**名称未設定のため可視化対象外**）。
- タスクの開始日・終了日、進捗率、担当者は未登録なので補完していません。
- 12/22議事録にあるプレゼン構成・役割分担は予定の日付ではないため、ガントに混ぜていません。
- 修正時は `data/schedule.json` と本ファイルの両方を更新してください。
