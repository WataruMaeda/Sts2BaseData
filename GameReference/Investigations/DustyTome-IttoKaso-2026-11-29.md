# 薄汚れた本（DustyTome）で雛森の一刀火葬が入手できない（2026-11-29）

## 発生状況

- ゲーム内の通常エンシェントイベントで「薄汚れた本」を選んでもカードを入手できなかった（ユーザー実機報告）。
- 既存の五番隊副官章のエンシェント追加取得処理では、該当する古代カードがないため DustyTome を候補から除外していた。
- 期待結果：雛森の場合、薄汚れた本で**強化済み一刀火葬**を1枚入手。古びた牙は従来どおり赤火砲→一刀火葬へ変化。両経路を利用して一刀火葬を複数所持してよい。

## 調査に使用した資料

1. ユーザー提供の逆コンパイルされた `DustyTome.cs` と `ArchaicTooth.cs`（提供済みソース。リポジトリには逆コンパイル全文を保存しない）。
2. [HinamoriMod の IttoKaso.cs](https://github.com/WataruMaeda/HinamoriMod/blob/fix/incantation-abandonment-upgrade-cost/HinamoriModCode/Cards/IttoKaso.cs): `IttoKasoMomo` が `CardRarity.Ancient`。
3. [HinamoriArchaicToothPatch.cs](https://github.com/WataruMaeda/HinamoriMod/blob/fix/incantation-abandonment-upgrade-cost/HinamoriModCode/Patches/HinamoriArchaicToothPatch.cs): `RedFrameCannonMomo`→`IttoKasoMomo` を `ArchaicTooth.TranscendenceUpgrades` に追加。
4. [AncientBonusRelicPatch.cs](https://github.com/WataruMaeda/HinamoriMod/blob/fix/incantation-abandonment-upgrade-cost/HinamoriModCode/Patches/AncientBonusRelicPatch.cs): 五番隊副官章の追加古代レリックを付与。
5. [HinamoriModCardPool.cs](https://github.com/WataruMaeda/HinamoriMod/blob/fix/incantation-abandonment-upgrade-cost/HinamoriModCode/Character/HinamoriModCardPool.cs) および [MainFile.cs](https://github.com/WataruMaeda/HinamoriMod/blob/fix/incantation-abandonment-upgrade-cost/HinamoriModCode/MainFile.cs)。
6. [GameVersion.md](../GameVersion.md)：保存済み本体静的解析の識別情報（実行中DLLとの照合は未実施）。

## 原因

- 本体の `DustyTome.SetupForPlayer(Player)` は、そのキャラクターの解禁済みカードから `CardRarity.Ancient` かつ `!ArchaicTooth.TranscendenceCards.Contains(c)` を選ぶ。
- 雛森の一刀火葬は `ArchaicTooth` の変化先に登録済みで、ほかに対象古代カードがないため、`DustyTome.AncientCard` は null になる。
- `DustyTome.AfterObtained()` は `AncientCard == null` でエラーを記録し、カードを配布しない。
- MODの追加レリック処理も同じ対象条件で DustyTome を除外していた。

## 修正（HinamoriMod）

対象：`fix/incantation-abandonment-upgrade-cost`、基準版 `Ver.1.0.0` には直接コミットしない。

- コミット [af41f2f](https://github.com/WataruMaeda/HinamoriMod/commit/af41f2f528e29bcf4ad5b2149c2aa084d4ef8470)：`HinamoriDustyTomePatch.cs` を追加。
  - `DustyTome.SetupForPlayer` の Postfix で、雛森のカードプールに一刀火葬があり、かつ `AncientCard == null` の場合のみ一刀火葬IDを設定。通常抽選で有効な候補があった場合は上書きしない。
  - `DustyTome.AfterObtained` の Prefix でも同じ補完を実行し、初期化を経由せず付与されたケースをカバー。
  - `AncientCard` の保存プロパティ設定を使うため、レリックのカード名・HoverTipも更新される想定。
- コミット [8e80be7](https://github.com/WataruMaeda/HinamoriMod/commit/8e80be7d467d96a198f8eaabdbcd121fb7c33e65)：`AncientBonusRelicPatch.cs` の候補判定に雛森専用例外を追加。追加レリックとして薄汚れた本が選ばれた場合も `SetupForPlayer` 経路で同じ補完を利用する。
- 本体 `DustyTome.AfterObtained` の処理を利用するため、カードの強化・デッキ追加は本体の処理に従う。古びた牙の変化マッピングは変更しない。
- 雛森以外のキャラクターには補完しない。候補選択 RNG の独自消費は追加していない。

## 要検証

- 通常の古代イベント選択で、薄汚れた本から**強化済み一刀火葬1枚**を取得できるか。
- 追加レリックとして薄汚れた本を獲得した場合も正常付与できるか。
- 古びた牙で赤火砲を変化させる効果、両方所持して一刀火葬が2枚になる動作。
- 現在進行中のイベント／保存データ上での報酬表示（カード名、HoverTip）。既に表示済みの選択肢への反映タイミング。
- ソロ・マルチ・AIDefect学習（Headless）・リプレイでの同期と実行順。
- 本体DLLバージョンが解析対象と一致するか。ユーザー提示画面のゲーム更新日時は2026-11-25と表示されているため既存の解析日時との差に注意。
- **ビルド・ゲーム内実行は未実施。** 静的コード確認のみ。

## 記録方針

新しい本体解析が必要になれば、調査対象DLLと提供ソースの識別情報を記録して更新する。対象ブランチやコードは最新の実ファイルを優先する。
