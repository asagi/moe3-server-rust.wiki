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
- `1` = `FaceType::Girls`
- `2` = `FaceType::Flags`

#### `duration_type`
- `1` = `DurationType::Short`
- `2` = `DurationType::Normal`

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
  "code": "invalid_request" | "unauthorized" | "repository_error" | "internal_error",
  "message": "人間向け説明"
}
```

### 代表ケース
- `400 Bad Request`
  - Authorization 欠落
  - Authorization 形式不正
  - アクセストークン空
  - `start_date` フォーマット不正
  - `first_period_hour` 範囲外
  - `requested_power` 不正
  - `code = invalid_request`
- `401 Unauthorized`
  - トークン無効
  - ユーザー未特定
  - `code = unauthorized`
- `500 Internal Server Error`
  - `repository_error`
  - `internal_error`

## バリデーション詳細
- `start_date` は `YYYY-MM-DD` 形式
- `first_period_hour` は `0`〜`23`
- `start_date + first_period_hour`（JST）が現在時刻より30分後以降であること  
  - この項目は issue 管理中のため記述維持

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
