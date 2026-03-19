# web-form-filler

日本の就活・転職サイト（OpenWork等）のフォームに、AIが自動入力するChrome拡張機能。

> **ステータス**: 企画・仕様策定中

---

## 概要

職務経歴・住所・アンケートなどのプロフィール情報を、LLMがフォームのラベルを解析して自動でマッピング・入力します。データはすべてローカルのChrome Storage APIに保存され、外部には送信されません。

## 差別化ポイント

**「日本の就活・転職サイト × AI × ローカル管理」は現時点で空白地帯。**

既存ツール（Simplify Copilot、Teal、JobFill.ai等）はAI対応でも日本語・日本サイト未対応、かつクラウド管理。
本ツールはAI判定・日本語対応・完全ローカル保存を同時に実現します。

## 機能要件

| 項目 | 内容 |
|---|---|
| 形式 | Chrome拡張（TypeScript） |
| 対象サイト | OpenWork等の就活・転職サイト |
| 入力データ | 基本情報・学歴・職務経歴・自己PR・アンケート・スキル |
| フィールドマッチング | LLMがフォームのラベルを解析して自動対応 |
| LLMプロバイダー | Claude API / Ollama を切り替え可能（ポップアップで設定） |
| データ保存 | Chrome Storage API（ローカル、外部送信なし） |
| APIキー保存 | Chrome Storage API（ポップアップで入力） |
| 起動方法 | ツールバーアイコン → ポップアップ → フィル実行 |
| プロフィール | 1パターン |

## アーキテクチャ方針

```
Popup
 └─ ユーザー設定（APIキー・LLM切替）・実行ボタン
Background Service Worker
 └─ LLM API呼び出し（APIキーの秘匿・CORS対策）
Content Script
 └─ DOMのフォーム解析・値のセット
```

## プロフィールデータ構造（案）

```jsonc
{
  "basic": {
    "name": "山田太郎",
    "name_kana": "ヤマダタロウ",
    "birthdate": "1990-01-01",
    "address": "東京都渋谷区...",
    "phone": "090-xxxx-xxxx",
    "email": "xxx@example.com"
  },
  "education": [
    { "school": "○○大学", "faculty": "情報学部", "year_from": 2008, "year_to": 2012 }
  ],
  "career": [
    { "company": "株式会社○○", "role": "エンジニア", "year_from": 2012, "year_to": 2020, "description": "..." }
  ],
  "skills": ["TypeScript", "React", "AWS"],
  "pr": "自己PR本文..."
}
```

## 競合調査

| ツール名 | AI判定 | ローカル保存 | 日本語対応 | 料金 |
|---|:---:|:---:|:---:|---|
| Simplify Copilot | ✅ | ❌ | ❌ | 無料 |
| Teal | ✅ | ❌ | ❌ | 無料〜有料 |
| JobWizard | ✅ | ❌ | ❌ | 有料 |
| JobFill.ai | ✅ | ❌ | ❌ | 無料〜有料 |
| Autofill（汎用） | ❌ | ✅ | △ | 無料 |
| ApplyEase（OSS） | ✅ローカル | ✅ | ❌ | 無料 |
| **本ツール** | **✅** | **✅** | **✅** | **無料（OSS予定）** |

## ライセンス

TBD
