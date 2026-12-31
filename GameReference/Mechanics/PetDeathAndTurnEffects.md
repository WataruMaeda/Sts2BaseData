# 致死ダメージ通知・ペット死亡と次ターン効果

2026-12-27、Base/src/Core を静的確認。インストール済み sts2.dll SHA-256 は 395DC11003EA6ABED934D9CE13CEC62C151715B30399A0D7805978A4E3BDBBF0。ソースとDLLの完全一致は未確認。利用例は HinamoriMod a73ce41。

- Commands/CreatureCmd と Hooks/Hook：受け手ごとに AfterDamageGiven が走る。UnblockedDamage > 0 で実損失を判定できる。死亡した受け手では AfterDamageReceived が省略される。肩代わり超過は本人の別結果になる。
- KillWithoutCheckingWinCondition の AfterDeath は死亡阻止時も呼ばれる。wasRemovalPrevented を区別する。死亡確定時もパワー整理より前なので、復活時は保持される個体と能力を確認する。DieForYouPower は個体と自身を保持する。多段攻撃中の復活と表示は実機未確認。
- Models/Cards/Unleash と Localization/DynamicVars/CalculatedDamageVar：基礎0、加算係数1、WithMultiplier でHPを返せばHP基準の攻撃になる。FromOsty は攻撃者がオスティのときだけ使う。
- Models/Powers/EnergyNextTurnPower は所有者の AfterEnergyReset で加算後に解除。ConfusedPower は単一スタック。AfterCardDrawn で基本コストが負のカードを除き CombatEnergyCosts から0〜3を抽選し SetThisCombat を呼ぶ。混乱解除だけでは変更済みコストは戻らない。
- DarkShacklesPower は TemporaryStrengthPower の負方向の派生。正の減少量を付与し、対象が参加する AfterSideTurnEnd で戻す。TEMPORARY_STRENGTH_DOWN は説明用キー。

報酬出現、既存混乱との併用、同時死亡、マルチ同期は実機未確認。

## 2026-12-27 霊圧の乱れによる一時混乱のEN補正

- 不具合: 霊圧の乱れで付与した ConfusedPower を終了時に解除しても、ドロー時の SetThisCombat による EndOfCombat 期限の補正が残り、次ターン以降もENが変更されていた。
- 根拠: 上記の ConfusedPower.AfterCardDrawn の既存解析と、Investigations/Delirium-XCost-2026-12-02.md の CardEnergyCost.SetThisTurnOrUntilPlayed(int cost, bool reduceOnly = false)・EndOfTurnCleanup・AfterCardPlayedCleanup の解析。今回は新規DLL解析なし。
- 修正: HinamoriMod `cd29c62b375b30c72b518f98cfed3f90af3328c6`（feature/v1.1.0-next-development）。日番谷専用パッチで DisturbancePower が付与した ConfusedPower の AfterCardDrawn の対象カードだけを AsyncLocal で識別し、SetThisCombat を SetThisTurnOrUntilPlayed に置換する。本体の抽選、付与解除、他の混乱・EN補正は変更しない。
- 未検証: 現行DLLで対象メソッドの再照合、全パイル・保留の終了時清掃、同ターン再ドロー、他の混乱・EN補正との共存、マルチ同期、ビルド・実機。

## 氷の還元（静的確認）
[1a2fb8b](https://github.com/WataruMaeda/HinamoriMod/commit/1a2fb8b899402f8f5127b8343bc6ece851e5e40f)。提供資料 CreatureCmd(2).cs と e491603 の DoublePrecautionPower を参照。Kill(Creature, CardModel, bool) の force は死亡阻止判定を通さず、死亡確定時の AfterDeath は呼ばれる。二重の備えで同一個体が復活し得るので Kill 前に現在HPの半分を切り捨てて保存し、復帰後に所有者へ Heal する。現行DLLとの一致、ビルド、実機での復活・同期は未確認。
