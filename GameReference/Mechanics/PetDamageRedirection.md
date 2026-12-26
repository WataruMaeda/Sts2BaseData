# ペットの召喚と攻撃の肩代わり

2026-12-26 に Base/src/Core 以下を静的確認。ローカル sts2.dll の SHA-256 は 395DC11003EA6ABED934D9CE13CEC62C151715B30399A0D7805978A4E3BDBBF0。ソースと DLL の完全一致、実機とマルチプレイは未確認。

## 召喚と復活

- Commands/PlayerCmd.AddPet<T> は MonsterModel の可変個体を所有者の陣営に作り、PlayerCombatState.AddPetInternal で所有者と死亡イベントを登録してから CreatureCmd.Add を実行する。検索は所有者の PlayerCombatState.GetPet<T>() で行える。
- Commands/OstyCmd.Summon は Osty 型を前提とする。生存中は CreatureCmd.GainMaxHp で最大HPを増やし同量を回復する。初回は AddPet 後に DieForYouPower を付与。死亡済みなら既存個体を再登録。初回と復活時は SetMaxHp と Heal を使う。オスティ固有の履歴、召喚補正、復活通知や拡縮を他のペットにも適用するかは別途判断する。
- Entities/Players/PlayerCombatState.OnPetDied は死亡時の戦闘除外が許可された場合だけ登録を外す。DieForYouPower は自身の持ち主の除外と死亡による自身の解除を抑止する。死亡個体が残るので存在と生存を区別する。

## ダメージ処理

Models/Powers/DieForYouPower.ModifyUnblockedDamageTarget は対象がペットの所有者で、ペットが生存し、ValueProp が Move かつ Unpowered でないときだけ対象をペットに変更する。Commands/CreatureCmd はブロックと BeforeOsty 補正の後に対象を決め、AfterOsty 補正を適用する。肩代わり先の OverkillDamage は元の対象に戻る。手動で超過分を再度与えない。

## 初回ターン

Combat/CombatManager は BeforeCombatStart の後に初回 StartTurn を実行する。Models/Relics/PhylacteryUnbound は BeforeCombatStart と AfterSideTurnStart の両方で召喚する。後者は participants に所有者がいる場合だけ発動し、初回除外はない。初回に両方の値を加算する設計となる。
