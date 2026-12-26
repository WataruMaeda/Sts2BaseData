# 悪夢の予約と狩猟のリーサル報酬

2026-12-26 に Base/src/Core/Models の Cards と Powers を静的確認。HinamoriMod の f815358 で使用。現行 sts2.dll の SHA-256 は 395DC11003EA6ABED934D9CE13CEC62C151715B30399A0D7805978A4E3BDBBF0。main の GameVersion.md とは異なる。MODのビルド成功。Base と DLL の完全一致、実機・同期は未確認。

## Nightmare

NightmarePower は Instanced。PowerCmd.Apply の返却個体に SetSelectedCard で選択カードを渡す。内部で複製、付与異常の解除、ターン終了処理を行う。所有者の BeforeHandDraw で保存したカードを Amount 枚複製し、手札への生成後に予約を解除する。独自のターン管理は不要。

## TheHunt

1EN、Rare、廃棄。上記の悪夢と同じく戦闘中のランダム生成不可。攻撃前に対象の全パワーの ShouldOwnerDeathTriggerFatal を確認し、攻撃結果のいずれかが WasTargetKilled の場合に限り、両条件を満たせば CombatRoom.AddExtraReward で所有者に CardReward を1件登録する。候補数は3、生成条件は CardCreationOptions.ForRoom。TheHuntPower は表示専用で、付与だけでは報酬が出ない。
