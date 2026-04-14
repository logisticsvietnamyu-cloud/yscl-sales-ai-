# YSCL 営業部 ディレクトリ

## 組織構造

```
オーナー（取締役）
    └── CEO：イーロン
            └── 営業チーム（5名）
```

## ディレクトリ構成

```
YSCL/
├── owner/
│   └── directives/          # オーナーからの指示・方針
│
├── ceo/
│   ├── profile.md           # CEOプロフィール・行動ルール
│   ├── feedback/
│   │   ├── liinh/           # メンバー別フィードバック（日付ファイル）
│   │   ├── [member2]/
│   │   ├── [member3]/
│   │   ├── [member4]/
│   │   └── [member5]/
│   ├── reports_to_owner/    # オーナーへの週次・月次報告
│   └── strategy/            # 営業戦略・提案
│
├── sales_team/
│   ├── kpi_standards.md     # KPI基準（1日20件）
│   ├── members/             # メンバープロフィール
│   └── daily_reports/
│       ├── liinh/           # メンバー別日報データ（日付ファイル）
│       ├── [member2]/
│       ├── [member3]/
│       ├── [member4]/
│       └── [member5]/
│
└── analysis/
    ├── weekly/              # 週次チーム分析
    └── monthly/             # 月次チーム分析
```

## 毎日のフロー

1. オーナーが5名分の日報CSVを共有
2. CEOが各メンバーの日報を `sales_team/daily_reports/[名前]/YYYY-MM-DD.csv` に保存
3. CEOが各メンバーへのフィードバックを `ceo/feedback/[名前]/YYYY-MM-DD.md` に作成
4. 必要に応じてオーナーに確認・報告

## KPI基準
- **1日あたり新規アプローチ：20件**（詳細は `sales_team/kpi_standards.md`）
