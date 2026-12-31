# 夜一のスライ・捨て札フック確認（2026-12-31）

MOD側の変更: [HinamoriMod 928aa7f](https://github.com/WataruMaeda/HinamoriMod/commit/928aa7f700f668a39c003eb91c06227bebbd4ae4)。

## 確認できた範囲と参照元

- main の [AbstractModel](../API/AbstractModel.md) に BeforeCardAutoPlayed(CardModel, Creature, AutoPlayType)、BeforeCardPlayed(CardPlay)、AfterCardPlayed(PlayerChoiceContext, CardPlay)、AfterCardDiscarded(PlayerChoiceContext, CardModel)、BeforeSideTurnStart のシグネチャがある。
- [CardPlay](../API/CardPlay.md)、[CardPlayFlow](CardPlayFlow.md) では各プレイの IsAutoPlay、IsFirstInSeries と開始・完了フックの順を確認できる。IsAutoPlay 単独ではスライ・騒乱・他の自動使用を区別できない。
- 補助資料（公開されている別バージョンの参照ソース）の AutoPlayType.cs（blob 4db5dc6deb0a2abddb6e5bd8f9da407c0cd70526）に SlyDiscard があること、CardCmd の ApplyKeyword(CardModel, params CardKeyword[]) を確認した。ユーザーの現行ゲームDLLとの同一性は未確認。ここではAPI情報のみを記録し、本体の実装コードは転記しない。
- 既存MODの SnowstormToshiro は CanonicalKeywords に CardKeyword.Sly を宣言し、RegroupToshiro は複数捨て札をまとめて CardCmd.DiscardAndDraw に渡す。

## MOD側の方針

所有者の自動使用前フックで SlyDiscard だけを抽出し、プレイ開始の初回で予約、プレイ完了で一回発動する。単なる自動使用・手動・リプレイを除外。ターン開始時に所有者別にリセットする。カードを捨てた通知を AfterCardDiscarded で数え、戦闘中に使用されたスキルへのスライ付与は CardCmd.ApplyKeyword を利用する。全手札捨て札は実行前の対象一覧を固定し、まとめて本体に渡す。

## 未検証

今回の環境に現行DLL・.NET SDKがないため、現行ビルドでのコンパイル・実機動作は未確認。次回、SlyDiscard の現行定義、捨て札・スライ自動使用・リプレイのフック順、ターン終了・手札上限・中断時・追加ターン・マルチ、キーワードの表示と戦闘内保持をユーザーの本体ソースと照合する。
