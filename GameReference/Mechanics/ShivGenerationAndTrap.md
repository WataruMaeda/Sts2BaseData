# ナイフの生成・再使用・ターン内判定

2026-12-31。ローカル Base/src/Core の Models/Cards/KnifeTrap.cs（SHA-256 CF042D864D3EEC2158671276A291AE11AC9084F8ED821A388AD37CDDFC96BED2）、Shiv、BladeSymphony、StormOfSteel、Models/Powers/PhantomBladesPower、Commands/CardCmd、CardPileCmd、Builders/AttackCommand を確認。BleachMod ddc1515 で関連APIをビルド確認。

- Shiv.CreateInHand は戦闘状態から受取人のカードを作成し、AddGeneratedCardsToCombat に渡す。手札上限時は捨て札へ移る。生成イベントは使用完了イベントとは独立。BladeSymphony は自分を含む生存プレイヤーごとに受取人を生成者として扱う。
- StormOfSteel は捨てる前の手札をリスト化し、その枚数で生成する。生成済みの個体を強化するため、手札からあふれても強化対象になる。
- KnifeTrap は廃棄札の該当カードを事前にリスト化し、各個体を必要に応じ強化してから元の対象を指定して順次 AutoPlay する。2枚目以降はカード移動の演出を省略。明示対象が死亡しても別の対象を自動抽選しない。AttackCommand は生存対象を絞り込む。
- PhantomBladesPower は所有者ごとの CardPlaysFinished と HappenedThisTurn を使う。対象ごとのダメージ照会では消費せず、最初の全体攻撃の全対象に加算可能。保留は TryModifyKeywordsInCombat で付与し、付与・解除時に既存カードのキーワード表示を更新する。
- CardFactory の均等抽選では Token のレアリティだけに依存しない。直接生成専用なら通常候補を FilterThroughEpochs で絞り、戦闘中の抽選も CanBeGeneratedInCombat で制御する。
- 代替モデルによる分岐確認済み。実機の選択同期、死亡時の演出、リプレイ、全体攻撃と Inky の組み合わせは未検証。