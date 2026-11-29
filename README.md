# denpa-dt295-patches

denpa 本体は上流（`danything/denpa`）のまま使い、DT295 チューナー向けの改造だけを
パッチとして管理するリポジトリ。

dt295-agent と同じ思想 — 上流を直接 fork せず、差分だけを持つ — で、
denpa の頻繁なアップデートに追従しやすくする。

## 方式

```
上流 denpa (tag)  →  patches/*.patch を順に適用  →  ビルド / デプロイ
```

- denpa 本体のソースはこのリポジトリに置かない（上流から取得する）
- 改造は `patches/` の差分ファイルだけを管理する
- 上流の新しいバージョンが出たら `upstream.version` を更新し、
  パッチが衝突したときだけ `scripts/rebase.sh` で直す

## 改造内容（パッチの論点）

| パッチ | 内容 |
|---|---|
| `0001-denpa-multiagent.patch` | 複数エージェント対応（平文 http 許可 / 平文では TLS ペアリングをスキップ / CS network_id 7→6 正規化）。再生 UI は上流標準。

### 廃止したパッチ

- `0001-dt295-customizations.patch` — 再生 UI の画質プリセット改造。標準化に伴い削除。
- `0002-channel-remap.patch` — `DENPA_CHANNEL_REMAP` による局名読み替え。DT295 公式エージェントが実局名を扱えるため不要。

## 追従済み上流バージョン

`upstream.version` を参照（現在: `2.66.0`）。

## 使い方

```bash
# 上流を取得してパッチを適用 → ビルド用ツリーを作る
./scripts/apply.sh /path/to/output

# 上流を新しいバージョンに上げる（パッチが衝突したら手で直す）
./scripts/rebase.sh 2.52.0
```

## 既存 fork との関係

- 既存の `rk2kk/denpa` fork は当面残す（移行が終わるまで並行運用）
- このリポジトリが安定したら fork をアーカイブする予定

## ライセンス

元の denpa に準ずる（AGPL-3.0）。
