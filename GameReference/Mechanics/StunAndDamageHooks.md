# スタンと被ダメージ補正の調査

2026-12-26、Base/src/Core と現行 sts2.dll（SHA-256 395DC11003EA6ABED934D9CE13CEC62C151715B30399A0D7805978A4E3BDBBF0）を参照。HinamoriMod 6fd0c00、8d3885e で使用。ビルドと確率・軽減計算の確認まで。実機、他MODとの共存、同期は未確認。

## 現行DLLのメタデータとILで確認

- Hook.ModifyDamage の引数名は runState, combatState, target, dealer, damage, props, cardSource, cardPlay, modifyDamageHookType, previewMode, modifiers。現行 CreatureCmd.Damage の状態機械では ModifyDamage → AfterModifyingDamageAmount → GetDamageResults の順。Base の本体内に直接ブロック計算を含む版と差がある。古いIL位置に依存しないこと。
- ModifyDamageHookType は Additive 2、Multiplicative 4、Cap 8、All 14。ValueProp は Unblockable 2、Unpowered 4、Move 8。現行版には IsAoe 64 もある。
- Creature.StunInternal は復帰先省略時に行動履歴を参照し、FollowUpStateId と MustPerformOnceBeforeTransitioning を設定して SetMoveImmediate を呼ぶ。SetMoveImmediate は CanTransitionAway を確認する。
- CardModel.SetToFreeThisTurn は SetStarCostThisTurn も呼ぶ。ENとスターを別々に再設定する必要はない。

## Base のソースで確認した用途と注意

- Commands/CreatureCmd.Stun は予定行動を無行動に置換する。Models/MonsterModel.SetMoveImmediate は遷移不可の行動を通常上書きしない。MonsterMoves/MonsterMoveStateMachine の復帰先IDは States に存在する必要がある。パッシブ全般を停止するAPIではない。
- Hooks/Hook と MonsterMoves/Intents/AttackIntent を参照。予告も CardPreviewMode.None でダメージ計算するため、None だけで実ヒットと判断できない。実ダメージの補正元に含まれたモデルは AfterModifyingDamageAmount で通知される。回数消費はこの通知で行い、補正計算は副作用なしにする。
- Models/Cards/Bloodletting と Hemokinesis の自傷は Move、Unpowered、Unblockable の組み合わせ。Models/Powers/PoisonPower は Move なし。HP喪失すべてを自傷とみなさない。
- Factories/CardFactory の一般生成フィルターには Token が明示除外されない経路がある。生成専用カードは CanBeGeneratedInCombat で除外し、専用経路は戦闘状態の CreateCard で生成できる。
- Commands/CardCmd.AutoPlay は OnPlayWrapper に isAutoPlay=true を渡す。Models/CardModel は連続使用の各回に PlayIndex を設定し、Entities/Cards/CardPlay.IsFirstInSeries はインデックス0を判定する。
- Nodes/Combat/NCreature は NOrbManager をローカル判定付きで生成し、Visuals.OrbPosition に合わせて配置。Nodes/Orbs/NOrbManager は _Ready と _ExitTree で CombatStateChanged の購読を管理。独立リソースを表示する場合、本体スロット自体の変更は不要。

## 2026-12-27 手動無料化と頭上UI

HinamoriMod 8667a93。前節と同じDLLのメタデータで CardModel.SpendResources、NCreature._Ready を確認。ILで CardEnergyCost.GetAmountToSpend から GetWithModifiers、NCreature._Ready から SetOrbManagerPosition への呼び出しを確認。

- Base/src/Core/Entities/Cards/CardEnergyCost.cs の固定ENはローカル・グローバル補正込みで0下限。Xコストは残りENを返すため区別する。GameActions/PlayCardAction.cs の EnergySpent は支払い結果。スター代替払いと無料化を区別する場合は SpendResources 直前の必要ENで判定する。
- Nodes/Combat/NCreature の子に独立UIを置く場合、Visuals.Bounds の上辺中央を親のローカル座標に変換できる。Nodes/Orbs/NOrbManager の %Orbs 配下の NOrb は移動するため、現在の表示位置から重なりを判定する。通常スロットの変更は不要。
- Base の PoisonPower は Unblockable と Unpowered を併用し、予告にも Hook.ModifyDamage を使う。毒・火傷を含める場合は Unblockable を一律除外しない。HPの直接設定には適用されない。
- 代替ノードでUI8件、代替モデルで軽減パッチ5件確認。実際の戦闘、無料化の支払い、同期は未確認。

## 2026-12-27 戦闘外の独自頭上UI

- 実機画像: エンディングの会話画面でも氷スロットが描画された。MODの NCreature._Ready パッチはプレイヤー表示ノードに広く IceSlots を追加しており、PlayerCombatState の存在だけでは戦闘中と区別できない。
- 対象ブランチの DebugResourceHelper、CardDebugHelper で CombatManager.Instance.IsInProgress、IceCmd で IsOverOrEnding の利用を確認。NCombatRoom.Instance.CreatureNodes は既存 IceDollLayout および PetDamageRedirection.md 記載の BaseLib ソースで確認済み。今回は現行DLLの再解析なし。
- HinamoriMod `26e5cbbd0aa7109d3955be736519f7d44b297457` では追加直後は非表示とし、戦闘進行中かつ終了処理中ではなく、現在の戦闘部屋に属するプレイヤーノードであることを毎フレーム確認する。既存の表示内容・オーブ処理は変更しない。
- 実機でのエンディング、会話、戦闘終了から報酬画面、次戦開始、マルチ・再接続、ビルドは未確認。

## 2026-12-28 仲裁と敵の攻撃予告

- HinamoriMod の ae8859bccc91e2b572b27e5558d722ba86a85f1d では、HitsugayaIncomingDamagePatch の AttackIntent 判定は冬の花火のスタック数にだけ反映されていた。仲裁の残り回数を消費しない予告計算では、複数の敵がそれぞれ最初の一撃として半減表示される。
- 修正 36903c12dc822e13bc16467e7135c5ecb0bad627 では既存の呼び出し元判定を IncomingDamage.Reduce の前に移動。攻撃予告では補正結果と補正元リストを変更しない。実ヒットでは仲裁、冬の花火、ブロックの順序を維持し、仲裁の回数消費は従来の AfterModifyingDamageAmount に任せる。
- 既存の解析資料とコードを照合し、分岐と計算式の再現モデルを確認。DLLの再解析、ビルド、実機での呼び出しスタックと予告表示は未確認。
