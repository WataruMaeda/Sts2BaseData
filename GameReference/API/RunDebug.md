# ラン全体のデバッグUI

2026-11-29 提供の NRun.cs、RunManager.cs、ModelDb(1).cs に基づく解析要約。DLLのハッシュ一致は未確認。

- `MegaCrit.Sts2.Core.Nodes.NRun : Control` はラン全体のルート。`_Ready()` で部屋コンテナと GlobalUi を初期化する。Harmony Postfix でデバッグ用 Control を追加可能（実機未検証）。
- `RunManager.Instance.DebugOnlyGetState()` は `RunState?` を返す。デバッグ・テスト専用。`Players` から `LocalContext.IsMe(player)` で対象を選ぶ。
- `IsInProgress`、`IsCleaningUp`、`IsChangingRooms`、`HasRunEnded` で操作可能期間を判定する。`IsSingleplayerOrFakeMultiplayer` は Singleplayer のネット種別を判定する。
- `ModelDb.AllRelics` はアンロック状態を無視し、各プールと初期レリックから一覧を構成する。`ModelDb.All` は登録済み全モデル。MOD独自レリックの補完に使用可能。
- レリック取得・削除は RelicCmd.md を参照。個別の初期化が必要なレリックに注意。取得時効果は削除で完全には巻き戻らない。

HinamoriMod の fix/incantation-abandonment-upgrade-cost にデバッグメニュー変更をコミット（405b30fabd9cd222145779df79c5a30bfb9b76f2、be3cf72aa3fba1dbc20f02ee7a4f9b181eef20b7、f3b322a8540239c8026bfdaeb2bbb70b0a859188）。ビルド、画面表示、特殊レリックの個別初期化、マルチ同期は未検証。
