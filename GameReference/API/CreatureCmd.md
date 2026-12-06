# CreatureCmd

ユーザー提供 CreatureCmd(2).cs に基づく解析。DLLビルド・ハッシュ未照合。

- `Task GainMaxHp(Creature creature, decimal amount)`：非負の増加量を受け、SetMaxHpで最大HPを増加、実増加量を履歴に記録し、Healで同量回復する（915–927行）。
- `Task<decimal> SetMaxHp(Creature creature, decimal amount)`：最大HPの絶対値を設定し実変化量を返す。0以下なら死亡処理（967–976行）。
- `Task<IEnumerable<DamageResult>> Damage(PlayerChoiceContext choiceContext, Creature target, decimal amount, ValueProp props, CardModel? cardSource, CardPlay? cardPlay)`：ダメージ補正、ブロック、HP損失、死亡処理を通る。非攻撃のブロック可能な自傷には ValueProp.Unpowered を指定し Unblockable を付けない。各種フックによる補正は残る。

雛森MOD BeyondThePainMomo は GainMaxHp 5 の後に自傷10を処理する。実装コミット 65b32ad5c5190f53e8b927e01ca921e8db7d8c67。ビルド、実機、マルチプレイ、セーブ復元は未検証。
