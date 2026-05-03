# PUT /admin/games/{id}/draw-proposal

## 概要

卓主が自分の卓に対して講和終了フラグを宣言・撤回する API です。

| 項目 | 内容 |
|---|---|
| メソッド | `PUT` |
| パス | `/admin/games/{id}/draw-proposal` |
| 認証 | Bearer トークン（必須） |

---

## リクエスト

### パスパラメータ

| パラメータ | 型 | 必須 | 説明 |
|---|---|---|---|
| `id` | UUID (v7) | ✓ | 対象の卓の UUID |

### ヘッダ

| ヘッダ | 必須 | 説明 |
|---|---|---|
| `Authorization` | ✓ | `Bearer <アクセストークン>` 形式。スキーム部分は大文字小文字を問わない |
| `Content-Type` | ✓ | `application/json` |

### ボディ

```json
{
  "draw_proposal": true
}
```

| フィールド | 型 | 必須 | 説明 |
|---|---|---|---|
| `draw_proposal` | boolean | ✓ | `true` で講和宣言、`false` で撤回 |

---

## レスポンス

### 成功時 — `200 OK`

```json
{
  "game_uuid": "019715e1-b123-7abc-8def-000000000001",
  "draw_proposal": true
}
```

| フィールド | 型 | 説明 |
|---|---|---|
| `game_uuid` | UUID | 対象の卓の UUID |
| `draw_proposal` | boolean | リクエストで指定した値をそのまま返す |

> **Note:** 既にフラグが同じ値の場合もステータスコード `200` を返します（べき等）。DB 更新もメッセージ追記も行われません。

---

## エラーレスポンス

エラー時は以下の JSON を返します。

```json
{
  "code": "<エラーコード>",
  "message": "<エラーメッセージ>"
}
```

| HTTP ステータス | `code` | 発生条件 |
|---|---|---|
| `400 Bad Request` | `invalid_request` | `Authorization` ヘッダが空／形式が不正（Bearer でない）／トークンが空白のみ／`{id}` が有効な UUID でない |
| `401 Unauthorized` | `unauthorized` | トークンに対応するユーザーが存在しない |
| `403 Forbidden` | `forbidden` | リクエストしたユーザーが当該卓の卓主でない、または現在のフェイズがメインフェイズ（春命令／秋命令）以外 |
| `404 Not Found` | `not_found` | 指定した UUID の卓が存在しない |
| `500 Internal Server Error` | `repository_error` | DB アクセスエラーなどサーバー内部エラー |

---

## ビジネスルール

1. **卓主のみ操作可能** — `Authorization` トークンで識別されたユーザーが、対象の卓の卓主でなければ `403 Forbidden` を返します。
2. **メインフェイズ制限** — 現在の最新フェイズが `SpringMain`（春命令）または `FallMain`（秋命令）でない場合は `403 Forbidden` を返します。`Ready`・各退却フェイズ・調整フェイズ中の操作はできません。
3. **べき等性** — 現在のフラグ値とリクエスト値が等しい場合、DB 更新・メッセージ追記は行わず `200 OK` を返します。
4. **システムメッセージ** — フラグ値が変化した場合のみ、当該卓のメッセージ DB に以下のシステム通知が追記されます。

   | 操作 | カタログ値 | メッセージ本文 |
   |---|---|---|
   | 宣言（`true`） | `draw_proposed` | 卓主によって講和が宣言されました。 |
   | 撤回（`false`） | `draw_rescinded` | 卓主によって講和が撤回されました。 |

5. **排他制御** — 本 API はサーバー全体の `game_update_lock` を取得した上で実行されます。同時リクエストによる競合は発生しません。

---

## シーケンス

```
クライアント                          サーバー
    |                                    |
    |-- PUT /admin/games/{id}/draw-proposal -->|
    |                                    |
    |                      game_update_lock 取得
    |                      Bearer トークン検証
    |                      ユーザー取得（未存在 → 401）
    |                      卓取得（未存在 → 404）
    |                      卓主チェック（非卓主 → 403）
    |                      フェイズチェック（非メイン → 403）
    |                      フラグ比較（同値 → 変更なし）
    |                      game.players[owner].is_accepting_draw 更新
    |                      DB 保存
    |                      システムメッセージ追記
    |                      game_update_lock 解放
    |                                    |
    |<--------- 200 OK { game_uuid, draw_proposal } ----|
```

---

## サンプル

### 講和宣言

```bash
curl -X PUT https://example.com/admin/games/019715e1-b123-7abc-8def-000000000001/draw-proposal \
  -H "Authorization: Bearer your-access-token" \
  -H "Content-Type: application/json" \
  -d '{"draw_proposal": true}'
```

**レスポンス**

```json
{
  "game_uuid": "019715e1-b123-7abc-8def-000000000001",
  "draw_proposal": true
}
```

### 撤回

```bash
curl -X PUT https://example.com/admin/games/019715e1-b123-7abc-8def-000000000001/draw-proposal \
  -H "Authorization: Bearer your-access-token" \
  -H "Content-Type: application/json" \
  -d '{"draw_proposal": false}'
```

**レスポンス**

```json
{
  "game_uuid": "019715e1-b123-7abc-8def-000000000001",
  "draw_proposal": false
}
```

### 非卓主による操作（エラー）

```json
{
  "code": "forbidden",
  "message": "user is not the owner of this game"
}
```

### メインフェイズ以外での操作（エラー）

```json
{
  "code": "forbidden",
  "message": "draw proposal can only be set during a main phase"
}
```
