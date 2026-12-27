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

## 2026-12-27 複数ペットの表示配置

- 実機画像: ビャードが同伴すると、氷の人形とプレイヤーの絵・HPバーが再び重なった。既存MODは NCreatureVisuals.Ready の遅延処理で NCreature のX座標に200を一度加算していた。追加ペットによる本体のレイアウト更新を追跡しないことが問題候補。正確な本体レイアウトの呼び出し順は未解析。
- APIの補足確認: Alchyr/BaseLib-StS2 のソース `549bda652283239814fa4c5497bd33a8f5595fdf` の Patches/Features/CustomTargetType.cs、Patches/Fixes/AnyPlayerCardTargetingPatches.cs で `Creature.PetOwner`（Player）、`NCombatRoom.Instance.CreatureNodes`、`NCreature.Entity` を利用していることを確認。ゲームDLLとの再照合は未実施。NCreature.Visuals.Bounds は既存の氷スロット表示でも利用している。
- HinamoriMod `cc572ec0fb0cec180a89650357092ce3f4a5bdd0`（feature/v1.1.0-next-development）では所有者と他の生存表示ノードのBoundsをビューポート座標で比較し、右側優先で空き区間を探す日番谷専用の表示処理に変更。人形全体のみ差分移動し、左右どちらも空きがない場合は無理に移動しない。オスティ本体の配置処理の流用・同一性は未確認。
- 区間探索のPython相当テスト5シナリオとランダム2,000件成功。C#ビルド、実機、現行DLL、複数ペット・マルチ・解像度・アニメーションとの共存は未確認。
