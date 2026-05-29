# 【再委託先向け】株式会社バンダイ Kintone要件定義案件 概要説明書

> 本ドキュメントは、株式会社バンダイ ベンダー事業部向けKintone要件定義業務（準委任契約）に関し、再委託先の皆様へ案件概要・体制・スコープを共有することを目的としています。

---

## 1. 案件サマリ

| 項目 | 内容 |
|---|---|
| 取引先 | 株式会社バンダイ |
| 取引部署 | ベンダー事業部 |
| 契約形態 | 準委任契約 |
| 担当業務 | 要件定義（業務フロー策定、機能要求策定） |
| 対象システム | Kintone（既存業務基盤） |
| 主要スコープ | Web経費アプリのベンダー事業部向け新規構築（VEGAS経費機能のリプレイス） |
| リリース目標 | 2026年12月末まで（Web経費アプリ） |
| 稼働開始時期 | 最速2026年6月中旬、遅くとも6月中の稼働開始 |
| 稼働環境 | 顧客からのPC貸与なし／Microsoft環境等はゲストユーザでアクセス |
| 実装ベンダー | コムチュア株式会社（既存ベンダー、本案件のスコープ外） |

---

## 2. 取引先・取引部署について

### 2.1 株式会社バンダイ 事業ストラクチャ

バンダイは社長直下に「事業部制」を採用しており、5つの事業部とコーポレート機能から構成されています。本案件の取引部署は **ベンダー事業部** です。

```mermaid
flowchart TD
    A[株式会社バンダイ<br/>代表取締役社長] --> B[コーポレート部門]
    A --> C[事業部門]

    B --> B1[経営企画部]
    B --> B2[メディア部]
    B --> B3[プロダクトマネジメント部]
    B --> B4[法務・知的財産部]
    B --> B5[総務部 / 人事部]
    B --> B6[経理財務部]
    B --> B7[情報システム部]
    B --> B8[業務監査室]

    C --> D1[トイ事業部<br/>玩具]
    C --> D2["<b>ベンダー事業部</b><br/>カプセルトイ<br/>★本案件対象"]
    C --> D3[カード事業部<br/>カード/TCG]
    C --> D4[キャンディ事業部<br/>食玩・菓子]
    C --> D5[ライフスタイル事業部<br/>アパレル・日用雑貨]

    classDef root fill:#1e293b,stroke:#0f172a,stroke-width:2px,color:#f8fafc
    classDef group fill:#475569,stroke:#334155,stroke-width:1px,color:#f1f5f9
    classDef corp fill:#f1f5f9,stroke:#94a3b8,stroke-width:1px,color:#334155
    classDef biz fill:#e0e7ff,stroke:#6366f1,stroke-width:1px,color:#312e81
    classDef target fill:#fbbf24,stroke:#b45309,stroke-width:3px,color:#451a03
    classDef related fill:#a7f3d0,stroke:#059669,stroke-width:2px,color:#064e3b

    class A root
    class B,C group
    class B1,B2,B3,B4,B5,B6,B7,B8 corp
    class D1,D4,D5 biz
    class D2 target
    class D3 related

    linkStyle default stroke:#94a3b8,stroke-width:1.5px
```

### 2.2 ベンダー事業部 概要

- **事業内容**：カプセルトイ（通称「ガシャポン」）の商品企画・開発
- **位置付け**：国内カプセルトイ市場シェアNo.1の事業
- **主要業務**：商品企画、版権交渉、開発管理、自販機開発、売場開拓、サステナビリティ対応

### 2.3 関連事業部

本案件では **カード事業部** が既に類似の経費アプリをKintone上で構築・運用しており、ベンダー事業部はその展開先という位置付けになります。

---

## 3. 顧客の現状と課題

### 3.1 現在のシステム利用状況

```mermaid
flowchart LR
    subgraph BIZ[ベンダー事業部 現状]
        K[Kintone<br/>業務基盤]
        K --> K1[商品計画表]
        K --> K2[商品一覧]
        K --> K3[開発管理]
        K --> K4[その他社内業務]
    end

    subgraph EXP[経費業務 現状]
        V[VEGAS<br/>商品企画管理<br/>経費管理]
        I[イントラマート<br/>経営基盤・承認]
        V -.手動で二重登録.-> I
    end

    classDef ok fill:#dbeafe,stroke:#2563eb,stroke-width:1.5px,color:#1e3a8a
    classDef pain fill:#fecaca,stroke:#dc2626,stroke-width:1.5px,color:#7f1d1d
    classDef sub fill:#eff6ff,stroke:#93c5fd,stroke-width:1px,color:#1e40af

    class K ok
    class K1,K2,K3,K4 sub
    class V,I pain

    style BIZ fill:#f8fafc,stroke:#cbd5e1,stroke-width:1.5px,color:#475569
    style EXP fill:#fef2f2,stroke:#fca5a5,stroke-width:1.5px,color:#991b1b
    linkStyle default stroke:#94a3b8,stroke-width:1.5px
```

### 3.2 顧客が抱える課題

| # | 課題カテゴリ | 内容 |
|---|---|---|
| ① | 経費業務の非効率 | VEGAS → イントラマートへの **二重登録** が発生し、現場負荷大 |
| ② | システムの分散 | 商品企画は Kintone、経費は VEGAS と分かれており、業務基盤が一本化されていない |
| ③ | 開発リソース不足 | Kintone知見のある社内メンバーは2名のみ。案件多数で対応しきれない |
| ④ | 属人化リスク | 知見者2名が異動になった場合、Kintone活用体制が維持できない |
| ⑤ | 承認者の負担 | イントラマートの承認作業自体が承認者の業務負担になっている |

### 3.3 課題に対する顧客の方向性

- **要件定義工程を外部委託** し、社内リソースを上流コントロールに集中させたい
- **Web経費アプリをKintoneで新規構築**し、VEGASの経費機能をリプレイス
- カード事業部が構築済みの **Web経費表をリファレンス** として活用
- Kintone → イントラマートへの **自動転記** により二重登録を解消
- イントラマート側の **承認フロー見直し** も併せて協議
- VEGAS等の既存システムや実務に **精通した従業員が在籍** しており、ヒアリング対象は顧客側で選定・アサイン可能

---

## 4. 本案件のスコープ

### 4.1 To-Be 全体像

```mermaid
flowchart LR
    U[ベンダー事業部<br/>申請者] --> WEB[Kintone<br/>Web経費アプリ<br/>★新規構築]
    WEB -->|自動転記| IM[イントラマート<br/>経営基盤・承認]
    IM --> AP[承認者]

    WEB -.参照.-> K1[Kintone<br/>商品計画表]
    WEB -.参照.-> K2[Kintone<br/>商品一覧]

    REF[カード事業部<br/>Web経費表<br/>既存] -.参考.-> WEB

    classDef user fill:#f1f5f9,stroke:#64748b,stroke-width:1.5px,color:#1e293b
    classDef target fill:#fbbf24,stroke:#b45309,stroke-width:3px,color:#451a03
    classDef system fill:#dbeafe,stroke:#2563eb,stroke-width:1.5px,color:#1e3a8a
    classDef reference fill:#d1fae5,stroke:#059669,stroke-width:1.5px,color:#064e3b

    class U,AP user
    class WEB target
    class IM,K1,K2 system
    class REF reference

    linkStyle default stroke:#94a3b8,stroke-width:1.5px
```

### 4.2 弊社の担当範囲（再委託先含む）

```mermaid
flowchart LR
    A[1.現状調査<br/>As-Is分析] --> B[2.業務フロー策定<br/>To-Be業務設計]
    B --> C[3.機能要求策定<br/>Kintoneアプリ要件]
    C --> D[4.要件定義書<br/>納品]
    D -.引き継ぎ.-> E[コムチュア社<br/>設計・開発・テスト]

    classDef phase fill:#fef3c7,stroke:#d97706,stroke-width:1.5px,color:#78350f
    classDef out fill:#e2e8f0,stroke:#94a3b8,stroke-width:1px,color:#475569,stroke-dasharray: 5 5

    class A,B,C,D phase
    class E out

    linkStyle default stroke:#94a3b8,stroke-width:1.5px
```

| フェーズ | 主な作業内容 | 成果物 |
|---|---|---|
| ① 現状調査 | VEGAS・イントラマート・カード事業部Web経費表のヒアリングと業務把握 | As-Is業務フロー、現行機能一覧 |
| ② 業務フロー策定 | ベンダー事業部のTo-Be業務フロー設計、承認フロー再設計 | To-Be業務フロー図 |
| ③ 機能要求策定 | Kintoneアプリの機能要求、イントラマート連携要件、画面イメージ | 機能要求一覧、画面ラフ、連携仕様（概要） |
| ④ 要件定義書納品 | コムチュア社への引継ぎ用ドキュメント整備 | 要件定義書一式 |

### 4.3 スコープ外（コムチュア社の担当）

- Kintoneアプリの実装（フォーム作成、JS/プラグイン開発含む）
- イントラマート連携の実装（API設計・実装）
- 単体テスト〜受入テスト
- 本番リリース・運用引き継ぎ

---

## 5. 体制とステークホルダー

```mermaid
flowchart TB
    subgraph CL[バンダイ ベンダー事業部]
        PO[業務オーナー<br/>現場キーマン]
        IT[Kintone知見者<br/>従業員2名]
    end

    subgraph US[弊社・再委託先]
        PM[PM/弊社]
        BA[BA・要件定義<br/>再委託先]
    end

    subgraph DV[実装ベンダー]
        COM[コムチュア株式会社<br/>Kintone実装]
    end

    subgraph REL[関連部署]
        CARD[バンダイ<br/>カード事業部<br/>リファレンス提供]
        IMT[イントラマート<br/>管理部門]
    end

    CL <--> US
    US <-.要件引き継ぎ.-> DV
    CL <--> DV
    US <-.ヒアリング.-> REL

    classDef client fill:#fef3c7,stroke:#d97706,stroke-width:1.5px,color:#78350f
    classDef ours fill:#e0e7ff,stroke:#6366f1,stroke-width:2px,color:#312e81
    classDef vendor fill:#e2e8f0,stroke:#64748b,stroke-width:1.5px,color:#1e293b
    classDef related fill:#d1fae5,stroke:#059669,stroke-width:1.5px,color:#064e3b

    class PO,IT client
    class PM,BA ours
    class COM vendor
    class CARD,IMT related

    style CL fill:#fffbeb,stroke:#fcd34d,stroke-width:1.5px,color:#92400e
    style US fill:#eef2ff,stroke:#a5b4fc,stroke-width:1.5px,color:#3730a3
    style DV fill:#f8fafc,stroke:#cbd5e1,stroke-width:1.5px,color:#475569
    style REL fill:#ecfdf5,stroke:#6ee7b7,stroke-width:1.5px,color:#065f46
    linkStyle default stroke:#94a3b8,stroke-width:1.5px
```

---

## 6. スケジュール概要

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'primaryColor':'#e0e7ff', 'primaryBorderColor':'#6366f1', 'primaryTextColor':'#1e293b', 'sectionBkgColor':'#f8fafc', 'altSectionBkgColor':'#f1f5f9', 'gridColor':'#cbd5e1', 'doneTaskBkgColor':'#94a3b8', 'taskBkgColor':'#818cf8', 'taskTextColor':'#ffffff', 'taskTextOutsideColor':'#1e293b', 'activeTaskBkgColor':'#fbbf24', 'activeTaskBorderColor':'#b45309'}}}%%
gantt
    title Web経費アプリ リリースまでの全体スケジュール（想定）
    dateFormat  YYYY-MM-DD
    axisFormat  %Y-%m

    section 弊社・再委託先スコープ
    稼働開始（キックオフ）    :milestone, m0, 2026-06-15, 0d
    現状調査・As-Is分析       :a1, 2026-06-15, 60d
    業務フロー策定（To-Be）    :a2, after a1, 60d
    機能要求策定・要件定義書   :a3, after a2, 60d

    section コムチュア社スコープ
    設計・開発                :b1, after a3, 90d
    テスト・受入             :b2, after b1, 30d
    リリース                  :milestone, b3, 2026-12-31, 0d

    section 並行協議
    イントラマート承認見直し  :c1, 2026-07-01, 120d
```

- **稼働開始**：最速で **2026年6月中旬**、遅くとも6月中にスタート
- **マイルストーン**：2026年12月末 Web経費アプリ本番リリース
- **クリティカルパス**：要件定義の完了時期がコムチュア社の開発着手を規定
- **リスク**：コムチュア社の開発キャパシティが律速となる可能性あり

---

## 7. 稼働環境・ヒアリング体制

### 7.1 稼働環境

| 項目 | 内容 |
|---|---|
| PC端末 | **顧客からの貸与なし** ／ 弊社・再委託先で持参するPCを使用 |
| 顧客システムアクセス | Microsoft 365（Teams / SharePoint / Outlook 等）に **ゲストユーザ** として招待される想定 |
| Kintone | ゲストアカウント等で参照権限を付与いただく想定（要協議） |
| 稼働場所 | 主にリモート稼働、必要に応じて顧客先（東京都港区三田）へオンサイト訪問 |
| 留意点 | ゲストアカウントの権限制約により、機密文書の閲覧範囲が限定される可能性あり。必要資料は事前依頼ベースで取得する想定 |

### 7.2 ヒアリング体制（顧客側）

- VEGAS・イントラマート・現行経費業務に **精通した従業員が顧客側に在籍**
- ヒアリング対象者は **顧客側で選定・アサイン可能** とのこと
- カード事業部のWeb経費表に関しても、必要に応じて関係者を紹介いただける想定

```mermaid
flowchart LR
    subgraph CL[バンダイ ベンダー事業部]
        OWN[業務オーナー]
        VEG[VEGAS 実務担当者]
        ACC[経費実務担当者]
        KIN[Kintone知見者<br/>従業員2名]
    end

    subgraph REL[関連部署]
        CARD[カード事業部<br/>Web経費表関係者]
        IMT[イントラマート<br/>管理部門]
    end

    subgraph US[弊社・再委託先]
        TEAM[要件定義チーム]
    end

    OWN -.選定・調整.-> VEG
    OWN -.選定・調整.-> ACC
    OWN -.紹介.-> CARD
    OWN -.紹介.-> IMT

    VEG --> TEAM
    ACC --> TEAM
    KIN --> TEAM
    CARD --> TEAM
    IMT --> TEAM

    classDef owner fill:#fbbf24,stroke:#b45309,stroke-width:2px,color:#451a03
    classDef client fill:#fef3c7,stroke:#d97706,stroke-width:1.5px,color:#78350f
    classDef related fill:#d1fae5,stroke:#059669,stroke-width:1.5px,color:#064e3b
    classDef ours fill:#e0e7ff,stroke:#6366f1,stroke-width:2px,color:#312e81

    class OWN owner
    class VEG,ACC,KIN client
    class CARD,IMT related
    class TEAM ours

    style CL fill:#fffbeb,stroke:#fcd34d,stroke-width:1.5px,color:#92400e
    style REL fill:#ecfdf5,stroke:#6ee7b7,stroke-width:1.5px,color:#065f46
    style US fill:#eef2ff,stroke:#a5b4fc,stroke-width:1.5px,color:#3730a3
    linkStyle default stroke:#94a3b8,stroke-width:1.5px
```

---

## 8. 再委託先へのお願い事項（想定）

1. **業務ヒアリング** への同席・主担当
2. **As-Is/To-Be業務フロー** の作成（BPMN または同等の表記）
3. **Kintone機能要求一覧** のドキュメント化（既存事例の踏襲ベース）
4. **イントラマート連携の業務要件** 整理（API仕様詳細はコムチュア社側）
5. **承認フロー再設計** に関する論点整理と顧客協議への参加
6. 顧客先（東京都港区三田）への **オンサイト稼働** が一部発生する想定

---

## 9. 想定リスク・留意事項

| # | リスク | 影響 | 対応方針 |
|---|---|---|---|
| R1 | コムチュア社の開発キャパ不足 | リリース遅延 | 早期に開発見積・着手時期をすり合わせ |
| R2 | イントラマート連携仕様の不明瞭 | 要件確定遅延 | 早期にイントラマート管理部門との接点確保 |
| R3 | 承認フロー見直しの調整難航 | 要件膨張 | 経費アプリ本体とスコープを分離管理 |
| R4 | カード事業部Web経費表との差分 | 機能追加要求 | リファレンス利用の方針を初期で顧客合意 |
| R5 | 社内Kintone知見者2名の異動 | 顧客側窓口の喪失 | 早期にドキュメント化・引継ぎ可能な状態を構築 |
| R6 | ゲストユーザ権限による情報アクセス制約 | 資料収集遅延 | キックオフ時にアクセス権限の事前整備を顧客に依頼 |
| R7 | 6月中旬の稼働開始に向けた要員確保 | スタート遅延 | 5月中に再委託先含むアサイン確定 |

---

## 10. 参考情報

- 株式会社バンダイ 会社概要：https://www.bandai.co.jp/company/profile/
- 株式会社バンダイ 展開事業：https://www.bandai.co.jp/corporate/business/
- ベンダー事業部 公式：ガシャポン公式サイト

---

*本ドキュメントは案件着手前の概要共有資料であり、契約締結・キックオフを経て随時更新します。*
