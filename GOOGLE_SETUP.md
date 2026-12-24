# Google Calendar 接続設定

1. Google Cloud Consoleでプロジェクトを選択し、Google Calendar APIを有効化する。
2. OAuth同意画面を設定する。学校管理アカウントの場合は管理者の許可を確認する。テストモードの場合は本人同意のあるテストユーザーを登録する。
3. Webアプリケーション型OAuth Client IDを作成し、アプリのHTTPSオリジン（ローカルテストの場合はlocalhostのオリジン）を承認済みJavaScript生成元に追加する。
4. アプリの設定画面にClient IDを入力し、Googleに接続を押す。本人が同意する。
5. 日付を指定し、09:00〜18:00 JSTの本人の空き時間を確認する。

権限: https://www.googleapis.com/auth/calendar.freebusy のみ。Client Secretはブラウザに入れない。アクセストークンはメモリ内のみ、再読み込み後は再認証。個人予定詳細は取得しない。

現状は本人のセッションのみ。4名の共同空き時間、永続接続、アカウントとメンバーIDの紐付け、共有DBは未実装。実アカウントE2E未実施。

公式資料: https://developers.google.com/identity/oauth2/web/guides/use-token-model および https://developers.google.com/workspace/calendar/api/v3/reference/freebusy/query
