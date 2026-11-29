# SleightOfFleshPower — デバフ付与時の追撃

調査日: 2026-11-29。根拠: ユーザー提供の `SleightOfFleshPower.cs`（ILSpy C# 逆コンパイルと思われる形式）。元 DLL のビルド・SHAは**未照合**。既存 [GameVersion](../GameVersion.md) の解析対象との一致を保証しない。

## 確認した実装

- `MegaCrit.Sts2.Core.Models.Powers.SleightOfFleshPower : PowerModel`
- `Type = PowerType.Buff`、`StackType = PowerStackType.Counter`
- フック: `Task AfterPowerAmountChanged(PlayerChoiceContext choiceContext, PowerModel power, decimal amount, Creature? applier, CardModel? cardSource)`
- 発動条件（すべて成立）:
  - 変化量 `amount != 0m`
  - `power.GetTypeForAmount(amount) == PowerType.Debuff`
  - `power.Owner.IsEnemy`
  - `applier == Owner`（このパワーの所有者による付与）
  - `power is not ITemporaryPower`
- 条件成立時: `Flash()` し、`CreatureCmd.Damage(choiceContext, power.Owner, Amount, ValueProp.Unpowered, Owner)` を呼ぶ。
- **重大な注意:** `choiceContext` を差し替えずそのまま下流へ渡す。付与元 `PowerCmd.Apply` が `null` を渡した場合、ダメージの `Hook.BeforeDamageReceived` で null 参照が発生し得る。詳細は [不具合調査記録](../Investigations/TobiumeLingeringFlame-NullContext-2026-11-29.md)。

## 関連フック

- `Hook.AfterPowerAmountChanged` は `choiceContext` をそのまま各 `AbstractModel.AfterPowerAmountChanged` へ送る。
- `Hook.BeforeDamageReceived` は `choiceContext.PushModel(model)` などを呼ぶため、null を許容しない。
- `Hook.AfterEnergyReset` は `PlayerChoiceContext` を引数に持たない。
- `Hook.BeforeHandDraw` は本物の `PlayerChoiceContext` を引数に持ちリスナーへ渡す。

## 出典と検証上の制約

受領ファイル `SleightOfFleshPower.cs` SHA-256: `40f23419d020bd8289e62e9cf98e605704efce49b434c463b86b4ec66f1dfffd`。元データの全文は保存せず、上記の条件とメソッド呼出しを解析資料として保存。ソロ・マルチ・ヘッドレス実機での発動確認は未実施。
