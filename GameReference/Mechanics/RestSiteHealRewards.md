# 休憩所で回復後に追加報酬を出す

2026-12-31。ローカル Base/src/Core の HealRestSiteOption.cs（SHA-256 12E6256F7AE3C5FA9F9AB926FCCF52A764C85DA20424D7D9DB71B2F8764275D8）、Hook.cs、CardCreationOptions.cs、CardFactory.cs、RewardsCmd.cs を参照。BleachMod 65ec446 でビルド確認。

- HealRestSiteOption.OnSelect は isMimicked=false で回復処理を呼ぶ。回復量にかかわらず AfterRestSiteHeal の後に報酬リストを組み立てる。
- TryModifyRestSiteHealRewards(Player player, List<Reward> rewards, bool isMimicked) を上書きする。所有者以外や模擬休憩を対象外にする場合は false を返す。追加した場合は true。本体がまとめて RewardsCmd.OfferCustom に渡すため、独自に画面を開かない。
- RelicReward(player) は通常抽選。CardCreationOptions.ForNonCombatWithDefaultOdds にキャラクターのカードプールを渡し、CardReward の枚数と所有者を指定する。初期カードだけでは通常のレアリティ抽選に失敗する。GetPossibleCards(player) から Common / Uncommon / Rare の異なるIDが十分あるか確認できる。
- HP全快時、マルチ同期、報酬変更効果との併用は実機未確認。