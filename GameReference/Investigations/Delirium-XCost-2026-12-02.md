# 錯乱のランダムコスト・独自X効果の追加解析（2026-12-02）

## 根拠と範囲
ユーザー提供の CardEnergyCost(1).cs、CardModel(9).cs、Rng(1).cs、Hook(1).cs、ChemicalX.cs、CardPlay.cs、MultiCast.cs の関連メソッドを静的確認。既存 GameVersion.md の DLL ハッシュとの一致は未照合。ソース全文は転載しない。

## 固定ENコスト
CardEnergyCost.GetWithModifiers(CostModifiers) は基本値からローカル補正、グローバル補正の順で処理し、通常は0以上に丸める。Canonical、負の基本値、CostsX は早期分岐。
- SetUntilPlayed(int cost, bool reduceOnly = false): 絶対値のローカル補正を使用まで追加。false は増額も許容する。0指定時にCanonicalが負なら追加しない。
- SetThisTurnOrUntilPlayed(int cost, bool reduceOnly = false): ターン終了または使用まで。
- SetCustomBaseCost(int newBaseCost): 可変カードの基本値を変更し通知する。内部用途中心との注意あり。
- GetAmountToSpend(): 固定コストは全補正後の値、Xは所有者の現在EN。
- GetResolved(): 固定コストは全補正後、XはCapturedXValue。
- UpgradeBy(int): Xでは何もしない。固定コストの強化は基本値および一部絶対値補正に影響するため、生成カードは強化後にランダム補正を設定する案。
- AfterCardPlayedCleanup / EndOfTurnCleanup は該当期限の補正を除去する。
- CostsX は読み取り専用で、通常のローカル補正ではXを固定コストにできない。

## RNG
Rng.NextInt(int maxExclusive = int.MaxValue)、NextInt(int minInclusive, int maxExclusive) は上限排他、呼び出しごとにカウンタ増加。0〜3は NextInt(0, 4)。NextItem<T>(IEnumerable<T>) は空ならdefault。既存 CardGeneration.md の player.RunState.Rng.CombatCardGeneration を使用する案。表示更新時ではなく生成時に一度抽選する。マルチ同期は未検証。

## X効果
CardModel.SpendResources → SpendEnergy が X の実消費量を EnergyCost.CapturedXValue に記録。ResolveEnergyXValue() は CostsX が false なら例外、true なら Hook.ModifyXValue(CombatState, this, CapturedXValue) を返す。ResolveStarXValue() は HasStarCostX を検査し LastStarsSpent を渡す。
Hook.ModifyXValue(ICombatState combatState, CardModel card, int originalValue) は戦闘リスナーの ModifyXValue を順に適用。戦闘効果スキップ時はリスナーなし。Xフラグ自体の検査はこのフックにはない。
ChemicalX.ModifyXValue(CardModel card, int originalValue) は所有者一致時に +2（DynamicVars Increase）、Xフラグの検査なし。一方 BeforeCardPlayed の Flash は所有者一致かつ CostsX または HasStarCostX の場合のみ。
MultiCast.OnPlay は ResolveEnergyXValue() を発動回数に使い、強化でさらに1回追加。
CardPlay.IsFirstInSeries は PlayIndex == 0、IsLastInSeries は PlayIndex == PlayCount - 1。IsAutoPlay は自動プレイ識別。

## MODへの適用候補（未実装）
錯乱: 生成・強化後、通常カードに SetUntilPlayed(rng.NextInt(0, 4), false) を適用する案。固定詠唱0はMOD独自の表示・使用可否・支払いを統一する必要あり。錯乱自身の生成、廃棄・エセリアル、重複発動を維持。Xカードの固定化、黒棺の独自全消費、他のグローバル補正との優先順位は別途仕様・実装確認。
千手皎天汰炮: 独自X値を使う設計なら Hook.ModifyXValue(CombatState, this, rawX) を効果計算時に一度適用する候補。ケミカルXの数値補正は可能と静的に判断できるが、Flash は通常のXフラグがないと発動しない。EN消費や詠唱消費を増やさないこと、リプレイ時の元のX値保持、他リスナーとの互換性を確認する。
今回の作業は資料蓄積のみ。MOD変更、ビルド、実機、マルチプレイ検証は未実施。
