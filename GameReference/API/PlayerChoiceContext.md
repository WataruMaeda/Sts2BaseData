# PlayerChoiceContext と ThrowingPlayerChoiceContext

調査日: 2026-11-29。根拠: ユーザー提供 `Hook.cs` と `ThrowingPlayerChoiceContext.cs`（逆コンパイルソース）。元 DLL のビルド・SHAは未照合。

## 確認した使われ方

- `Hook.BeforeDamageReceived` は `choiceContext.PushModel(model)` / `PopModel(model)` を呼ぶ。**null は不可**。
- `Hook.AfterPowerAmountChanged` は `choiceContext` をそのまま `AbstractModel.AfterPowerAmountChanged` に渡す。
- `Hook.AfterEnergyReset` → `AbstractModel.AfterEnergyReset(Player)` にはコンテキストの引数がない。
- `Hook.BeforeHandDraw` → `AbstractModel.BeforeHandDraw(Player, PlayerChoiceContext, ICombatState)` にはコンテキストの引数がある。フックのディスパッチ側も `PushModel/PopModel` を行う。
- `Hook.AfterPlayerTurnStart` もコンテキストをリスナーに渡すが、ドロー**後**のフック。

## ThrowingPlayerChoiceContext

`MegaCrit.Sts2.Core.GameActions.Multiplayer.ThrowingPlayerChoiceContext : PlayerChoiceContext`

- `OwnerId => null`
- `GameActionType => null`
- `SignalPlayerChoiceBegun(...)` → `NotImplementedException`
- `SignalPlayerChoiceEnded()` → `NotImplementedException`
- クラスコメントは「下流でプレイヤー選択が**絶対に発生しない**と確信できる場合の使用」を条件とする。例としてイベント・テスト・Sleight of Flesh の起動経路が列挙されている。ただし任意の MOD や新規フックの選択まで保証するものではない。
- `null` の代替にできるが、将来的な選択発生・マルチプレイ対応まで含めると、既存の `PlayerChoiceContext` を受け取るフックを用いる方が堅牢。

## 関連資料

- [TobiumeLingeringFlame の NullContext 調査](../Investigations/TobiumeLingeringFlame-NullContext-2026-11-29.md)
- [SleightOfFleshPower](../Powers/SleightOfFleshPower.md)
- [TurnLifecycle](../Mechanics/TurnLifecycle.md)

出典ファイルSHA-256:
- `Hook.cs`: `b048db317d7d628dde6fc3e638fc81a863d036f9a7c779dba1d57ebef5ac3bd1`
- `ThrowingPlayerChoiceContext.cs`: `bb6289f5a2672fd2948ea1081ea556c3756afb1b04c5a83440b442580dafcfe5`

逆コンパイルされたゲーム本体ソース全文は保存していない。
