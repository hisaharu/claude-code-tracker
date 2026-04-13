# Claude Code セッションログ パース・分析アーキテクチャ解析

## 概要

`claude-code-tracker` は、Claude Code が生成する JSONL 形式のセッションログを自動的にパースし、
トークン使用量・コスト・摩擦イベント・スキル実行・コンテキスト圧縮などの多角的な指標を
SQLite データベースに蓄積し、Chart.js による HTML ダッシュボードで可視化するツールである。

---

## 1. 全体アーキテクチャ

### データフロー

```
Claude Code セッション終了
       │
       ▼
  stop-hook.sh (stdin で JSON を受信)
       │
       ├─ 1. init-templates.sh   … 初回のみ: tracking ディレクトリと DB を作成
       ├─ 2. backfill.py         … 初回のみ: 過去セッションを一括インポート
       ├─ 3. write-turns.py      … ターン単位トークン使用量パース → SQLite
       ├─ 4. parse_friction.py   … 摩擦イベント検出 → SQLite
       ├─ 5. parse_skills.py     … スキル実行追跡 → SQLite
       ├─ 6. parse_compactions.py… コンテキスト圧縮イベント → SQLite
       ├─ 7. generate-charts.py  … HTML ダッシュボード再生成
       └─ 8. update-prompts-index.py … key-prompts インデックス再構築
```

### ディレクトリ構成

```
src/
├── stop-hook.sh           … セッション終了時のエントリポイント (Hook)
├── write-turns.py         … ターンパーサ: user/assistant ペアリング + トークン集計
├── write-agent.py         … サブエージェント使用量集計
├── parse_friction.py      … 摩擦 (エラー・拒否・修正) 検出
├── parse_skills.py        … Skill ツール実行追跡
├── parse_compactions.py   … コンテキスト圧縮イベント検出
├── storage.py             … SQLite ストレージ層 (スキーマ定義 + CRUD API)
├── cost.py                … API コスト計算式
├── generate-charts.py     … Chart.js ダッシュボード生成 (1400行超)
├── cost-summary.py        … CLI コストサマリー出力
├── backfill.py            … 過去セッション一括取り込み
├── patch-durations.py     … ターン所要時間の補完処理
├── update-prompts-index.py… キープロンプトのインデックス + OpenMemory 連携
├── platform_utils.py      … クロスプラットフォームパスヘルパー
└── export-json.py         … JSON エクスポート
```

---

## 2. 入力データ形式: JSONL セッションログ

Claude Code は各セッションのやり取りを `~/.claude/projects/<slug>/<session_id>.jsonl` に JSONL 形式で保存する。
各行は以下のフィールドを持つ JSON オブジェクト:

| フィールド | 型 | 説明 |
|---|---|---|
| `type` | `"user"` / `"assistant"` / `"system"` | メッセージ種別 |
| `timestamp` | ISO 8601 (`"2025-01-15T10:30:00Z"`) | タイムスタンプ |
| `message` | object | `role`, `content` (ブロック配列), `usage`, `model` を含む |
| `isSidechain` | boolean | サイドチェーン (サブエージェント) メッセージか |
| `userType` | `"human"` / `"external"` / null | ユーザーメッセージの発信元 |
| `subtype` | string | system メッセージのサブタイプ (例: `"compact_boundary"`) |

### content ブロックの種類

`message.content` は以下のブロック型の配列:

- `{"type": "text", "text": "..."}` — テキスト
- `{"type": "tool_use", "id": "...", "name": "Bash", "input": {...}}` — ツール呼び出し
- `{"type": "tool_result", "tool_use_id": "...", "is_error": false, "content": "..."}` — ツール結果

### usage オブジェクト

assistant メッセージの `message.usage` に含まれるトークン量:

```json
{
  "input_tokens": 15000,
  "output_tokens": 2000,
  "cache_creation_input_tokens": 5000,
  "cache_read_input_tokens": 12000
}
```

---

## 3. パース処理の詳細

### 3.1 ターンパース (`write-turns.py`)

**目的**: JSONL からユーザー/アシスタントのペアを抽出し、ターン単位でトークン・コスト・所要時間を計算する。

#### Phase 1: `parse_transcript()` (10-42行目)

JSONL を1行ずつ読み、3つのリストを構築:

```python
msgs = []    # (role, timestamp) のリスト
usages = []  # assistant メッセージの usage dict のリスト (出現順)
model = "unknown"  # 最後に見つかったモデル名
```

**フィルタリング規則**:
- `type == "user"` かつ `isSidechain == false` → `msgs` に `("user", timestamp)` を追加
- `type == "assistant"` → `msgs` に `("assistant", timestamp)` を追加
- `message.role == "assistant"` かつ `message.usage` が存在 → `usages` に追加

#### Phase 2: `build_turn_entries()` (45-113行目)

ユーザー → アシスタントのペアリングアルゴリズム:

```
i = 0, turn_index = 0, usage_index = 0
while i < len(msgs):
    if msgs[i] が 'user':
        j = i+1 から次の 'assistant' を探す
        if 見つかった:
            user_ts = msgs[i].timestamp
            asst_ts = msgs[j].timestamp
            usage = usages[usage_index] を消費
            
            トークン量を抽出:
              input_tokens, output_tokens,
              cache_creation_input_tokens, cache_read_input_tokens
            total = input + cache_creation + cache_read + output
            
            duration = (asst_ts - user_ts).total_seconds()
            cost = compute_cost(input, output, cache_create, cache_read, model)
            
            → turn_entries に1レコード追加
            turn_index++, i = j+1
```

**ポイント**: usage リストは順番に消費される。ユーザーメッセージの間に挟まる system メッセージ等はスキップされ、次の assistant メッセージとペアリングされる。

#### Phase 3: コスト計算 (`cost.py`)

モデルごとの API リスト価格で計算:

```python
# Opus
cost = input × $15/1M + cache_create × $18.75/1M
     + cache_read × $1.50/1M + output × $75/1M

# Sonnet (デフォルト)
cost = input × $3/1M + cache_create × $3.75/1M
     + cache_read × $0.30/1M + output × $15/1M
```

モデル判定: `model` 文字列に `"opus"` が含まれれば Opus 料金、それ以外は Sonnet 料金を適用。

---

### 3.2 摩擦イベント検出 (`parse_friction.py`)

**目的**: セッション中に発生したエラー・拒否・ユーザー修正・リトライを検出・分類する。

#### パース手順

1. **1パス目**: JSONL 全体を読み込み、メッセージリストとターン境界を構築
2. **ターン境界構築**: `(user_msg_idx, assistant_msg_idx)` のペアリスト
3. **`get_turn_index(timestamp)`**: タイムスタンプがどのターン境界に含まれるかを判定
4. **2パス目**: 各行の content ブロックを走査して摩擦を検出

#### 摩擦カテゴリ (優先度順、先勝ち)

| 優先度 | カテゴリ | 検出条件 |
|---|---|---|
| 1 | `permission_denied` | エラーに `"user doesn't want to proceed"` または `"tool use was rejected"` を含む |
| 2 | `hook_blocked` | エラーに `"pretooluse:"` と `"blocked"` を両方含む |
| 3 | `cascade_error` | エラーに `"sibling tool call errored"` を含む |
| 4 | `command_failed` | ツール名が `Bash` かつ内容が `"Exit code "` で始まる |
| 5 | `tool_error` | 上記に該当しない `is_error: true` のツール結果 (キャッチオール) |
| 6 | `correction` | ユーザーメッセージが特定パターンに合致 (後述) |
| 7 | `retry` | 直前に同じツールでエラーが発生し、今回が再試行 |

#### ユーザー修正 (correction) の検出ロジック (221-239行目)

```python
# プレフィックス一致 (小文字化後)
prefixes = ['no,', 'no ', 'wrong', 'stop', 'wait', 'actually,']

# 先頭100文字以内のフレーズ一致
phrases = ["that's wrong", "not what i", "i said", "i meant"]
```

対象: `type == "user"`, `userType == "human"`, `isSidechain == false`

#### リトライ追跡メカニズム (161-170行目)

- `last_error_by_tool` 辞書でツール名ごとに最後のエラーを記録
- 同じツール名のツール結果が来たとき:
  - `is_error == false` → `retry` (resolved=True)
  - `is_error == true` → `retry` (resolved=False)

#### スキルスタック追跡 (134-156行目)

- `Skill` ツール呼び出し時に `skill_stack` にプッシュ
- 対応する `tool_result` でポップ
- 摩擦イベントには `current_skill()` (スタック最上位) が記録される

---

### 3.3 スキル実行追跡 (`parse_skills.py`)

**目的**: `Skill` ツールの呼び出しと結果をマッチングし、実行時間・成否を記録する。

#### パース手順

1. JSONL を全行読み込み
2. `tool_use` ブロックで `name == "Skill"` のものを `pending` 辞書に登録
3. `tool_result` で対応する `tool_use_id` の pending を消費

```python
# pending に登録される情報
{
    'skill_name': input.skill,      # "commit", "review-pr" 等
    'args': input.args,             # 引数文字列
    'tool_use_id': block.id,
    'timestamp': timestamp,
}

# 結果から抽出
duration = result_timestamp - use_timestamp  (秒)
success = 0 if is_error else 1
error_message = content if is_error else None
```

**未マッチ処理** (107-120行目): セッション終了時に `tool_result` が来なかった `pending` は `success=1, duration=0` として記録される。

---

### 3.4 コンテキスト圧縮検出 (`parse_compactions.py`)

**目的**: Claude Code が実行するコンテキスト圧縮イベントを検出する。

#### 検出条件

```python
obj.get('type') == 'system' and obj.get('subtype') == 'compact_boundary'
```

#### 抽出フィールド

```python
{
    'trigger': compactMetadata.trigger,    # "auto" または "manual"
    'pre_tokens': compactMetadata.preTokens,  # 圧縮前トークン数
    'turn_index': get_turn_index(timestamp),  # 圧縮が発生したターン番号
}
```

`turn_index` はターンパースと同じペアリングロジックで、タイムスタンプから逆算する。

---

## 4. ストレージ層 (`storage.py`)

### SQLite スキーマ (5テーブル + metadata)

#### `turns` テーブル (主キー: `session_id, turn_index`)

| カラム | 型 | 説明 |
|---|---|---|
| `session_id` | TEXT | セッション UUID |
| `turn_index` | INTEGER | ターン番号 (0始まり) |
| `date` | TEXT | YYYY-MM-DD |
| `project` | TEXT | プロジェクト名 |
| `turn_timestamp` | TEXT | ISO 8601 タイムスタンプ |
| `input_tokens` | INTEGER | 入力トークン数 |
| `cache_creation_tokens` | INTEGER | キャッシュ作成トークン数 |
| `cache_read_tokens` | INTEGER | キャッシュ読み取りトークン数 |
| `output_tokens` | INTEGER | 出力トークン数 |
| `total_tokens` | INTEGER | 合計トークン数 |
| `estimated_cost_usd` | REAL | 推定コスト (USD) |
| `model` | TEXT | モデル名 |
| `duration_seconds` | INTEGER | 応答時間 (秒) |

#### `agents` テーブル (自動採番)

サブエージェント実行を記録。`agent_type` (例: "Explore", "quick-fixer") ごとの集計用。

#### `skills` テーブル (自動採番)

| カラム | 型 | 説明 |
|---|---|---|
| `skill_name` | TEXT | スラッシュコマンド名 (例: "commit") |
| `args` | TEXT | 引数 |
| `tool_use_id` | TEXT | ツール呼び出し ID |
| `duration_seconds` | INTEGER | 実行時間 |
| `success` | INTEGER | 1=成功, 0=失敗 |
| `error_message` | TEXT | エラー時のメッセージ |

#### `compactions` テーブル (自動採番)

| カラム | 型 | 説明 |
|---|---|---|
| `trigger` | TEXT | "auto" / "manual" |
| `pre_tokens` | INTEGER | 圧縮前トークン数 |
| `turn_index` | INTEGER | 圧縮発生ターン番号 |

#### `friction` テーブル (自動採番)

| カラム | 型 | 説明 |
|---|---|---|
| `source` | TEXT | "main" / "subagent" |
| `agent_type` | TEXT | サブエージェント種別 |
| `category` | TEXT | 摩擦カテゴリ (7種) |
| `tool_name` | TEXT | エラーが発生したツール名 |
| `skill` | TEXT | エラー時に実行中だったスキル名 |
| `detail` | TEXT | エラー内容 (最大500文字) |
| `resolved` | INTEGER | リトライ時: 1=成功, 0=失敗, NULL=未定 |

#### `metadata` テーブル

キーバリュー形式。`schema_version` と `migrated_at` を管理。

### 書き込み戦略

| テーブル | 戦略 | 関数 |
|---|---|---|
| `turns` | `INSERT OR REPLACE` (冪等) | `upsert_turns()` |
| `agents` | 常に `INSERT` (追記) | `append_agent()` |
| `skills` | セッション単位で `DELETE` + `INSERT` | `replace_session_skills()` |
| `friction` | セッション単位で `DELETE` + `INSERT` | `replace_session_friction()` |
| `compactions` | セッション単位で `DELETE` + `INSERT` | `replace_session_compactions()` |

- WAL モード (`PRAGMA journal_mode=WAL`) で並列読み取りを許容
- 旧 JSON ファイル (`tokens.json`, `agents.json`, `friction.json`) からの自動マイグレーション対応

---

## 5. 分析・可視化 (`generate-charts.py`)

SQLite から全データを読み込み、多数の集計を行い、Chart.js を埋め込んだ HTML ダッシュボードを生成する。

### 5.1 コスト・トークン分析

- **日別コスト**: Opus / Sonnet 別のスタックバー
- **累積コスト**: 全ターンの累積折れ線
- **モデル別コスト・ターン数**: ドーナツ / バーチャート
- **トークン内訳**: input / cache_creation / cache_read / output のスタックバー
- **キャッシュヒット率**: `cache_read / total_all_tokens * 100`

### 5.2 所要時間分析

- **日別合計所要時間**: バーチャート
- **累積所要時間**: 折れ線
- **ターン所要時間ヒストグラム**: 4レンジ切替 (30s / 60s / 30m / 60m)
- **所要時間 vs コスト散布図**: ターン単位
- **Output tokens/minute 散布図**: スループット可視化

### 5.3 プロンプト分析

- **ヒューマンメッセージ数**: JSONL トランスクリプトを直接走査して計数
- **トリビアルメッセージ**: `len(text) < 40 and "?" not in text` で判定
- **キープロンプト**: `key-prompts/YYYY-MM-DD.md` ファイルから `**Category**: <cat>` を抽出
- **効率比**: `key_prompts / (total - trivial) * 100` で「有意義なプロンプト率」を算出
- **カテゴリ別分布**: bug-resolution, architecture, feature, breakthrough 等

### 5.4 エージェント分析

- **エージェント種別ごと**: コスト、呼び出し回数、ターンあたりコスト

### 5.5 スキル分析

- **スキル別呼び出し回数**: 横バーチャート
- **成功/失敗**: スタックバー
- **時系列推移**: 折れ線チャート

### 5.6 摩擦分析

- **日別摩擦数**: main / subagent 別スタックバー
- **カテゴリ別**: ドーナツチャート (7カテゴリ、色分け)
- **ツール別**: どのツールで摩擦が多いか
- **スキル別**: どのスキル実行中に摩擦が多いか
- **摩擦率トレンド**: `日別摩擦 / 日別ターン * 100` の折れ線
- **リトライ解決率**: `retry_resolved / retry_total * 100`

### 5.7 コンテキスト圧縮分析

- **日別圧縮回数**: auto / manual 別スタックバー
- **セッション内圧縮数分布**: ヒストグラム
- **圧縮前トークン散布図**: 各圧縮イベントの `pre_tokens`

---

## 6. エントリポイントとフック連携

### stop-hook.sh (セッション終了フック)

Claude Code の `hooks` 設定により、セッション終了時に自動実行される。

**入力** (stdin JSON):
```json
{
  "cwd": "/path/to/project",
  "transcript_path": "~/.claude/projects/-path-to-project/<session_id>.jsonl",
  "session_id": "abc123-...",
  "stop_hook_active": false
}
```

**処理フロー**:
1. `stop_hook_active` チェック (ループ防止)
2. `.git` を上方向に探索してプロジェクトルートを特定
3. `.claude/tracking/` が無ければ初期化 + 過去データ一括取り込み
4. 順次実行: turns → friction → skills → compactions → charts → prompts-index

### `--backfill-only` モード

SessionStart フックから呼ばれ、バックフィルのみ実行 (新データの書き込みなし)。

---

## 7. バックフィル (`backfill.py`)

過去のセッションログを一括で取り込む。

**処理ロジック**:
1. `~/.claude/projects/<slug>/*.jsonl` を全件走査
2. ファイル名 (拡張子除く) が `session_id`
3. 各セッションについて:
   - ターン数が DB 上の既存数以上 → スキップ (冪等性)
   - 不足分があれば `replace_session_turns()` で全ターン再挿入
4. 摩擦・圧縮イベントも全件再パース・再挿入
5. 最後に charts.html を再生成

---

## 8. 設計上の特徴

### 冪等性
- turns は `(session_id, turn_index)` が主キーで `INSERT OR REPLACE`
- skills, friction, compactions は `replace_session_*` でセッション単位で全削除→再挿入
- 何度実行しても同じ結果が得られる

### 旧形式からのマイグレーション
- `_maybe_migrate()` で `tokens.json` / `agents.json` / `friction.json` を検出
- SQLite へ取り込み後、`.json.migrated` にリネーム
- `metadata` テーブルの `migrated_at` でマイグレーション済みを記録

### ターンペアリングの制約
- usage リストは「出現順に消費」される。1ターン = 1 usage ブロック想定
- サイドチェーン (`isSidechain: true`) のユーザーメッセージはペアリング対象外
- assistant メッセージが見つからないユーザーメッセージはスキップされる

### 摩擦検出の優先度設計
- 先勝ち (first-match-wins) で、より具体的なカテゴリが優先される
- `cascade_error` は `last_error_by_tool` に登録しない (リトライ対象外)
- correction は `is_error` に依存せず、ユーザーメッセージ内容から直接検出

---

## 9. 出力成果物

| ファイル | 生成方法 | 内容 |
|---|---|---|
| `tracking.db` | storage.py | SQLite データベース (全5テーブル) |
| `charts.html` | generate-charts.py | Chart.js ダッシュボード (ダークテーマ) |
| `key-prompts.md` | update-prompts-index.py | キープロンプトのインデックス |
| `key-prompts/YYYY-MM-DD.md` | ユーザー手動作成 | 日別のキープロンプト記録 |
