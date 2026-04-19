API ドキュメント: **POST /games** 
===============================

**概要**:  
- 新しいゲームを作成する API。リクエスト送信者は卓主権限を持つプレイヤーとなる。

**HTTP**:
- メソッド: `POST`
- パス: `{base_path}/games`
- コンテンツ型: `application/json`

**ヘッダ**:
- **`Authorization`**: 必須。値は `Bearer <access_token>` の形式（先頭/末尾は自動トリムされる）。
- **`Content-Type`**: `application/json`

**リクエストボディ（JSON スキーマ）**:
- 型: object
- プロパティ:
  - `face_type` (integer, 必須) — 勢力画像の種類（列挙値）。

    | タイプ | ドメイン値 | 説明 |
    |:---:|:---|:---|
    | 1 | `FaceType::Girls` | 娘 |
    | 2 | `FaceType::Flags` | 旗 |

  - `progress_mode` (integer, 必須) — 進行モード（列挙値）。

    | タイプ | ドメイン値 | 説明 |
    |:---:|:---|:---|
    | 1 | `ProgressMode::Scheduled` | 定時進行 |
    | 2 | `ProgressMode::Consensus` | 合意進行 |

  - `duration_type` (integer, 必須) — 期間タイプ（列挙値）。

    | タイプ | ドメイン値 | 説明 |
    |:---:|:---|:---|
    | 1 | `DurationType::Short` | 短期 |
    | 2 | `DurationType::Normal` | 通常 |

  - `start_date` (string, 必須) — 日付文字列 `"YYYY-MM-DD"`。
  - `first_period_hour` (integer, 必須) — 0〜23 の整数。
  - `requested_power` (string | null, 任意) — 小文字 1 文字コードで勢力を指定。
- 備考: 小文字の1文字コードを送信してください（例: `"f"`）。

  | 国コード | ドメイン値 (`Power`) | 説明 |
  |:---:|:---|:---|
  | `"a"` | `Power::Austria` | オーストリア |
  | `"e"` | `Power::England` | イングランド |
  | `"f"` | `Power::France` | フランス |
  | `"g"` | `Power::Germany` | ドイツ |
  | `"i"` | `Power::Italy` | イタリア |
  | `"r"` | `Power::Russia` | ロシア |
  | `"t"` | `Power::Turkey` | トルコ |
  | `null` / 未指定 | `None` | 希望なし |

- 例（最小）:
```json
{
  "face_type": 1,
  "progress_mode": 1,
  "duration_type": 1,
  "start_date": "2026-04-19",
  "first_period_hour": 12,
  "requested_power": null
}
```
- 例（requested_power 指定）:
```json
{
  "face_type": 1,
  "progress_mode": 1,
  "duration_type": 1,
  "start_date": "2026-04-19",
  "first_period_hour": 12,
  "requested_power": "f"
}
```

**成功レスポンス**:
- ステータス: `201 Created`（実装に合わせて `200 OK` でも可）
- ボディ (application/json):
```json
{
  "game_uuid": "〈作成されたゲームの UUID〉",
  "owner_user_uuid": "〈オーナーのユーザー UUID〉",
  "requested_power": "f"
}
```

**エラーと API エラー形式**:
- すべてエラーは `application/json` で次の形式を返す:
```json
{
  "code": "invalid_request | unauthorized | repository_error | internal_error",
  "message": "人間向けの説明メッセージ"
}
```
- 代表的なケース:
  - 401 Unauthorized
    - 条件: `Authorization` ヘッダが欠落 / トークンが無効 / ユーザーが見つからない
    - `code`: `unauthorized`
  - 400 Bad Request (invalid request)
    - 条件: `start_date` フォーマット不正、`first_period_hour` 範囲外、`requested_power` が許容値でない等
    - `code`: `invalid_request`
    - `message` は具体的な検証エラーを含む（例: `"requested_power is invalid"`）。
  - 500 系 (repository_error / internal_error)
    - データベース障害や予期せぬエラー時
    - `code`: `repository_error` または `internal_error`

**バリデーション詳細**:
- `start_date` は `YYYY-MM-DD` フォーマットに従うこと。パース不可の場合は 400。
- `first_period_hour` は 0〜23 の整数であること。
- `requested_power` が指定された場合、許容値は小文字の1文字コード（`a|e|f|g|i|r|t`）。その他は 400（`InvalidRequestedPower`）。
- `Authorization` ヘッダは必須。`Bearer ` プレフィックスがない、またはトークンが空なら 400。

**例: curl**:
- 希望なし:
```bash
curl -X POST '{base_path}/games' \
  -H 'Authorization: Bearer token-1' \
  -H 'Content-Type: application/json' \
  -d '{"face_type":1,"progress_mode":1,"duration_type":1,"start_date":"2026-04-19","first_period_hour":12,"requested_power":null}'
```
- 希望あり (France):
```bash
curl -X POST '{base_path}/games' \
  -H 'Authorization: Bearer token-1' \
  -H 'Content-Type: application/json' \
  -d '{"face_type":1,"progress_mode":1,"duration_type":1,"start_date":"2026-04-19","first_period_hour":12,"requested_power":"f"}'
```

**互換性 / 注意点**:
- `Authorization` はヘッダから取り出し、`Bearer ` プレフィックスを除去してトークンを利用する。

**実装ノート**:
- サーバ側は `requested_power` を受け取り、`Power` ドメイン列挙にマッピングして `CreateGameCommand.requested_power: Option<Power>` としてサービスへ渡す。
- エラーコードは API 層で `code`（上記）にマップして返す。

