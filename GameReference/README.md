# Slay the Spire 2 ゲーム API リファレンス

雛森 MOD の開発で参照するため、インストール済みのゲーム DLL を Mono.Cecil で調べた資料です。対象ビルドと SHA-256 は [GameVersion.md](GameVersion.md) を参照してください。

「DLL で確認した」節は型メタデータと実装 IL に基づきます。「MOD 向け使用例」は参照方法を示したスニペットで、ゲーム内での動作は未確認です。一部のシグネチャは参照型の null 許容注釈を省略しています。記載範囲は MOD で使う主要メンバーと主要経路です。

## API

- [AbstractModel](API/AbstractModel.md)
- [CreatureCmd](API/CreatureCmd.md) — 最大HP増加・自傷ダメージ
- [CardCmd](API/CardCmd.md)
- [CardFactory](API/CardFactory.md)
- [CardModel](API/CardModel.md)
- [CardPileCmd](API/CardPileCmd.md)
- [CardPlay](API/CardPlay.md)
- [CardSelectCmd](API/CardSelectCmd.md)
- [PlayerCmd](API/PlayerCmd.md)
- [PowerCmd](API/PowerCmd.md)
- [RelicModel](API/RelicModel.md)
- [RunDebug](API/RunDebug.md) — ラン全体のデバッグUI、プレイヤー・レリック一覧取得
- [RelicCmd](API/RelicCmd.md) — 取得・削除・置換・溶解、履歴・抽選バッグ・取得時フックの処理順（ユーザー提供ソースに基づく）
- [PlayerChoiceContext](API/PlayerChoiceContext.md) — null と ThrowingPlayerChoiceContext の制限・関連フック

## Mechanics

- [CharacterStartingStats](Mechanics/CharacterStartingStats.md) — 本体・MODキャラクターの初期最大HP一覧（公開資料・MOD実装・設計値を区別）

- [CardGeneration](Mechanics/CardGeneration.md)
- [CardPlayFlow](Mechanics/CardPlayFlow.md)
- [CostCalculation](Mechanics/CostCalculation.md)
- [DamageCalculation](Mechanics/DamageCalculation.md)
- [PowerApplication](Mechanics/PowerApplication.md)
- [TurnLifecycle](Mechanics/TurnLifecycle.md)

## Powers

- [MayhemPower](Powers/MayhemPower.md)
- [VoidFormPower](Powers/VoidFormPower.md)
- [SleightOfFleshPower](Powers/SleightOfFleshPower.md) — デバフ付与時の追加ダメージとコンテキスト

## 不具合調査記録（feature/InputGPT）

- [TobiumeLingeringFlame の NullReferenceException（2026-11-29）](Investigations/TobiumeLingeringFlame-NullContext-2026-11-29.md)
- [薄汚れた本で一刀火葬が入手できない（2026-11-29）](Investigations/DustyTome-IttoKaso-2026-11-29.md) — DustyTomeの古代カード抽選条件、古びた牙との干渉、通常・追加レリックの修正、未検証項目。 — AIDefect 学習中の火傷付与・追撃・null 文脈の解析、ソース識別情報、修正方針、未検証項目。

- [錯乱のランダムコスト・独自X効果（2026-12-02）](Investigations/Delirium-XCost-2026-12-02.md) — CardEnergyCost、Rng、ChemicalX、Hook.ModifyXValue の解析。

上記の追加資料はユーザー提供の逆コンパイルした C# ファイルに基づく独自の要約です。提供元 DLL のバージョンが既存の `GameVersion.md` の対象と一致するかは未照合です。逆コンパイル済みソース全文は格納していません。

## 未確認の範囲

他の Steam ビルドの差分、すべての API と例外経路、マルチプレイでの実動作、他 MOD との競合。個別の未確認事項は各処理ページに記載しています。

- [悪夢の予約と狩猟のリーサル報酬](Mechanics/NightmareAndTheHunt.md)
- [ペットの召喚と攻撃の肩代わり](Mechanics/PetDamageRedirection.md)
- [スタンと被ダメージ補正、生成・コスト・オーブ表示の補足](Mechanics/StunAndDamageHooks.md)
- [致死ダメージ通知・ペット死亡と次ターン効果](Mechanics/PetDeathAndTurnEffects.md)

<<<<<<< HEAD
- [休憩所の回復後に追加報酬を出す](Mechanics/RestSiteHealRewards.md)
=======
## 日番谷の火種表示（MOD側の静的確認）
HinamoriMod 0de4a894 の EmberCounterPatch は NCombatUi.Activate 後に雛森のみを対象にする。EmberState.GetAmount は戦闘と Player 別に残量を返す。修正 [9487bd4](https://github.com/WataruMaeda/HinamoriMod/commit/9487bd4f20b6eb9f7f6d663611358b3e661ce5fa) でローカル日番谷専用の表示を追加し、残量が正の間だけ NEmberCounter を表示。DLL再解析・ビルド・実機での再獲得やマルチ表示は未確認。

## ドロー後の手札選択（MOD側の静的確認）
[違和感](https://github.com/WataruMaeda/HinamoriMod/commit/1f0283c88ddfee263fc1db60ab6f2fe7abb9098f) は咄嗟の一撃（9487bd4 の ReflexiveStrikeToshiro）と同じく CardPileCmd.Draw 完了後に所有者の手札を確認し、自身を除く候補があれば FromHandForDiscard で1枚選び CardCmd.Discard に渡す。ドロー禁止時も手札に候補があれば選択する。DLL再解析、ビルド、実機同期は未確認。

## 捨て身の策（MOD側の静的確認）
[8c73dee](https://github.com/WataruMaeda/HinamoriMod/commit/8c73deef6062e31e3eecf3a9b492c6b4e31d07e9) は 1f0283c の Despair.cs と IceDollCmd.cs を参照。使用時の手札から自身を除いて対象を固定し、手札に残る対象を CardCmd.Exhaust で廃棄。各処理直後に廃棄札にある対象のみ数え、正の枚数×4（強化6）を一括召喚に使用。廃棄時の追加ドローは対象外。廃棄直後に別の山へ移る場合、マルチ同期、ビルド、実機は未検証。

## 日番谷の防御スキル（MOD側の静的確認）
[ac666ba](https://github.com/WataruMaeda/HinamoriMod/commit/ac666ba93ce1da7ba5d4495dd96f9d61a6d909f9) は 8c73dee の IceShieldToshiro、IceCmd、UneaseToshiro を参照。戦況把握は GainBlock 後に Draw 2枚。見切りは0ENで防御のみ。氷の鎧は Block.BaseValue＋IceCmd.Count(Owner)×2 を ValueProp.Move の BlockVar にまとめ、GainBlock を1回だけ呼ぶ。表示は基礎値と追加条件。main の API/CreatureCmd.md は取得不可、feature/InputGPT の資料と既存MODの呼び出しを参照。DLL再解析・ビルド・実機補正は未確認。

## 氷輪丸の共鳴・咆哮（MOD側の静的確認）
[0c29ab9](https://github.com/WataruMaeda/HinamoriMod/commit/0c29ab98d4dc1d2c137896dae7e539059ebc4ac6)。705eb9f の IceCmd・EmberCmd と [カード使用順](Mechanics/CardPlayFlow.md) を参照。AfterCardPlayed は OnPlay の後なので共鳴は今回の増加分を除く。咆哮は超過・卍解即時解放の個数×スタック数だけ CombatTargets で抽選。共鳴の初回・重複と解放回数を計算例で照合。DLL再解析、ビルド、実機同期・自動使用は未確認。

## 日番谷の追加アタック（静的確認）
[050c335](https://github.com/WataruMaeda/HinamoriMod/commit/050c335a5a40a5f34d95d0b14d6dbe9f1cfb1305)。57dcc78 の斬魄刀の解放・群鳥氷柱を参照。氷竜乱舞は ResolveEnergyXValue で回数を決め、毎回 CombatTargets で抽選し攻撃後に IceCmd.Generate を呼ぶ。氷の弾丸は真空の氷刃と同じく初回手動使用時のみ Spend を呼ぶ。氷の飛礫は氷結のみ強化。DLL再解析、ビルド、マルチ同期・咆哮との連動は実機未確認。

## 捨て身の一撃（MOD側の静的確認）
[e491603](https://github.com/WataruMaeda/HinamoriMod/commit/e491603dd2a1f7772423aaa5f6f061c699c88834)。7d3ad57 の UncontrollableAngerToshiro と同じ Move・Unpowered・Unblockable で自傷を先に解決。HitsugayaIncomingDamagePatch の冬の花火、WrathPower の UnblockedDamage 判定を参照。自傷後に生存・戦闘継続・対象を確認して攻撃する。DLL再解析、ビルド、実機での軽減・筋力反映・自動使用は未確認。
>>>>>>> 710d7ce398ff310ebc87ea0fe114d0817e83aeb1

- [ナイフの生成・再使用・ターン内判定](Mechanics/ShivGenerationAndTrap.md)
