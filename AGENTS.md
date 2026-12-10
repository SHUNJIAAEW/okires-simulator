# OKIRES2026 シミュレーター 開発ルール

## 🔒 訂正・修正後は毎回Codexで検証（義務）

このプロジェクトでバグ修正・ルール訂正・仕様変更を行ったら、**毎回・必ず**以下を1サイクルとして実施すること（ユーザー指示・常時義務）。自己確認だけで「直したつもり」にしない。

1. 修正を実装する
2. `npm run lint` と `npm run build` を通す
3. **Codexでレビュー**して、各修正点が正しく実装され副作用が無いかを確認する（モデルは GPT-6.2 Astra。`codex exec` は `.codex/config.toml` の `review_model` を使わないため `--model` で指定する）：
   ```bash
   codex exec --model gpt-6.2-astra --sandbox read-only --cd "/Users/shunjiabe/dev/clients/okires" \
     "<修正点を列挙>。各修正が正しく実装され副作用・抜け道が無いか確認してください。確認や質問は不要で具体的に指摘してください。"
   ```
4. Codexが指摘した抜け道・見落としも修正し、再度Codexまたは実機で確認する
5. 「何を直し」「Codexがどう確認したか」を必ずユーザーに報告する
6. デプロイ後はキャッシュに注意し、ユーザーへハードリフレッシュ（⌘⇧R）を案内する

> 背景：過去に修正が未反映/不完全（容量倍率の抜け道、フェーズ判定の見落とし、本番キャッシュ未反映など）で同じ指摘が繰り返された。第三者(Codex)検証を必須化して再発を防ぐ。

## メモ
- ルールエンジン: `src/gameEngine.ts` / 定数: `src/constants.ts` / 型: `src/types.ts`
- 便の時刻表: `src/timetable.ts` / マニュアル ver4.0 の文字起こし: `docs/manual-v4.0-transcript.md`
- 検査（修正のたびに実行）: `npx tsx scripts/rules-check.mts` / `npx tsx scripts/sim-check.mts` / `npx tsx scripts/fuzz-check.mts`
- 機密（.env/APIキー）はコミットしない。本番デプロイは `vercel --prod`。

## 部署（`.claude/agents/`）

作業の種類に応じて、次の部署（サブエージェント）に任せる。部署を呼ぶのはこのセッション（オーケストレーター）だけで、部署同士は呼び合わない。上の「毎回Codexで検証」の流れは、実装（engine / display）→ 検証（verifier）→ 指摘があれば実装に戻す、の順で回す。

| 部署 | 任せる作業 |
|---|---|
| `okires-manual-analyst` | 新しい版のマニュアルや指摘と実装の食い違いを、章番号つきのギャップ表（`docs/gap-v4.0.md`）にまとめる。コードは直さない |
| `okires-engine` | ルールエンジンの訂正と不具合修正、回帰検査の追加 |
| `okires-display` | 地図・日別ログ・日報PDF・結果画面・状態カード。判定ロジックは変えない |
| `okires-verifier` | lint/build・検査スクリプト・Codex レビューで確認し、PASS / 要修正 / 未完了 を返す。コードは直さない |

本番デプロイ（`vercel --prod`）は、検証が PASS したあと、人の承認を得てからこのセッションが行う。
