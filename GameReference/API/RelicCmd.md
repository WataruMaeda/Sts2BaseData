# RelicCmd

完全修飾名 `MegaCrit.Sts2.Core.Commands.RelicCmd`

静的クラス `public static class RelicCmd`。

## 確認したソース

- ユーザー提供の逆コンパイル C# ファイル `RelicCmd(1).cs`（2026-11-29提供、全94行）。
- **本ページの処理順・シグネチャは提供されたソース本文で確認したもの。** `GameVersion.md` 記載の DLL（Steam ビルド `26660232`、2026-11-23解析）との一致は未照合。
- 本体ソース全文はリポジトリに保存せず、実装に必要なシグネチャと処理概要のみ記録する。

## 提供ソースで確認したメンバー

```csharp
public static Task<T> Obtain<T>(Player player) where T : RelicModel;
public static Task<RelicModel> Obtain(RelicModel relic, Player player, int index = -1);
public static Task Remove(RelicModel relic);
public static Task<RelicModel> Replace(RelicModel original, RelicModel replace);
public static Task Melt(RelicModel relic);
```

- `Obtain<T>(Player)`: `ModelDb.Relic<T>().ToMutable()` を `Obtain(RelicModel, Player)` に渡し、取得したレリックを `T` として返す。
- `Obtain(RelicModel, Player, int)`: 指定した可変レリックをプレイヤーの所持品に追加する。省略時の `index = -1` は末尾に追加する指定。
- `Remove(RelicModel)`: 指定されたレリックを所有者から削除する。
- `Replace(RelicModel, RelicModel)`: 元のレリックを削除し、同じ所持リスト位置に別レリックを追加する。
- `Melt(RelicModel)`: レリックは所持リストに残すが使用不能にする「溶解」。通常削除とは異なる。

## 取得時の処理順

提供された `Obtain(RelicModel relic, Player player, int index = -1)` で確認:

1. `relic.AssertMutable()` で可変インスタンスを要求する。
2. 現在マップポイントの履歴がある場合、`player.NetId` の `RelicChoices` に `ModelChoiceHistoryEntry(relic.Id, wasPicked: true)` を記録する。
3. `player.AddRelicInternal(relic, index)` によりレリックを所持品へ追加する。
4. `!relic.IsStackable` の場合、個人・共有両方のレリック抽選バッグから当該レリックを削除する（`player.RelicGrabBag`、`runState.SharedRelicGrabBag`）。
5. `LocalContext.IsMe(player)` の場合、UI取得演出・効果音・既知レリック登録（`SaveManager.Instance.MarkRelicAsSeen`）を実行する。
6. `relic.FloorAddedToDeck = runState.TotalFloor` を設定する。
7. **`await relic.AfterObtained()`** を実行して取得時の個別効果を発動する。
8. 取得したレリックモデルを返す。

## 削除・置換・溶解の処理順

### `Remove(RelicModel relic)`

1. 現在マップポイントの履歴がある場合、所有者の `RelicsRemoved` に `relic.Id` を記録する。
2. `relic.Owner.RemoveRelicInternal(relic)` で所持品から削除する。
3. **`await relic.AfterRemoved()`** を実行する。

### `Replace(RelicModel original, RelicModel replace)`

1. 元・置換先の両方で `AssertMutable()`。
2. `original.Owner` と `player.Relics.IndexOf(original)` を取得する。
3. `await Remove(original)`。
4. `await Obtain(replace, player, indexOfOriginal)`。元の所持位置を指定して追加する。

### `Melt(RelicModel relic)`

1. `relic.Owner.MeltRelicInternal(relic)` を呼ぶ。
2. **`await relic.AfterRemoved()`** を実行する。
3. このメソッド自体は `RemoveRelicInternal` を呼ばず、`RelicsRemoved` 履歴を追加しない。

## MODデバッグメニューでの利用例

以下は提供ソースのAPIに基づく**参考例（MOD内でのビルド・ゲーム内動作は未検証）**。

```csharp
// 取得時効果を含めて追加する。canonical なレリックを直接渡さず ToMutable() する。
RelicModel newRelic = ModelDb.Relic<MyRelic>().ToMutable();
await RelicCmd.Obtain(newRelic, player);

// 所持中のレリックを削除し、AfterRemoved を実行する。
RelicModel ownedRelic = player.Relics.First(r => r.Id == targetId);
await RelicCmd.Remove(ownedRelic);
```

- 任意のレリックを追加する際は、`Obtain` に渡す可変インスタンスを準備すること。
- **個別の初期化が必要なレリックは事前設定が必要。** 例えば本体 `DustyTome` は `SetupForPlayer(player)` で配布対象カードを決定する。`Obtain` 自体はレリック個別の `SetupForPlayer` を呼び出していない。
- `AfterObtained()` は所持品追加後に実行されるため、デバッグ追加でも取得時効果（カード取得など）が発生し得る。
- `Remove` と `AfterRemoved()` は、取得時に付与されたカード・HP・デッキ変更・履歴などを**自動的に完全巻き戻すと保証するAPIではない**。個別レリックの実装を確認する必要がある。
- `Melt` は所持品から消えないので、通常の「デバッグ削除」には使わない。
- 現在のマップポイント履歴・抽選バッグ・保存データに副作用がある。デバッグで使用する場合もセーブのバックアップを推奨。
- ユーザー操作から呼ぶ際の `async Task` の待機方法、ラン状態取得、イベント中のUI更新、マルチプレイ同期は別途確認する。ソースだけではメニュー表示可能な場面や安全性は保証されない。

## 未確認の範囲

- 提供ソースと現行ゲームDLLの同一性。
- `Player.AddRelicInternal` / `RemoveRelicInternal` / `MeltRelicInternal` の内部動作。
- 個別レリックの `AfterObtained`・`AfterRemoved` の具体的な巻き戻し範囲。
- イベント画面、マップ、戦闘中のデバッグ取得・削除による表示反映・ゲーム進行の整合性。
- マルチプレイ・ヘッドレス学習の実際の同期挙動。

関連資料: [RelicModel](RelicModel.md)、[PlayerCmd](PlayerCmd.md)。
