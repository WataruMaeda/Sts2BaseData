# キャラクター初期最大HP

確認日: 2026-12-17。A0の基礎最大HP（昇天補正前）。

## ゲーム本体

| キャラクター | 初期最大HP | 備考 |
| --- | ---: | --- |
| アイアンクラッド (Ironclad) | 80 | 本編 |
| サイレント (Silent) | 70 | 本編 |
| リージェント (Regent) | 75 | 本編 |
| ネクロバインダー (Necrobinder) | 66 | 本編 |
| ディフェクト (Defect) | 75 | 本編 |
| フール (Fool) | 77 | 参照資料ではベータ版 |

出典（公開資料、DLL直接確認ではない）:
- https://slaythespire.app/ja/slay-the-spire-2/characters/ （2026-11-15確認の資料）
- https://playtested.guide/slay-the-spire-2/guides/characters/ （2026-11-25確認、main v0.111.1 / beta v0.115.0 の資料）

## MODキャラクター（比較用）

| キャラクター | 初期最大HP | 根拠 |
| --- | ---: | --- |
| 雛森桃 | 75 | HinamoriMod の Ver.1.1.0、HinamoriModCode/Character/HinamoriMod.cs の StartingHp |
| 日番谷冬獅郎 | 75 | 2026-12-17 ユーザー確定仕様、未実装 |

雛森実装: https://github.com/WataruMaeda/HinamoriMod/blob/3ca02affe0ace67f328a588d9c3be3e9d714de33/HinamoriModCode/Character/HinamoriMod.cs

## 注意

本体の値は公開資料による確認であり、GameVersion.md の対象DLLとの一致、最新ビルドでの変更有無は未検証。MODの値は本体の値と区別する。日番谷は設計値であり実装済みではない。
