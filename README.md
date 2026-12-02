# 前期特編 時間割

前期特編の時間割を表示する、軽量な静的サイトです。

## できること

- 日付の切り替え（前日・翌日・今日）
- 全クラス表示 / 個人表示 / 週間表示（個人）
- クラスと講座の選択
- 選択科目（社会・理科基礎など）の選択（個人・週間表示に反映）
- 表示するクラスや表示項目（時刻・教室・講座・正式名・変更ハイライトなど）の選択
- 設定はブラウザの localStorage に保存され、URL ハッシュでも共有できます

## データについて

時間割データは [igarinpiano/pre-tokuhen](https://github.com/igarinpiano/pre-tokuhen)
のデータ（Apache License 2.0）を使用しています。データ更新日: 2026-11-28、期間: 2026-11-30 〜 2027-01-15。

サイト自体は単一の `index.html` のみで動作し、外部リソースを読み込みません。

## ライセンス

時間割データは [igarinpiano/pre-tokuhen](https://github.com/igarinpiano/pre-tokuhen)（Copyright 2026 Igarin）のデータを使用し、表示用に変換しています。データは Apache License 2.0 の下で提供されており、ライセンス本文は `LICENSE`、帰属表示は `NOTICE` に記載しています。出典側の NOTICE は https://github.com/igarinpiano/pre-tokuhen/blob/main/NOTICE を参照してください。
