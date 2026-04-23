# POST /games

## 概要
- **新しいゲームを作成**する API
- リクエスト送信者は卓主権限を持つプレイヤーになる

## HTTP
- **Method**: `POST`
- **Path**: `/games`
- **Content-Type**: `application/json`

## ヘッダ
- **Authorization**: 必須（`Bearer <access_token>`）
- **Content-Type**: `application/json`

## リクエストボディ

### 型
- `object`

### 必須パラメータ
- `face_type` (`integer`)
- `duration_type` (`integer`)
- `start_date` (`string`)
- `first_period_hour` (`integer`)

### 任意パラメータ
- `requested_power` (`string | null`)

### 値定義

#### `face_type`
- `1` = `FaceType::Girls`（娘）
- `2` = `FaceType::Flags`（旗）

#### `duration_type`
- `1` = `DurationType::Short`（短期）
- `2` = `DurationType::Normal`（通常）

#### `start_date`
- 形式: `YYYY-MM-DD`
- 意味: 開始日（JST）

#### `first_period_hour`
- 範囲: `0`〜`23`
- 意味: 開始時刻（JST）

#### `requested_power`
- 未指定または `null` は希望なし
- 受理値:
  - 1文字コード: `"a" | "e" | "f" | "g" | "i" | "r" | "t"`
  - 国名文字列: `"Austria" | "England" | "France" | "Germany" | "Italy" | "Russia" | "Turkey"`
- 上記以外は `invalid_request`

## バリデーション詳細
- `start_date` は `YYYY-MM-DD` 形式
- `first_period_hour` は `0`〜`23`
- `start_date + first_period_hour`（JST）が現在時刻より30分後以降であること  

## リクエスト例

### 最小
```json
{
  "face_type": 1,
  "duration_type": 1,
  "start_date": "2026-04-19",
  "first_period_hour": 12,
  "requested_power": null
}
```

### requested_power（1文字コード）
```json
{
  "face_type": 1,
  "duration_type": 1,
  "start_date": "2026-04-19",
  "first_period_hour": 12,
  "requested_power": "f"
}
```

### requested_power（国名）
```json
{
  "face_type": 1,
  "duration_type": 1,
  "start_date": "2026-04-19",
  "first_period_hour": 12,
  "requested_power": "France"
}
```

## 成功レスポンス
- **Status**: `201 Created`

```json
{
  "game_uuid": "作成されたゲームの UUID",
  "owner_user_uuid": "オーナーのユーザー UUID",
  "requested_power": "France"
}
```

注意:
- `requested_power` はレスポンスで国名文字列を返す（例: `"France"`）
- 希望なしは `null`

## エラー形式（共通）
```json
{
  "code": "invalid_request | unauthorized | repository_error | internal_error",
  "message": "人間向け説明"
}
```

## 全エラーケース

### `400 Bad Request` — `code: invalid_request`

#### Authorization ヘッダ関連
| 条件 | message |
|------|---------|
| **Authorization ヘッダ欠落** | `"authorization header is required"` |
| **Authorization 形式不正**（`Bearer ` プレフィックスなし）| `"authorization must start with 'Bearer <token>'"` |
| **アクセストークン空**（`Bearer ` 後が空文字）| `"access token is required"` |

#### リクエストボディ検証 — 列挙値
| 条件 | message |
|------|---------|
| **`face_type` が無効な値** | `"face_type is invalid"` |
| **`duration_type` が無効な値** | `"duration_type is invalid"` |

#### リクエストボディ検証 — 日時
| 条件 | message |
|------|---------|
| **`start_date` フォーマット不正**（`YYYY-MM-DD` 以外） | `"start_date is invalid (expected YYYY-MM-DD)"` |
| **`first_period_hour` 範囲外**（`0`〜`23` 以外） | `"first_period_hour must be between 0 and 23"` |

#### リクエストボディ検証 — 国コード
| 条件 | message |
|------|---------|
| **`requested_power` 不正**（許容値以外） | `"requested_power is invalid"` |

#### サービス層から返される
| 条件 | message |
|------|---------|
| **その他の無効リクエスト** | サービス層が発行するメッセージ |

---

### `401 Unauthorized` — `code: unauthorized`

| 条件 | message |
|------|---------|
| **アクセストークン無効**（DB未登録） | `"unauthorized"` |
| **ユーザーレコード未見つかり** | `"unauthorized"` |

---

### `500 Internal Server Error` — `code: repository_error`

| 条件 | message |
|------|---------|
| **ユーザー NotFound**（find_by_access_token で未検出） | `"repository error: record not found"` |
| **重複キー**（ゲーム作成時に競合） | `"repository error: record conflict"` |
| **データベース接続失敗** | `"repository error: repository unavailable: <詳細>"` |
| **その他のリポジトリエラー** | リポジトリが発行するメッセージ |

---

### `500 Internal Server Error` — `code: internal_error`

| 条件 | message |
|------|---------|
| **ゲーム作成後のオーナー検索失敗** | `"internal error: created game is missing an owner player"` |
| **JST タイムゾーン構築失敗** | `"internal error: failed to build JST timezone offset"` |
| **JST ローカル時間変換失敗** | `"internal error: failed to convert next_update from JST local time"` |
| **その他の予期せぬエラー** | `"internal error: <詳細>"` |


## curl

### 希望なし
```bash
curl -X POST '{base_path}/games' \
  -H 'Authorization: Bearer token-1' \
  -H 'Content-Type: application/json' \
  -d '{"face_type":1,"duration_type":1,"start_date":"2026-04-19","first_period_hour":12,"requested_power":null}'
```

### 希望あり
```bash
curl -X POST '{base_path}/games' \
  -H 'Authorization: Bearer token-1' \
  -H 'Content-Type: application/json' \
  -d '{"face_type":1,"duration_type":1,"start_date":"2026-04-19","first_period_hour":12,"requested_power":"France"}'
```
