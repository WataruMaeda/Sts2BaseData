# 致死ダメージ通知・ペット死亡と次ターン効果

2026-12-27、Base/src/Core を静的確認。インストール済み sts2.dll SHA-256 は 395DC11003EA6ABED934D9CE13CEC62C151715B30399A0D7805978A4E3BDBBF0。ソースとDLLの完全一致は未確認。利用例は HinamoriMod a73ce41。

- Commands/CreatureCmd と Hooks/Hook：受け手ごとに AfterDamageGiven が走る。UnblockedDamage > 0 で実損失を判定できる。死亡した受け手では AfterDamageReceived が省略される。肩代わり超過は本人の別結果になる。
- KillWithoutCheckingWinCondition の AfterDeath は死亡阻止時も呼ばれる。wasRemovalPrevented を区別する。死亡確定時もパワー整理より前なので、復活時は保持される個体と能力を確認する。DieForYouPower は個体と自身を保持する。多段攻撃中の復活と表示は実機未確認。
- Models/Cards/Unleash と Localization/DynamicVars/CalculatedDamageVar：基礎0、加算係数1、WithMultiplier でHPを返せばHP基準の攻撃になる。FromOsty は攻撃者がオスティのときだけ使う。
- Models/Powers/EnergyNextTurnPower は所有者の AfterEnergyReset で加算後に解除。ConfusedPower は単一スタック。AfterCardDrawn で基本コストが負のカードを除き CombatEnergyCosts から0〜3を抽選し SetThisCombat を呼ぶ。混乱解除だけでは変更済みコストは戻らない。
- DarkShacklesPower は TemporaryStrengthPower の負方向の派生。正の減少量を付与し、対象が参加する AfterSideTurnEnd で戻す。TEMPORARY_STRENGTH_DOWN は説明用キー。

報酬出現、既存混乱との併用、同時死亡、マルチ同期は実機未確認。
