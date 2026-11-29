# 調査記録: TobiumeLingeringFlame の火傷付与時 NullReferenceException

- 調査日: 2026-11-29
- 対象 MOD: `WataruMaeda/HinamoriMod`
- 検出環境: `WataruMaeda/AIDefect` の雛森AI学習（ユーザー報告）
- エラー: `System.NullReferenceException`
- 判断: **渡した null の PlayerChoiceContext が追加ダメージのフックに伝播し、`Hook.BeforeDamageReceived` で参照されることが根本原因**。提示されたスタックトレースと逆コンパイルされた実装は整合する。その他の独立した不具合がないこと、実機再現は未確認。
- 本体バージョン: この解析で受領した3つの逆コンパイルファイルに元DLLのハッシュの記録はない。既存の [GameVersion](../GameVersion.md) にある `26660232` / SHA-256 は**既存資料の値**であり、受領ファイルと一致したと検証したものではない。

## 事象と原因経路

```text
TobiumeLingeringFlame.AfterEnergyReset(Player)
  PowerCmd.Apply<BurnPower>(null, enemy, 1, Owner.Creature, null)
    PowerCmd.ModifyAmount (既存火傷のスタック増加、ユーザー提供スタックトレース)
      Hook.AfterPowerAmountChanged(choiceContext=null, ...)
        SleightOfFleshPower.AfterPowerAmountChanged(null, ...)
          CreatureCmd.Damage(null, power.Owner, Amount, Unpowered, Owner)
            Hook.BeforeDamageReceived(null, ...)
              choiceContext.PushModel(model)  ← NullReferenceException
```

1. レリックが `PlayerChoiceContext` に `null` を渡している。`applier=Owner.Creature` は正常な付与主体。`cardSource=null` はレリック由来のため自然で、今回の例外原因ではない。
2. `SleightOfFleshPower.AfterPowerAmountChanged` は、**量が0以外・デバフ・対象が敵・付与者がこのパワーの Owner・一時パワーでない**場合に、敵に `Amount` 分の `ValueProp.Unpowered` ダメージを与える。受け取った `choiceContext` をそのまま `CreatureCmd.Damage` に渡す。
3. `Hook.AfterPowerAmountChanged` は受け取った `choiceContext` をリスナーへそのまま渡す。
4. `Hook.BeforeDamageReceived` はリスナー列挙中に **`choiceContext.PushModel(model)`** を無条件に呼ぶ。ここまで `null` が伝播すれば `NullReferenceException`。スタックトレースの最下段とも一致する。

## 受領した逆コンパイルソース（本調査の根拠）

| ファイル（ユーザー提供） | 確認したメソッド・箇所 | 受領ファイルの SHA-256 |
| --- | --- | --- |
| `SleightOfFleshPower.cs` | `AfterPowerAmountChanged`（行21–27） | `40f23419d020bd8289e62e9cf98e605704efce49b434c463b86b4ec66f1dfffd` |
| `Hook.cs` | `AfterEnergyReset`（行554–565）、`BeforeHandDraw`（639–654）、`AfterPowerAmountChanged`（1071–1078）、`BeforeDamageReceived`（454–463） | `b048db317d7d628dde6fc3e638fc81a863d036f9a7c779dba1d57ebef5ac3bd1` |
| `ThrowingPlayerChoiceContext.cs` | クラス定義（行16–29）と用途の説明（行8–15） | `bb6289f5a2672fd2948ea1081ea556c3756afb1b04c5a83440b442580dafcfe5` |

著作権・リポジトリ運用ルールを考慮し、逆コンパイルされた `Hook.cs` 全2683行などの**本体ソース全文は格納しない**。再調査時は上記メソッド名・行番号・ハッシュと後述の要約を使用する。

### 問題を特定する最小コード断片

受領 `SleightOfFleshPower.cs` 内の追加ダメージ:
```csharp
await CreatureCmd.Damage(choiceContext, power.Owner, Amount, ValueProp.Unpowered, Owner);
```

受領 `Hook.cs` 内のダメージ受領前フック:
```csharp
choiceContext.PushModel(model);
await model.BeforeDamageReceived(choiceContext, target, amount, props, dealer, cardSource);
choiceContext.PopModel(model);
```

## ターン開始の時系列

`Hook.AfterEnergyReset(ICombatState, Player)` は `AfterEnergyReset(player)` を呼ぶが、`PlayerChoiceContext` を提供しない。
`Hook.BeforeHandDraw(ICombatState, Player, PlayerChoiceContext)` は、リスナーの `BeforeHandDraw(player, playerChoiceContext, combatState)` に**実際の**コンテキストを提供し、`PushModel/PopModel` で前後を囲む。

既存資料 [TurnLifecycle](../Mechanics/TurnLifecycle.md) の確認済み順序:
`AfterEnergyReset` → `BeforeHandDraw` → ドロー → `AfterPlayerTurnStart`。

元レリックは所有者・生存・CombatState・生存敵の条件を確認しており、ランダム対象は `player.RunState.Rng.CombatCardGeneration.NextItem(enemies)`。対象クリーチャーの null は直接の原因を示す証拠なし。

## 根本修正方針

**推奨: `TobiumeLingeringFlame` の処理を `AfterEnergyReset(Player)` から `BeforeHandDraw(Player, PlayerChoiceContext, ICombatState)` に移し、取得した本物の `choiceContext` を `PowerCmd.Apply<BurnPower>` へ渡す。**

- 例外を握りつぶさず、上下流のフック全体が必要とするコンテキストを供給する。
- ターン開始・手札を引く前・所有者にのみ1回という性質を維持する。ただし発動順は EN リセット直後からドロー直前へ**変わる**ので、他のターン開始フックとの相互作用を要確認。
- `applier=Owner.Creature` と `cardSource=null`、対象選択、火傷1付与は変更しない。
- `new ThrowingPlayerChoiceContext()` を `AfterEnergyReset` で渡す最小変更も null は回避できる。ただしプレイヤー選択が生じる場合に `NotImplementedException` を投げ、`OwnerId` と `GameActionType` も null のため、汎用修正としては実コンテキストを持つフックへ移す方が堅牢。

## 修正実装（HinamoriMod）

- 対象ブランチ: [fix/tobiume-lingering-flame-null-context](https://github.com/WataruMaeda/HinamoriMod/tree/fix/tobiume-lingering-flame-null-context)
- 基点: `Ver.1.0.0`（本体の基準版は変更していない）
- コミット: [`bc5df063a89b4a807d64c28ac4f026a215c77c8d`](https://github.com/WataruMaeda/HinamoriMod/commit/bc5df063a89b4a807d64c28ac4f026a215c77c8d)
- 変更: `HinamoriModCode/Relics/TobiumeLingeringFlame.cs` のみ。
- 実装: `AfterEnergyReset(Player)` を `BeforeHandDraw(Player, PlayerChoiceContext, ICombatState)` に変更し、`PowerCmd.Apply<BurnPower>` に受け取った `choiceContext` を渡す。指定戦闘との同一性チェックを追加。対象選択・RNG・付与量・付与者・cardSource は維持。
- GitHub 確認: `Ver.1.0.0` 比で1コミット進み、差分ファイルはこの1つ。ソースの再取得と差分比較を実施。
- **未検証:** `dotnet build`、ゲーム実行、AIDefect実行、マルチプレイ実行。元の例外が実機で消えたことは未確認。

## 通常ゲーム・ヘッドレス・マルチプレイ確認

- **通常ゲーム:** フックの C# 上の伝播経路は確認。修正後のゲーム実動作・ビルドは未確認。
- **AIDefect ヘッドレス:** 今回のスタックトレースはユーザー報告。どちらの環境でもこの `null` が `BeforeDamageReceived` へ届けば同じ例外を起こし得る。ヘッドレス固有の初期化差、選択処理、再現条件は未確認。
- **マルチプレイ:** `BeforeHandDraw` が渡す `PlayerChoiceContext` を維持すれば、`null` のまま入るよりフック連鎖に適合する。ただし同期・他プレイヤー同時処理・乱数一致・切断復帰の実証は未確認。
- **テスト項目:** 火傷がない敵への新規付与／火傷既存の敵への再付与、`SleightOfFleshPower` あり・なし、敵単体・複数、敵が追加ダメージで死亡、ソロ、マルチ、AIDefect の各ケース。

## 出典

- **ユーザー提供:** `SleightOfFleshPower.cs`、`Hook.cs`、`ThrowingPlayerChoiceContext.cs`（2026-11-29）。逆コンパイル元DLLのビルド・SHAは受領ファイルからは確認不能。
- **MOD コード:** [TobiumeLingeringFlame.cs](https://github.com/WataruMaeda/HinamoriMod/blob/Ver.1.0.0/HinamoriModCode/Relics/TobiumeLingeringFlame.cs)。
- **既存解析:** [PowerApplication](../Mechanics/PowerApplication.md)、[TurnLifecycle](../Mechanics/TurnLifecycle.md)、[PowerCmd](../API/PowerCmd.md)。
